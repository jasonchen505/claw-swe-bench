# Claw-SWE-Bench 完整复现计划

> 基于你的实际硬件资源（8×4090 + 256 cores + 503GB RAM + 16TB /data）定制

---

## 一、资源评估：你的机器能做什么、不能做什么

### 1.1 关键认知：这个项目不需要 GPU

**论文明确写到**："Model inference runs on remote provider APIs, so no local GPU is required."

项目的架构是：

```
你的机器（orchestrator + Docker 容器）
    ↓ API call
远程 LLM provider（OpenRouter / DashScope / DeepSeek / ...）
    ↓ response
你的机器（收集 git diff → 评分）
```

你的 8×4090 在这个项目中 **完全用不上**，除非你想做以下两件事之一：
- 本地部署开源模型（如 Qwen、DeepSeek）替代 API 调用，节省成本
- 在 SWE-bench 之外做 LLM 微调（这已经是另一个项目了）

### 1.2 实际资源 vs 论文需求

| 资源 | 论文用的 | 你有的 | 评估 |
|------|---------|--------|------|
| CPU cores | 16 | 256 | 远超需求，可跑 30+ 并发 |
| RAM | 61 GiB | 503 GiB | 远超需求 |
| GPU | 无 | 8×4090 (192GB) | 用不上，但可用于本地模型 |
| 磁盘 (/) | 99 GiB (75 free) | 439 GiB (17 free) | **根分区不够，需要迁移 Docker** |
| 磁盘 (/data) | - | 29 TB (16 free) | 充裕 |

### 1.3 核心瓶颈：不是算力，是钱和时间

| 瓶颈 | 说明 |
|------|------|
| **API 成本** | 最便宜的 DeepSeek-V4 Flash: $8.2/350 instances；最贵的 GPT 5.5: $1399/350 instances |
| **Docker 镜像** | 350 个 SWE-bench 镜像，每个 2-10 GB，总计约 1-2 TB |
| **Wall-clock 时间** | 350 instances × 3600s timeout = 最坏情况 1260 小时（52 天）；实际平均 17 min/instance ≈ 99 小时 |
| **网络带宽** | API 调用 + Docker 镜像拉取 |

---

## 二、分阶段复现计划

### Phase 0: 环境准备（1-2 天）

**目标**：让框架能跑通一个 instance

#### Step 0.1: 迁移 Docker 存储到 /data

根分区只剩 17GB，Docker 镜像默认存在 /var/lib/docker，必须迁移：

```bash
# 1. 停止 Docker
sudo systemctl stop docker

# 2. 创建新存储目录
sudo mkdir -p /data/docker

# 3. 迁移现有数据
sudo rsync -aP /var/lib/docker/ /data/docker/

# 4. 配置 Docker 使用新路径
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "data-root": "/data/docker"
}
EOF

# 5. 重启 Docker
sudo systemctl start docker

# 6. 验证
docker info | grep "Docker Root Dir"
# 应该输出 /data/docker
```

#### Step 0.2: 安装依赖

```bash
cd /data/home/yizhou/claw-swe-bench
pip3 install -r requirements.txt
# datasets>=2.19, pyyaml>=6.0
```

#### Step 0.3: 选择一个 claw 和一个 model

**建议从 GenericAgent + DeepSeek-V4 Flash 开始**，原因：
- GenericAgent 最简单（无状态，文件通信）
- DeepSeek-V4 Flash 最便宜（$8.2/350 instances）
- DeepSeek 有官方 API，国内访问方便

#### Step 0.4: 拉取第一个 SWE-bench 镜像

```bash
# 先用一个 Python instance 测试
docker pull swebench/sweb.eval.x86_64.django__django-16429:latest
# 或者用国内镜像源
```

#### Step 0.5: 跑通第一个 instance

```bash
python3 run_infer.py \
    --claw generic \
    --dataset verified \
    --run_id test-001 \
    --instance_ids django__django-16429 \
    --timeout 600 \
    --workers 1
```

**预期结果**：在 `artifacts/test-001/django__django-16429/` 下看到：
- `prompt.txt` - 渲染后的 prompt
- `agent_stdout.log` - agent 输出
- `git.patch` - 采集到的 patch
- `metadata.json` - 元数据（含 token usage）

---

### Phase 1: Lite-80 单 claw 验证（3-5 天，$2-20）

**目标**：在 Lite-80 上跑通一个完整 claw，验证框架正确性

#### Step 1.1: 准备 Lite-80 instance list

```bash
# 使用 config 中的 instance 文件
# 需要从论文数据中提取 Lite-80 的 instance IDs
# 暂时先用 verified_mini_50.txt 做 Python 子集测试
```

#### Step 1.2: 拉取所需镜像

```bash
# 方案 A：逐个拉取（慢但稳妥）
while read instance_id; do
    docker pull "swebench/sweb.eval.x86_64.${instance_id}:latest" 2>/dev/null ||
    docker pull "sweb.eval.x86_64.${instance_id}:latest" 2>/dev/null
done < config/verified_mini_50.txt

# 方案 B：批量拉取（如果有 SWE-bench 镜像列表）
# 查看 SWE-bench 官方文档获取镜像列表
```

#### Step 1.3: 运行 Lite-80 推理

```bash
python3 run_infer.py \
    --claw generic \
    --dataset verified \
    --run_id generic-ds-flash-lite \
    --instance_file config/verified_mini_50.txt \
    --timeout 3600 \
    --workers 8
```

**成本估算**：50 instances × ~$0.024/instance ≈ **$1.2**

#### Step 1.4: 运行评估

```bash
python3 run_eval.py \
    --predictions artifacts/generic-ds-flash-lite/predictions.jsonl \
    --dataset_name princeton-nlp/SWE-bench_Verified \
    --run_id generic-ds-flash-lite
```

#### Step 1.5: 分析结果

```bash
# 查看通过率
grep '"state": "patch_collected"' artifacts/generic-ds-flash-lite/state.jsonl | wc -l

# 查看 empty patch 比例
grep '"patch_empty": true' artifacts/generic-ds-flash-lite/state.jsonl | wc -l

# 查看失败 case
grep '"state": "failed"' artifacts/generic-ds-flash-lite/state.jsonl
```

---

### Phase 2: 多 claw 对比实验（1-2 周，$20-100）

**目标**：复现论文 Table 3（5 claws × 2 models）的子集

#### Step 2.1: 安装其他 claw 运行时

```bash
# OpenClaw (Node.js)
npm install -g openclaw

# Hermes (Python venv)
python3 -m venv /opt/hermes-env
source /opt/hermes-env/bin/activate
pip install hermes-cli
deactivate

# NanoBot (Python venv)
python3 -m venv /opt/nanobot-env
source /opt/nanobot-env/bin/activate
pip install nanobot
deactivate

# ZeroClaw (Rust binary)
# 下载预编译 binary 放到 /usr/local/bin/zeroclaw
```

#### Step 2.2: 配置 API keys

```bash
# 复制 example configs
cp claw_configs/generic/mykey.py.example claw_configs/generic/mykey.py
cp claw_configs/hermes/config.yaml.example claw_configs/hermes/config.yaml
cp claw_configs/nanobot/config.json.example claw_configs/nanobot/config.json
cp claw_configs/zeroclaw/config.toml.example claw_configs/zeroclaw/config.toml

# 编辑填入 API keys
# DeepSeek: https://platform.deepseek.com/
# DashScope: https://dashscope.aliyun.com/
# OpenRouter: https://openrouter.ai/
```

#### Step 2.3: 跑 5 claws × DeepSeek-V4 Flash

```bash
for claw in openclaw hermes nanobot zeroclaw generic; do
    python3 run_infer.py \
        --claw $claw \
        --dataset verified \
        --run_id ${claw}-ds-flash-verified50 \
        --instance_file config/verified_mini_50.txt \
        --model deepseek-ai/DeepSeek-V4-Flash \
        --timeout 3600 \
        --workers 8
done
```

**成本估算**：5 claws × 50 instances × ~$0.024/instance ≈ **$6**

#### Step 2.4: 对比分析

```bash
# 比较各 claw 的 Pass@1
for claw in openclaw hermes nanobot zeroclaw generic; do
    echo -n "$claw: "
    python3 run_eval.py \
        --predictions artifacts/${claw}-ds-flash-verified50/predictions.jsonl \
        --dataset_name princeton-nlp/SWE-bench_Verified \
        --run_id ${claw}-ds-flash-verified50 2>&1 | grep "Resolved"
done
```

---

### Phase 3: Full-350 完整评测（2-4 周，$100-500）

**目标**：复现论文核心结果

#### Step 3.1: 拉取全部 350 个 Docker 镜像

```bash
# 这是最耗时的步骤，每个镜像 2-10 GB
# 总计约 1-2 TB，需要稳定的网络

# 创建镜像拉取脚本
cat > pull_all_images.sh << 'EOF'
#!/bin/bash
while read instance_id; do
    image1="sweb.eval.x86_64.${instance_id}:latest"
    image2="swebench/sweb.eval.x86_64.${instance_id}:latest"

    if ! docker image inspect "$image1" >/dev/null 2>&1 && \
       ! docker image inspect "$image2" >/dev/null 2>&1; then
        echo "Pulling $instance_id..."
        docker pull "$image2" 2>/dev/null || docker pull "$image1" 2>/dev/null
    else
        echo "Already have $instance_id"
    fi
done < config/multilingual_300_instances.txt
EOF
chmod +x pull_all_images.sh
./pull_all_images.sh
```

**时间估算**：350 个镜像 × ~5 min/镜像 ≈ 29 小时（可并行加速）

#### Step 3.2: 选择实验配置

**推荐的渐进式策略**：

| 阶段 | 配置 | 实例数 | 预估成本 | 预估时间 |
|------|------|--------|---------|---------|
| 3.2a | GenericAgent × DeepSeek-V4 Flash | 350 | $8 | 99h |
| 3.2b | 5 claws × DeepSeek-V4 Flash | 350×5 | $40 | 495h |
| 3.2c | GenericAgent × GLM 5.1 | 350 | $100 | 99h |
| 3.2d | 5 claws × GLM 5.1 | 350×5 | $500 | 495h |

#### Step 3.3: 运行完整评测

```bash
# 使用 8 workers（你的 256 cores 轻松支持）
python3 run_infer.py \
    --claw generic \
    --dataset multilingual \
    --run_id generic-ds-flash-full350 \
    --instance_file config/multilingual_300_instances.txt \
    --model deepseek-ai/DeepSeek-V4-Flash \
    --timeout 3600 \
    --workers 16
```

#### Step 3.4: 评估并生成报告

```bash
# Multilingual 评估
python3 run_eval.py \
    --predictions artifacts/generic-ds-flash-full350/predictions.jsonl \
    --dataset_name SWE-bench/SWE-bench_Multilingual \
    --run_id generic-ds-flash-full350 \
    --max_workers 16

# 生成对比报告
python3 -c "
import json
runs = ['openclaw-ds-flash-full350', 'hermes-ds-flash-full350', ...]
for run_id in runs:
    preds = []
    with open(f'artifacts/{run_id}/predictions.jsonl') as f:
        for line in f:
            preds.append(json.loads(line))
    empty = sum(1 for p in preds if not p.get('model_patch', '').strip())
    print(f'{run_id}: {len(preds)} preds, {empty} empty ({empty/len(preds)*100:.1f}%)')
"
```

---

### Phase 4: 可选——本地 4090 部署开源模型（1-2 周）

**目标**：用你的 8×4090 替代 API 调用，实现零成本推理

#### 4.1 为什么可能想这么做

| 优势 | 劣势 |
|------|------|
| 零 API 成本 | 需要部署和维护本地推理服务 |
| 数据不出本地 | 7B 模型能力可能不如 API 模型 |
| 可以做 RL 微调 | 需要处理并发和负载均衡 |

#### 4.2 推荐模型

| 模型 | 参数量 | 单卡 4090 | 8 卡 4090 |
|------|--------|-----------|-----------|
| Qwen2.5-Coder-7B-Instruct | 7B | 可运行 | 可做 tensor parallel |
| DeepSeek-Coder-V2-Lite-Instruct | 16B | 量化后可运行 | 流畅运行 |
| Qwen2.5-Coder-32B-Instruct | 32B | 需要量化 | 可运行 |

#### 4.3 部署方案

```bash
# 方案 A: vLLM（推荐）
pip install vllm
python3 -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen2.5-Coder-7B-Instruct \
    --tensor-parallel-size 2 \
    --gpu-memory-utilization 0.9 \
    --max-model-len 32768 \
    --port 8000

# 方案 B: Ollama（更简单）
curl -fsSL https://ollama.com/install.sh | sh
ollama serve &
ollama pull qwen2.5-coder:7b
```

#### 4.4 修改 claw config 指向本地模型

```python
# claw_configs/generic/mykey.py
mykey = [
    {
        "apibase": "http://localhost:8000/v1",
        "apikey": "not-needed",
        "model": "Qwen/Qwen2.5-Coder-7B-Instruct",
    }
]
```

#### 4.5 性能预估

| 配置 | Tokens/sec | 350 instances 时间 |
|------|-----------|-------------------|
| 1×4090, 7B | ~80 | ~120 小时 |
| 2×4090, 7B TP | ~140 | ~70 小时 |
| 8×4090, 32B | ~40 | ~250 小时 |

**注意**：本地 7B 模型的 Pass@1 可能只有 API 模型的 50-70%，但可以用来做框架验证和 harness 对比。

---

## 三、关键注意事项

### 3.1 Docker 镜像命名

SWE-bench 镜像有两种命名格式：
- 官方 harness 格式：`sweb.eval.x86_64.<instance_id>:latest`
- SWE-agent 格式：`swebench/sweb.eval.x86_64.<transformed_id>:latest`

代码会自动检测两种格式（`workspace.py:_resolve_image()`），但你需要确保至少有一种可用。

### 3.2 API Provider 选择

| Provider | 优势 | 劣势 |
|----------|------|------|
| DeepSeek 官方 | 最便宜，国内直连 | 模型选择有限 |
| DashScope (阿里) | 国内直连，Qwen 系列 | 需要注入 cache_control |
| OpenRouter | 模型最全 | 需要代理，较贵 |

### 3.3 并发数选择

论文用 3 workers，你的机器可以用更多。但要注意：
- API rate limit（DeepSeek: 60 RPM / DashScope: 按模型不同）
- Docker 容器内存（每个 8GB，16 workers = 128GB，你的 503GB 没问题）
- 文件系统 I/O（/data 是独立分区，性能可能不同）

建议从 8 workers 开始，逐步增加到 16-32。

### 3.4 断点续跑

框架支持 resume：

```bash
# 如果中断了，用同样的 run_id 重跑，会自动跳过已完成的 instance
python3 run_infer.py --claw generic --dataset multilingual --run_id my-run ...
```

---

## 四、时间线总览

```
Week 1:  Phase 0 (环境) + Phase 1 (Lite-50 验证)
         产出：验证框架正确，跑通第一个 claw
         成本：~$2

Week 2:  Phase 2 (多 claw 对比)
         产出：5 claws × DeepSeek-V4 Flash 的对比表
         成本：~$6

Week 3-4: Phase 3a (Full-350 单 claw)
          产出：GenericAgent × DeepSeek-V4 Flash 的 Full-350 结果
          成本：~$8

Week 5-6: Phase 3b (Full-350 多 claw)
          产出：5 claws × DeepSeek-V4 Flash 的 Full-350 对比表
          成本：~$40

可选:    Phase 4 (本地 4090 部署)
          产出：零成本推理 + 可能的 RL 微调
          成本：$0 (API) + 电费
```

**总预算**：$50-100（保守估计，用最便宜的模型）

---

## 五、你可能真正关心的问题

### Q: 8×4090 在这个项目里有什么用？

**直接用途**：没有。这个项目是纯 API 推理。

**间接用途**：
1. **本地部署开源模型**：用 vLLM 部署 Qwen2.5-Coder-32B，替代 API 调用
2. **做 RL 微调**：收集 agent 的 trajectory 数据，用 LoRA/QLoRA 微调 coding agent
3. **做 reward model**：用 Pass/Fail 信号训练 reward model，指导 agent 的决策

### Q: 如果我想做 "LLM Agent & RL & code 后训练"，这个项目怎么帮我？

**这个项目给你的是**：
1. **标准化的评测框架**：你的微调效果可以在 Claw-SWE-Bench 上量化
2. **Agent trajectory 数据**：每个 instance 的 `agent_stdout.log` 包含完整的 tool-call 轨迹
3. **Pass/Fail 信号**：评估结果是天然的 reward signal
4. **多 harness 对比**：理解 harness 设计如何影响性能，指导你设计更好的 agent

**你可以在此基础上做**：
1. 收集 trajectory → 用 DPO/PPO 微调 LLM
2. 训练 reward model → 用 MCTS/beam search 做 test-time scaling
3. 设计新 harness → 在 Claw-SWE-Bench 上验证
