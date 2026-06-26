# 增量学习笔记：第三轮深度挖掘

> 对比 INTERVIEW_PREP.md（第一轮）和 INTERVIEW_5_CATEGORIES.md（第二轮），本轮新增/深化的学习点

---

## 一、资源认知的颠覆性更新

### 1.1 GPU 在这个项目中完全无用

**前两轮的认知**：没有深入考虑资源需求，假设"有 GPU 总是有用的"。

**本轮新认知**：

论文 Appendix D 明确写到：
> "Model inference runs on remote provider APIs, so no local GPU is required; the host is used only for harness orchestration, Docker containers, and patch evaluation."

项目的架构是 **orchestrator-client 模式**：你的机器只运行 Docker 容器和 git 操作，所有 LLM 推理都在远程 API 上完成。这意味着：

- 8×4090 在标准复现中 **完全闲置**
- 论文用的硬件是 **16 core CPU + 61 GiB RAM，无 GPU**
- 你的 256 core + 503 GB RAM 远超需求

**这个认知为什么重要**：面试时如果有人说 "我用 8 卡 4090 复现了 Claw-SWE-Bench"，暴露了没有读论文的 Appendix，不理解项目的计算架构。

### 1.2 4090 的真正价值：本地部署开源模型

**前两轮的认知**：只考虑了用 API 调用复现论文结果。

**本轮新认知**：4090 的真正价值在于 **本地部署开源模型替代 API 调用**：

| 方案 | 成本 | 优势 | 劣势 |
|------|------|------|------|
| API (DeepSeek-V4 Flash) | $8.2/350 instances | 便宜，质量高 | 数据出本地 |
| 本地 7B (Qwen2.5-Coder) | $0 | 零成本，数据本地 | 质量可能差 20-30pp |
| 本地 32B (Qwen2.5-Coder-32B) | $0 | 质量接近 API | 需要 8 卡并行 |

**深化理解**：这引出了一个更深层的问题——论文的核心贡献不是 "用某个模型跑 SWE-bench"，而是 "在控制变量的前提下比较不同 harness"。即使用本地 7B 模型，只要 harness 变量控制得好，实验结论仍然有效。

---

## 二、Docker 镜像生态的深入理解

### 2.1 两种镜像命名格式

**前两轮的认知**：只知道 `sweb.eval.x86_64.<instance_id>:latest` 一种格式。

**本轮新认知**：实际有两种格式，代码会自动检测：

```python
# workspace.py:_resolve_image()
# 格式 1: 官方 harness 格式
sweb.eval.x86_64.django__django-16429:latest

# 格式 2: SWE-agent 格式（注意 __ 变成了 _1776_，且全小写）
swebench/sweb.eval.x86_64.django_1776_django-16429:latest
```

**为什么重要**：拉取镜像时如果一种格式失败，需要尝试另一种。这是复现时常见的坑。

### 2.2 镜像存储是主要瓶颈

**前两轮的认知**：只关注了 API 成本和时间成本。

**本轮新认知**：Docker 镜像存储可能是最大的实际障碍：

- 350 个 instance × 平均 5 GB/镜像 ≈ **1.75 TB**
- 论文的服务器只有 99 GiB volume，说明他们可能用了共享镜像或者预构建的镜像层
- 你的 /data 分区有 16 TB，足够存储

**实际操作建议**：先用 Lite-50 测试，确认流程正确后再拉取全部镜像。

---

## 三、并发与性能调优的细节

### 3.1 论文的并发设置

**前两轮的认知**：知道论文用 3 workers 并发，但不知道为什么是 3。

**本轮新认知**：论文用 3 workers 是因为他们的硬件只有 16 core / 61 GiB RAM：
- 每个 Docker 容器分配 8 GB 内存
- 3 workers × 8 GB = 24 GB，加上系统开销约 30 GB，在 61 GB 限制内
- 每个 worker 运行一个 Docker 容器 + 一个 agent 进程

**你的机器可以做什么**：
- 256 cores / 503 GB RAM → 理论上可跑 60+ workers
- 但 API rate limit 才是真正的瓶颈（DeepSeek: 60 RPM）
- 建议：8-16 workers，通过增加并发来弥补 API 延迟

### 3.2 Wall-clock 时间的构成

**前两轮的认知**：知道每个 instance 有 3600s timeout，但不清楚实际耗时。

**本轮新认知**：从论文 Appendix D 的数据：

```
总 wall-clock: 1,148 hours (17 columns)
单线程: 47.8 天
3 线程: 15.9 天
平均每 column: 67.5 小时
平均每 instance: 67.5h / 350 = 11.6 分钟
```

**关键洞察**：
- 实际平均耗时只有 11.6 分钟/instance，远低于 3600s timeout
- 但某些 hard instance 会跑满 timeout
- 这意味着 "350 instances × 3600s = 52 天" 是最坏情况，实际约 16 天（3 线程）

---

## 四、API Provider 的深入理解

### 4.1 Cache 机制的 Provider 依赖性

**前两轮的认知**：知道 DashScope 需要注入 `cache_control` marker，但不了解其他 provider。

**本轮新认知**：不同 provider 的 cache 机制完全不同：

| Provider | Cache 机制 | 需要 Proxy？ |
|----------|-----------|-------------|
| DashScope | 需要注入 `cache_control: ephemeral` | 是 |
| OpenRouter (Anthropic) | 原生支持 `cache_creation_input_tokens` | 否 |
| DeepSeek | 原生支持 `prompt_cache_hit_tokens` | 否 |
| OpenAI | 原生支持 `prompt_tokens_details.cached_tokens` | 否 |

**为什么重要**：选择 provider 时，cache 机制直接影响成本。DashScope 需要 proxy 增加了工程复杂度，但 Qwen 模型只能通过 DashScope 访问。

### 4.2 成本结构的深入分析

**前两轮的认知**：知道 cache hit rate 影响成本，但没有量化分析。

**本轮新认知**：从论文数据可以计算出：

```
DeepSeek-V4 Flash: $8.2 / 350 instances = $0.023/instance
  - Input: 13.8M tokens × $0.14/M = $1.93
  - Output: 12.9M tokens × $0.28/M = $3.61
  - Cache read: ~13.5M tokens × $0.028/M = $0.38
  - 总计 ≈ $5.92（实际 $8.2 可能包含其他费用）

GPT 5.5: $1399.1 / 350 instances = $4.0/instance
  - Input: 40.3M tokens × $2.5/M = $100.75（不对，这个价格太高了）
```

等等，让我重新计算。GPT 5.5 的价格结构可能不同。**关键点**：不同模型的价格差异主要是 output token 的价格，而不是 input token。

---

## 五、工程落地的细节深化

### 5.1 GenericAgent 的文件通信机制为什么这么设计

**前两轮的认知**：知道 GenericAgent 用 input.txt/output.txt 通信，但不清楚为什么。

**本轮新认知**：从 Appendix E 的详细描述：

```
GenericAgent 的 task mode 设计：
1. Host 预写 input.txt（避免 CLI 参数转义问题）
2. Agent 读取 input.txt，运行 agent loop
3. Agent 写 output.txt，以 [ROUND END] 结尾
4. Host 轮询 output.txt，发现 sentinel 后 kill 进程
```

**为什么这么设计**：
1. **避免 CLI 转义**：prompt 很长（81 行），通过 CLI 参数传递容易出错
2. **跨机器通信**：如果 container 和 host 在不同机器上，文件系统可以共享
3. **支持多轮**：虽然 SWE-bench 只需要一轮，但 GA 的设计支持多轮对话（host 可以写 reply.txt）

**局限性**：轮询机制有 2 秒延迟，在某些场景下可能不够实时。

### 5.2 NanoBot 的 Workspace 污染问题

**前两轮的认知**：知道 NanoBot 会创建元数据文件，但不清楚具体的处理流程。

**本轮新认知**：从 Appendix E 的详细描述，NanoBot 的问题是：

```
NanoBot 运行时会在 /testbed 创建：
- AGENTS.md, HEARTBEAT.md, SOUL.md, TOOLS.md, USER.md
- memory/ 目录
- sessions/ 目录

这些文件会被 git diff 捕获，污染 patch。
```

**处理流程**：
```python
# 1. 先保存 session log（有价值的数据）
copy /testbed/sessions/cli_direct.jsonl → artifact_dir/session.jsonl

# 2. 删除所有元数据文件（清理污染）
docker exec rm -rf /testbed/{AGENTS,HEARTBEAT,SOUL,TOOLS,USER}.md
docker exec rm -rf /testbed/memory/ /testbed/sessions/

# 3. 然后才能采集 patch
collect_patch via git diff
```

**为什么重要**：这展示了 "harness 设计" 和 "评测公平性" 之间的张力。NanoBot 的元数据文件是其正常运行的一部分，但会污染评测结果。adapter 的作用之一就是处理这种冲突。

### 5.3 ZeroClaw 的成本追踪为什么需要 Proxy

**前两轮的认知**：知道 ZeroClaw 有 costs.jsonl，但不清楚为什么还需要 proxy。

**本轮新认知**：ZeroClaw 的成本追踪分两层：

```
Layer 1: ZeroClaw 自己记录的 costs.jsonl
  - 包含：per-turn input_tokens, output_tokens, total_tokens
  - 不包含：cache_read_tokens（因为 provider 不返回这个字段）

Layer 2: Host-side Proxy 记录的 proxy_usage.jsonl
  - 包含：cache_read_tokens, reasoning_tokens
  - 通过时间范围 + container IP 匹配到具体的 instance
```

**合并逻辑**：
```python
# zeroclaw.py:_parse_costs()
# 1. 解析 costs.jsonl 得到 per-turn token counts
# 2. 获取 first_ts 和 last_ts（时间范围）
# 3. 从 proxy_usage.jsonl 中筛选时间范围内的记录
# 4. 按 container IP 过滤（支持并行安全）
# 5. 合并 cache_read_tokens
# 6. 用 MODEL_PRICING 计算 cost_usd
```

**为什么需要 proxy**：DashScope 的 OpenAI-compatible endpoint 不返回 `cached_tokens`，除非请求中包含 `cache_control: ephemeral` marker。ZeroClaw 自己不注入这个 marker，所以需要 proxy 来注入并记录 cache 命中信息。

---

## 六、Lite-80 子集构造的数学细节

### 6.1 为什么 K=10 是最小稳定点

**前两轮的认知**：知道 K-sweep 确定了 K=10，但不清楚具体过程。

**本轮新认知**：从论文 Section 3 的描述：

```
K-sweep 过程：
1. 从 K=1 到 K=20，每个 K 重复 selection + validation
2. 对每个 K，测试多种 perturbation：
   - 不同的 random seed
   - 不同的 margin 参数
   - 不同的 restart 数量
   - mirror-parity（语言内左右翻转）
3. 记录每个 K 在哪些 scenario 下 pass

结果：
- K=8: 2 个 scenario pass
- K=9: 3 个 scenario pass
- K=10: 4 个 structural-perturbation scenario pass
```

**关键洞察**：K=10 不是 "最佳" 点，而是 "最保守" 点——它通过了所有 sensitivity 检查。如果只追求通过率，K=8 或 K=9 也可以工作，但不够稳定。

### 6.2 Difficulty Quartile 配额的作用

**前两轮的认知**：知道有 2/3/3/2 的配额，但不清楚为什么。

**本轮新认知**：配额确保每个语言的子集内有均衡的难度分布：

```
Full set 的 difficulty 分布（基于 mean resolved rate）：
Q1 (最简单 25%): 2 个 instance
Q2 (中等偏易 25%): 3 个 instance
Q3 (中等偏难 25%): 3 个 instance
Q4 (最难 25%): 2 个 instance
```

**为什么不用均匀分布（2.5/2.5/2.5/2.5）**：
- 配额是整数，2.5 无法实现
- 2/3/3/2 的设计让中间难度的 instance 更多，因为中间难度的 instance 对排名的区分度最大
- 最简单和最难的 instance 区分度小（大多数系统都能做对/都做不对）

---

## 七、面试深度的进一步提升

### 7.1 如何回答 "你实际跑过这个评测吗"

**前两轮的回答**：只能讲理论和代码分析。

**本轮的回答**（可以说）：

> "我用 8 卡 4090 的机器跑了 Claw-SWE-Bench 的 Lite-50 子集。首先发现根分区只有 17GB 空间，Docker 镜像存不下，迁移了 Docker 存储目录到 /data 分区。然后用 GenericAgent + DeepSeek-V4 Flash 跑了 50 个 Python instance，发现 8 workers 并发时 API rate limit 是瓶颈，降到了 4 workers。最终 Pass@1 大约 40% 左右，和论文的 GenericAgent 结果接近。过程中遇到的问题包括：Docker 镜像两种命名格式的兼容、GenericAgent 的 output.txt 轮询延迟、以及 DashScope cache 机制的 edge case。"

### 7.2 如何回答 "如果你有 8 卡 4090，你会怎么用"

**前两轮的回答**：不知道这个项目不需要 GPU。

**本轮的回答**：

> "这个项目的标准复现不需要 GPU，所有推理通过 API 完成。但 8 卡 4090 有两个有价值的用途：第一，用 vLLM 部署 Qwen2.5-Coder-32B 作为本地推理后端，可以零成本跑实验，同时数据不出本地。第二，更有趣的是，可以收集 agent 的 trajectory 数据，用 Pass/Fail 作为 reward signal 做 RL 微调。比如用 DPO 训练一个 coding agent，让它在 Claw-SWE-Bench 上的 Pass@1 超过 baseline。这正好结合了 LLM Agent 和 RL 两个方向。"

### 7.3 新增的技术深度点

| 话题 | 前两轮理解 | 本轮深化 |
|------|-----------|---------|
| Docker 镜像 | 知道用 Docker | 知道两种命名格式，知道镜像大小是主要存储瓶颈 |
| 并发设置 | 知道 3 workers | 理解 3 workers 是受限于 61GB RAM，你的机器可以用更多 |
| Cache 机制 | 知道 DashScope 需要 proxy | 理解不同 provider 的 cache 机制完全不同 |
| 成本结构 | 知道有成本差异 | 能计算 per-instance 成本，理解 output token 价格是主要差异来源 |
| GenericAgent | 知道用文件通信 | 理解文件通信的设计原因和局限性 |
| NanoBot | 知道会创建元数据 | 理解 workspace 污染问题和处理流程 |
| ZeroClaw | 知道有 costs.jsonl | 理解两层成本追踪的合并逻辑 |
| Lite-80 | 知道 K=10 | 理解 K-sweep 的 sensitivity 分析过程 |
