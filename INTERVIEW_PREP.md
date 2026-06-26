# Claw-SWE-Bench 面试深度准备指南

> 面向 LLM & Agent 应用/后训练方向实习，基于项目全部代码与论文整理。

---

## 一、项目一句话定位

Claw-SWE-Bench 是一个 **将通用 Agent Harness（如 OpenClaw）接入 SWE-bench 评分体系的统一适配器框架 + 多语言 Benchmark**。核心主张：**Harness（脚手架）是与 LLM 同等重要的第一维实验变量**，不应隐藏在模型分数背后。

---

## 二、你需要能讲清楚的三个核心问题

### 2.1 为什么需要这个项目？

SWE-bench 是事实上的 repo 级代码 Agent 评测标准。但现有评测存在一个根本性的 **三因素混淆**：

```
Resolved Rate = f(LLM, Harness, Task Set)
```

- **SWE-agent / AutoCodeRover / OpenHands** 等各自打包了 prompt + agent loop + tool interface + timeout + patch extraction + stopping logic → 换一个系统就全变了，无法归因差异来源。
- 通用 Agent（如 OpenClaw）天然不满足 SWE-bench 的评分契约：它不输出 `model_patch` 字段的 JSONL，它的 session 产出的是自然语言回复而非 git diff。

**一句话**：没有人在控制 harness 变量的前提下做过跨 harness 对比。

### 2.2 核心技术方案是什么？

两层设计：

```
┌─────────────────────────────────────────────┐
│  Layer 2: Standardized Orchestrator (固定)   │
│  prompt, Docker, timeout, patch extraction,  │
│  evaluator, cost accounting                  │
├─────────────────────────────────────────────┤
│  Layer 1: Claw Adapter (可替换)              │
│  create_agent / send_task / backup_session / │
│  delete_agent / container_run_args           │
└─────────────────────────────────────────────┘
```

**关键设计决策**：patch 始终由 runner 侧 `git diff` 采集，**永远不依赖 agent 自己输出的 diff**。这让任何形态的 agent（输出 JSON / 纯文本 / 啥都不输出）都能被统一评分。

### 2.3 主要实验发现是什么？

三个核心结论（面试时要能脱口而出）：

1. **Adapter 是必要条件**：bare adapter（让模型直接输出 unified diff）只有 19.1% Pass@1，apply failure 高达 69.1%；full adapter（模型编辑文件 + runner 导出 diff）达到 73.4%。说明通用 Agent 的编码能力被评分契约限制了，不是模型不行，而是输出格式不对。
2. **Harness 是第一维变量**：固定 GLM 5.1，5 个 claw 的 Pass@1 从 60.9% 到 73.4%（12.5pp spread）；固定 Qwen 3.6-flash，spread 达到 27.4pp。这个差距足以重排 leaderboard。
3. **精度和成本不成正比**：GPT 5.5 最贵（$1399）但只比 DeepSeek-V4 Flash（$8.2）高 7.7pp。Pareto 前沿分析是论文的重要贡献。

---

## 三、代码架构逐模块拆解（面试深挖重点）

### 3.1 入口层

| 文件 | 作用 |
|------|------|
| `run_infer.py` | 推理入口：加载 dataset → 构建 adapter → 调用 `run_batch()` |
| `run_eval.py` | 评估入口：调用官方 SWE-bench harness 的 `swebench.harness.run_evaluation` |

**面试可问**：为什么推理和评估要分开两个脚本？
**答**：推理产出 `predictions.jsonl`，评估用官方 harness 评分。解耦让推理可以跑在任何机器上，评估可以单独重跑。也方便多次推理用同一个评估。

### 3.2 核心层 `claw_swebench/`

| 模块 | 职责 | 关键类/函数 |
|------|------|-------------|
| `config.py` | 全局常量、路径、per-claw 默认值、API key 转发列表 | `CLAW_DEFAULTS`, `instance_id_to_image()` |
| `types.py` | 共享数据类型 | `InstanceState` (枚举), `AgentResult`, `InstanceRecord` |
| `orchestrator.py` | **核心编排器**：单实例执行 + 批量执行 + 断点续跑 | `run_one_instance()`, `run_batch()` |
| `workspace.py` | Docker 容器生命周期管理 + repo 操作 | `SWEBenchWorkspace` |
| `patch.py` | patch 采集、清洗、空 patch 检测 | `collect_patch()`, `clean_patch()` |
| `prompt.py` | prompt 模板渲染 | `build_prompt()` |
| `prediction.py` | SWE-bench 预测格式转换 + 校验 | `format_prediction()`, `validate_prediction_file()` |
| `dataset.py` | HuggingFace 数据集加载 + 过滤 | `load_instances()` |
| `evaluate.py` | 调用官方 SWE-bench harness | `run_evaluation()` |

### 3.3 Adapter 层 `claw_swebench/claws/`

| 文件 | 对应 Agent | 关键特点 |
|------|-----------|---------|
| `base.py` | 抽象基类 | 定义 6 个 hook 的调用顺序 |
| `openclaw.py` | OpenClaw (Node.js) | **有状态**：per-instance agent 创建/销毁，13 个工具 deny list |
| `hermes.py` | Hermes (Python) | 无状态 `--yolo` 模式，bind-mount Python venv |
| `nanobot.py` | NanoBot (Python) | 需要清理 AGENTS.md 等元数据文件 |
| `zeroclaw.py` | ZeroClaw (Rust) | 单二进制，有完整的 token usage 追踪和成本计算 |
| `generic.py` | GenericAgent (Python) | 文件 I/O 通信：host 写 input.txt → 容器内 agent 读 → 写 output.txt → host 轮询 |

**面试深挖点 1：OpenClaw 的隔离策略**

```python
# openclaw.py:create_agent()
# 每个 instance 创建独立 agent → 独立 workspace/session/memory
# 用 _config_lock 保证 openclaw.json 写入线程安全
# 用 DENY_TOOLS 禁掉网络/记忆/跨 session 工具
```

为什么要 per-instance agent？因为 OpenClaw 有 session state，如果共用 agent，前一个 instance 的 session 信息会泄漏到后一个，破坏评测隔离性。

**面试深挖点 2：GenericAgent 的文件通信机制**

```
Host                          Container
─────                         ─────────
ga_temp/<instance_id>/
  <agent_id>/
    input.txt   ──bind-mount──>  <GA_REPO>/temp/<agent_id>/input.txt
    output.txt  <──bind-mount──  <GA_REPO>/temp/<agent_id>/output.txt
```

Host 预写 `input.txt`，然后 `docker exec` 启动 GA，Host 轮询 `output.txt` 出现 `[ROUND END]` sentinel 后杀掉进程。这避免了 CLI 参数转义问题，也方便跨机器通信。

**面试深挖点 3：ZeroClaw 的成本追踪**

```python
# zeroclaw.py:collect_usage()
# 1. 从容器内 copy costs.jsonl (per-turn token counts)
# 2. 从 host-side proxy usage log 按时间范围 + container IP 匹配 cache_read tokens
# 3. 用 MODEL_PRICING 静态定价表算 cost_usd
```

为什么需要 proxy？因为 DashScope 等 provider 不准确报告 cached_tokens，需要自己注入 `cache_control: ephemeral` marker 来触发 cache 统计。

### 3.4 配置与 Prompt

`claw_configs/` 目录下每个 claw 的配置文件（gitignored 真实配置，只提交 `.example`）：

```
claw_configs/
├── generic/mykey.py.example     # LLM provider 配置
├── hermes/config.yaml.example   # API key + provider
├── nanobot/config.json.example  # model + provider
└── zeroclaw/config.toml.example # provider endpoint
```

`prompts/default.txt` 是所有 claw 共享的 **8 阶段长 prompt**（READING → RUNNING → EXPLORATION → TEST CREATION → FIX ANALYSIS → FIX IMPLEMENTATION → VERIFICATION → FINAL REVIEW），只有 GenericAgent 因为工具命名不同有 3 行额外提示的 `generic.txt`。

**面试可问**：为什么用这么详细的 prompt 而不是简单的 "fix this bug"？
**答**：这是给通用 Agent 的"方法论指导"。通用 Agent 没有 SWE-agent 那样的专门 scaffold，需要 prompt 层面引导它按结构化流程工作。8 个阶段对应了代码修复的标准 workflow：先理解问题 → 探索代码 → 复现 bug → 分析根因 → 实现修复 → 验证。

---

## 四、公平性与防污染机制（高频考点）

### 4.1 Future-Commit Stripping

**问题**：SWE-bench Multilingual 的 Docker 镜像中，`git log --all` 会泄露 fix commit（即 gold patch）。

**解决方案**（`workspace.py:prepare_instance()`）：

```python
# 1. 获取 base_commit 的 timestamp
# 2. 删除所有 timestamp > base_commit 的 tags
# 3. git reflog expire --expire=now --all
# 4. git gc --prune=now --aggressive
# 5. 断言：git log --oneline --all --since="<base_commit + 1s>" 返回 0 条
```

**实验验证**：cleanup 后 Pass@1 从不升高（图 5），Claude Opus 4.7 降了 8pp，说明之前确实有信息泄漏。

**面试深挖**：为什么 Python 部分不需要？
**答**：Python 的 50 个 instance 来自 SWE-bench-Verified-Mini，是人工验证过的，上游已经处理了这个问题。只有 Multilingual 的 300 个非 Python instance 存在这个漏洞。

### 4.2 网络隔离

不同 claw 的实现方式不同：

| Claw | 隔离方式 |
|------|---------|
| OpenClaw | 13 个工具 deny list（web_search, web_fetch, memory 等） |
| NanoBot | 配置文件中禁用 web 工具 |
| ZeroClaw | host-side tool_filter_proxy.py 过滤 |
| GenericAgent | prompt 层面禁止 `web_scan` / `web_execute_js` + 禁止 curl/wget |
| Hermes | `--yolo` 模式下无网络工具 |

### 4.3 Patch 采集保障

- **Runner-side 采集**：永远是 `git diff` 由 runner 在 agent 退出后执行，不依赖 agent 输出
- **Binary 文件排除**：`git add -A` 后 unstage 所有 binary 文件
- **Non-ASCII 文件名排除**：防止 UnicodeDecodeError 导致整个 instance 跳过
- **Setup 文件排除**：`pyproject.toml`, `tox.ini`, `setup.py`, 各种 lock 文件会被 agent 修改但不代表真正的 fix

### 4.4 资源限制

```python
CONTAINER_PIDS_LIMIT = 300   # 防止 fork bomb
CONTAINER_MEMORY = "8g"      # 内存限制，无 swap
```

---

## 五、Lite 子集构造方法（论文技术亮点）

### 5.1 动机

Full 350 实例太贵（一个完整 run 要几百到上千美元），需要低成本迭代用的子集。

### 5.2 方法

**不是随机采样**，而是一个带约束的二元选择优化问题：

```
变量：x_i ∈ {0,1}，是否选择 instance i

硬约束：
- 每种语言选 10 个（8 种语言 × 10 = 80）
- 每种语言内 difficulty quartile 配额 2/3/3/2

目标函数（三项加权）：
1. Resolve-rate parity: min Σ|Lite_estimated_rate - full_350_rate|  (17列×8语言)
2. Pairwise ranking hinge: 两列在 full_350 上差异 > 3% 时，惩罚 Lite 上的排名反转
3. Cost parity: min Σ|log(cost_Lite) - log(cost_full_350)|
```

**17 个 calibration columns**：9 个 OpenClaw model sweep + 8 个 cross-claw sweep（4 claw × 2 model）。

### 5.3 K-sweep 确定最小规模

扫描 K（每种语言选多少个），发现 K* ∈ [8, 10] 是最小稳定点，选保守的 K=10 → 80 instances。

### 5.4 验证结果

- Full-350 平均 Pass@1: 0.639，Lite-80: 0.643（差 0.4pp）
- Full-run 成本降至 22.9%
- 5 claw × 2 model 的 cross-claw 检查中，mean absolute difference 只有 1.88pp

**面试深挖**：为什么不用 SWE-bench Lite（已有的轻量子集）？
**答**：SWE-bench Lite 只有 Python，且没有 rank-aware 设计。Claw-SWE-Bench Lite 需要跨 8 种语言、同时保持模型间和 harness 间的排名稳定性，这是更严格的约束。

---

## 六、实验设计与关键数据（面试必背）

### 6.1 两个实验 grid

| Grid | 固定变量 | 扫描变量 | 规模 |
|------|---------|---------|------|
| Model sweep | OpenClaw | 9 个 LLM | 9 × 350 = 3150 runs |
| Claw sweep | GLM 5.1 + Qwen 3.6-flash | 5 个 claw | 5 × 2 × 350 = 3500 runs |

### 6.2 核心数据表

**Model sweep（Table 2 摘要）**：

| Model | Pass@1 | Cost (USD) |
|-------|--------|-----------|
| GPT 5.5 | **78.0%** | $1399.1 |
| Claude Opus 4.7 | 77.1% | $1082.0 |
| GLM 5.1 | 73.4% | $277.0 |
| DeepSeek-V4 Pro | 71.7% | $81.3 |
| DeepSeek-V4 Flash | 70.3% | **$8.2** |
| Seed 2.0-mini | 48.6% | $19.4 |

→ Model choice 带来 29.4pp spread

**Claw sweep（Table 3 摘要，Qwen 3.6-flash）**：

| Claw | Pass@1 | Cost |
|------|--------|------|
| OpenClaw | **66.0%** | $71.5 |
| Hermes | 62.6% | $103.3 |
| ZeroClaw | 58.3% | $49.3 |
| GenericAgent | 38.6% | **$14.5** |
| NanoBot | 47.4% | $133.1 |

→ Harness choice 带来 27.4pp spread（比 model 的 29.4pp 几乎一样大！）

### 6.3 Adapter 诊断

| 配置 | Pass@1 | Apply Failed |
|------|--------|-------------|
| Bare adapter | 19.1% | 69.1% |
| Full adapter | 73.4% | <1.5% |

---

## 七、面试深挖题目预测与参考答案

### Q1: 请介绍 Claw-SWE-Bench 的核心 contribution

**答**：三个贡献：
1. **Adapter Protocol**：让通用 Agent 能接入 SWE-bench 评分体系，核心是 runner-side patch extraction
2. **Harness 作为控制变量的实验设计**：首次在固定 prompt/timeout/task set 下做跨 harness 对比，证明 harness 是第一维变量
3. **Lite-80 子集**：cost-aware, rank-aware 的子集构造方法，17 列 calibration，成本降到 23% 的同时保持排名一致性

### Q2: 为什么 patch 要由 runner 采集而不是让 agent 输出？

**答**：
- 通用 Agent 的输出格式不统一（JSON / 纯文本 / 无结构输出），无法统一解析
- 让 agent 自己输出 unified diff 容易出错（行号、context、hunk header 格式问题），bare adapter 实验中 69.1% 的 patch 无法 apply
- `git diff` 是 ground truth：它反映的是 repo 的实际状态变化，不是 agent 认为的 change
- 防止 agent 输出中混入非代码内容（解释文字）污染 patch

### Q3: Future-commit cleanup 具体怎么实现？为什么需要？

**答**：
- SWE-bench Multilingual 的 Docker 镜像在构建时保留了 fix commit，`git log --all` 可以看到 gold patch
- 实现：获取 base_commit timestamp → 删除所有更晚的 tags → expire reflog → aggressive GC → 断言 0 个 future commit
- 实验验证 cleanup 后 Pass@1 不升反降，Claude Opus 4.7 降了 8pp，证实之前有信息泄漏
- Python 部分不需要（Verified-Mini 已人工验证）

### Q4: Lite-80 的构造方法和 SWE-bench Lite 有什么本质区别？

**答**：
- SWE-bench Lite 是人工筛选的 Python 子集，没有数学优化
- Lite-80 是一个 **带约束的二元选择优化问题**，目标函数有三个项（resolve-rate parity + ranking hinge + cost parity），硬约束有语言配额和 difficulty quartile 配额
- Lite-80 的 calibration pool 跨 17 列（9 model + 8 claw），确保不只是拟合某个特定系统
- K-sweep 确定最小规模，K=10 是通过所有 sensitivity 检查的最小稳定点

### Q5: 不同 claw 的 cache hit rate 差异很大，你怎么理解？

**答**：
- Cache hit rate 不是 coding capability 指标，是 cost accounting 诊断指标
- 差异来源：(1) provider 的 cache 策略不同 (2) adapter 的调用路径不同（是否注入 cache_control marker）(3) context reuse 策略不同
- 例如 DashScope 需要显式注入 `cache_control: ephemeral` 才能触发 cache，GenericAgent 没有这个机制所以 cache hit rate 只有 66.8%
- OpenClaw 因为有 Anthropic 风格的 cache control 注入，cache hit rate 能到 96%+
- 同样 cache hit rate 97% 的 Claude Opus 4.7 和 DeepSeek-V4 Flash 成本差 100 倍，因为 model pricing 不同

### Q6: 如果让你添加一个新的 claw，你需要做什么？

**答**：
1. 创建 `claw_swebench/claws/newclaw.py`，继承 `BaseClawAdapter`
2. 实现必须的 hook：
   - `container_run_args()` → 返回 bind mount 参数
   - `send_task()` → 启动 agent，返回 `AgentResult`
3. 可选实现：
   - `post_container_start()` → 容器启动后配置
   - `create_agent()` / `delete_agent()` → 如果 agent 有状态需要隔离
   - `backup_session()` → 保存 session 日志
   - `collect_usage()` → 收集 token usage
   - `prompt_template()` → 如果需要自定义 prompt
4. 在 `claws/__init__.py` 注册
5. 在 `config.py` 的 `CLAW_DEFAULTS` 添加默认配置
6. **保持默认 prompt 不变**，只允许添加工具名指引

### Q7: 通用 Agent 做 SWE-bench 的核心难点是什么？

**答**：
1. **输出契约不匹配**：SWE-bench 需要 `model_patch` 字段的 JSONL，通用 Agent 产出自然语言
2. **运行环境不兼容**：SWE-bench Docker 镜像没有 Agent 运行时（Node.js / Python venv / 工具配置）
3. **状态泄漏风险**：通用 Agent 有 session state，instance 间会互相污染
4. **工具干扰**：通用 Agent 有网络/记忆/调度等工具，可能获取答案或破坏隔离

Claw-SWE-Bench 的 adapter 解决了所有这四个问题。

### Q8: 你从这个项目学到了什么关于 Agent 评测的方法论？

**答**：
1. **控制变量法**：要比较 A 和 B，必须固定其他所有变量。之前的工作都在比较 "system A" vs "system B"，其实是在比较 "LLM + harness + prompt + timeout" vs "另一套全不同的"
2. **成本是第一公民**：只报告准确率不够，必须同时报告成本。两个系统 Pass@1 相同但成本差 100 倍是完全不同的
3. **Patch-based evaluation 的鲁棒性**：用 repo 状态变化（git diff）而不是 agent 输出来评分，比解析 agent 的自然语言 response 可靠得多
4. **子集构造需要数学保证**：随机采样不能保持排名一致性，需要显式优化目标

---

## 八、面试中如何主动介绍这个项目（1-2 分钟版本）

> "我在 Claw-SWE-Bench 项目中深入研究了 LLM Agent 的评测方法论。这个项目解决了一个核心问题：SWE-bench 的评测结果混淆了模型能力和脚手架设计，无法归因差异来源。
>
> 技术上，我们设计了一个两层架构：底层是 claw-agnostic 的编排器，负责 Docker 生命周期、prompt 渲染、patch 采集和评分；上层是可替换的 adapter，每个 claw 只需实现几个 hook 就能接入。关键设计是 patch 由 runner 侧 `git diff` 采集，不依赖 agent 输出，这让任何形态的通用 Agent 都能被统一评分。
>
> 实验发现 harness 选择在固定模型下能带来 27.4pp 的 Pass@1 差异，和模型选择本身（29.4pp）几乎同等重要。这个发现对 Agent 评测领域很重要：以前大家只比较模型，现在我们知道脚手架设计同样关键。
>
> 我还深入理解了 fair evaluation 的技术细节：future-commit stripping 防止信息泄漏、per-instance agent isolation 防止状态污染、runner-side patch collection 防止格式错误。这些都是做 Agent benchmark 时必须考虑的问题。"

---

## 九、延伸思考题（展示深度用）

1. **Harness × Model 交互**：论文发现不同 claw 在 GLM 5.1 上差距 12.5pp，在 Qwen 3.6-flash 上差距 27.4pp。为什么小模型上 harness 影响更大？（提示：小模型更依赖 scaffold 的引导和容错）
2. **Pareto 前沿的实际意义**：如果只能选一个 claw × model 组合做 production deployment，你会选哪个？为什么不能只看 Pass@1？
3. **Prompt 设计的 tradeoff**：8 阶段 prompt 很详细，但会不会限制 agent 的自由探索？对比 SWE-agent 的 ACI（Agent-Computer Interface）设计哲学
4. **成本归因**：同样用 GLM 5.1，ZeroClaw 的 input tokens 是 OpenClaw 的 36 倍（989.7M vs 27.6M），但 Pass@1 反而更低。可能的原因是什么？（提示：ZeroClaw 可能把完整的文件内容放在 context 里，而 OpenClaw 有更高效的文件读取策略）
5. **Cache 的本质**：cache hit rate 97% 和 63% 的系统，实际成本差异远大于 37%。为什么？（提示：cache read price 远低于 fresh input price，比如 GLM 5.1 的 cache_read 是 input 的 1/5）

---

## 十、技术栈速查

```
Python 3.12+, Docker, HuggingFace datasets, YAML/JSON/TOML config
Node.js (OpenClaw), Rust (ZeroClaw), Python venv (Hermes/NanoBot/GenericAgent)
git, subprocess, threading, concurrent.futures
SWE-bench official harness (separate venv)
```
