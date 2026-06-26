# Claw-SWE-Bench：五类技术面试问题深度应对

> 基于项目代码、论文与工程实践的全面分析，针对五类面试考察维度准备。

---

## 第一类：底层原理理解

> 考察点：不是背概念，而是讲清楚"为什么这么设计"、"解决什么问题"、"局限在哪"、"怎么改进"

---

### Q1.1: 为什么 patch 采集要放在 runner 侧而不是让 agent 输出？

**解决的问题**：

SWE-bench 需要的输入是 `{"instance_id": ..., "model_patch": ...}` 的 JSONL。早期做法是让 agent 自己输出 unified diff，但这有两个致命问题：

1. **格式脆弱性**：unified diff 有严格格式要求（hunk header `@@ -a,b +c,d @@`、context 行、trailing newline）。LLM 输出的 diff 经常在行号、上下文行数上出错。Bare adapter 实验中 **69.1% 的 patch apply 失败**，不是因为模型不会写代码，而是 diff 格式不对。

2. **输出形态不统一**：OpenClaw 输出 JSON，Hermes 输出纯文本，GenericAgent 输出带 `[ROUND END]` 标记的文本，NanoBot 啥结构化输出都没有。解析五种不同格式的 agent output 去提取 patch，工程复杂度极高且不鲁棒。

**设计决策**：

```python
# orchestrator.py:run_one_instance()
raw_patch = collect_patch(workspace, base_commit)  # git diff
cleaned = clean_patch(raw_patch)
```

Agent 退出后，runner 执行 `git add -A && git diff --cached <base_commit>`。这把 "agent 做了什么" 的问题从 "agent 说了什么" 转化为 "repo 状态变了什么"。

**局限性**：

1. **Agent 可能编辑了错误文件但没察觉**：git diff 忠实记录所有变化，包括 agent 意外修改的文件。clean_patch 只能过滤已知噪音（setup 文件、binary、non-ASCII 文件名），不能判断 "这个改动是否合理"。

2. **Agent 可能做了 undo 操作**：如果 agent 先改了文件 A，后来又改回去，git diff 看不出中间过程，最终 patch 为空。这在 agent 探索过程中很常见，但最终结果是 "没做事"。

3. **无法区分 "故意不改" 和 "改不动"**：patch 为空时，可能是 agent 判断不需要改（issue 已经 fixed），也可能是 agent 没能力改。当前系统无法区分这两种情况。

**改进方向**：

- 引入 **intermediate diff snapshots**：每个 turn 结束时记录一次 diff，可以分析 agent 的探索轨迹，区分 "尝试后放弃" vs "从未尝试"
- 对 agent 的编辑操作做 **intent classification**：用另一个 LLM 判断 "这个改动是否是有意的修复"，过滤掉意外修改

---

### Q1.2: Future-commit stripping 的设计为什么用 timestamp 而不是 commit graph？

**解决的问题**：

SWE-bench Multilingual 的 Docker 镜像在构建时保留了完整的 git history，包括 fix commit。Agent 如果执行 `git log --all` 或 `git show <commit>`，可以直接看到 gold patch。

**当前实现**（`workspace.py:prepare_instance()`）：

```python
# 1. 获取 base_commit 的 author timestamp
TARGET_TIMESTAMP=$(git show -s --format=%ci {base_commit})
# 2. 遍历所有 tags，删除 timestamp > TARGET_TIMESTAMP 的
# 3. expire reflog + aggressive gc
# 4. 断言：git log --all --since="<TARGET_TIMESTAMP + 1s>" 返回 0 条
```

**为什么用 timestamp 而不是 git log --ancestry-path**：

1. **简单可靠**：timestamp 比较是 O(n)，不需要构建 DAG。在 Docker 容器内执行，环境可能没有完整的 git 工具链，越简单越好。

2. **覆盖 edge case**：有些 repo 的 fix commit 不是 base_commit 的直接 descendant（可能是 cherry-pick 或 merge commit），ancestry-path 可能漏掉。

3. **与 SWE-bench 上游一致**：SWE-bench harness 的 python.py 也用 timestamp 做类似清理，保持一致性。

**局限性**：

1. **依赖 commit timestamp 准确性**：如果有人手动改了 commit timestamp（虽然少见），可能误删或漏删。

2. **Aggressive gc 有副作用**：`git gc --prune=now --aggressive` 会重写 packfile，可能影响后续 `git diff` 的性能（虽然在一次性评测场景下影响可忽略）。

3. **只处理了 tags 和 reflog**：如果 fix commit 是某个 branch 的 HEAD 且没有 tag，gc 后可能仍然可达。当前的断言检查能 catch 这种情况，但修复需要额外操作。

**改进方向**：

- 用 `git rev-list --all` 枚举所有可达 commit，与 base_commit 做集合差，直接删除 unreachable commits
- 或者更激进：在 Docker image 构建时就做清理，而不是运行时

---

### Q1.3: Adapter Protocol 为什么用 6 个 hook 而不是一个统一的 run() 方法？

**解决的问题**：

不同 claw 的生命周期差异巨大：

| Claw | 有状态？ | Agent 隔离 | 运行环境 |
|------|---------|-----------|---------|
| OpenClaw | 是 | per-instance agent 创建/销毁 | Node.js CLI |
| Hermes | 否 | 无 | Python venv |
| NanoBot | 否 | 无 | Python venv |
| ZeroClaw | 否 | 无 | Rust binary |
| GenericAgent | 否 | 无 | Python repo |

如果只给一个 `run()` 方法，每个 claw 要自己处理 Docker 容器的启动、配置、patch 采集、清理——这些逻辑 90% 是重复的。

**设计决策——分层 hook**：

```python
# base.py 定义的 hook 调用顺序
create_agent(agent_id)                  # 可选：agent 隔离
container_run_args(instance_id)         # Docker 额外参数
post_container_start(workspace)         # 容器内配置
send_task(prompt, ...)                  # 执行任务
collect_usage(workspace, artifact_dir)  # 收集 usage
backup_session(agent_id, artifact_dir)  # 备份 session
delete_agent(agent_id)                  # 清理
```

**好处**：

1. **关注点分离**：orchestrator 管 "何时"（生命周期），adapter 管 "如何"（具体实现）
2. **最小化 adapter 代码**：Hermes 只需实现 `container_run_args` + `send_task`，约 100 行
3. **可测试性**：每个 hook 可以独立测试

**局限性**：

1. **Hook 粒度可能不合适**：有些 claw 需要在 `send_task` 之前做多步配置（如 GenericAgent 要预写 input.txt），当前只能在 `send_task` 内部处理，没有专门的 hook。

2. **错误处理不够细粒度**：如果 `post_container_start` 失败，当前会直接 raise，但有些 claw 可能想做降级处理（比如跳过某个可选配置）。

3. **没有 progress callback**：长时间运行的 agent 没有中间状态回报，orchestrator 只能在 `send_task` 返回后才知道结果。

**改进方向**：

- 增加 `pre_send_task(workspace)` hook，让 adapter 在发送任务前做最后的准备工作
- 增加 `on_progress(instance_id, turn, status)` callback，支持实时进度显示
- 考虑用 async/await 替代 subprocess.run，支持更好的并发控制

---

### Q1.4: 为什么 DashScope 需要注入 cache_control marker 才能触发 cache？

**解决的问题**：

DashScope 的 OpenAI-compatible endpoint 只有在请求中包含 Anthropic 风格的 `cache_control: {"type": "ephemeral"}` marker 时，才会返回 `cached_tokens` 字段。GenericAgent 的 NativeOAISession 不会自动注入这个 marker，导致 cache hit rate 为 0。

**实现**（`proxies/dashscope_cache_proxy.py`）：

```python
def add_cache_control(messages):
    # 找到最后一条 user/assistant 的 text content
    # 注入 cache_control: {"type": "ephemeral"}
    # 这是一个 "breakpoint" —— marker 之前的所有内容都可被缓存
```

**为什么是 "breakpoint" 模型**：

LLM provider 的 cache 机制通常是 **prefix caching**：如果请求 A 和请求 B 的前 N 个 token 完全相同，B 可以复用 A 的 KV cache。`cache_control` marker 告诉 provider "在这个位置标记一个 breakpoint，之前的内容是稳定的"。

在多轮对话中：
- Turn 1: `[system, user1, assistant1, user2]` → 标记 user2
- Turn 2: `[system, user1, assistant1, user2, assistant2, user3]` → 标记 user3

因为前缀相同，Turn 2 可以复用 Turn 1 的 cache。这就是为什么 cache hit rate 随着 turn 数增加而升高。

**局限性**：

1. **Provider 锁定**：这个 proxy 是 DashScope 特定的。如果换到 OpenAI 或 Anthropic 的原生 API，cache 机制完全不同（OpenAI 用 `prompt_cache_hit_tokens`，Anthropic 用 `cache_creation_input_tokens` + `cache_read_input_tokens`）。

2. **Cache 命中率依赖对话结构**：如果 agent 在不同 turn 之间插入了大量不同的 context（比如每次 turn 都读取不同的文件），前缀不一致，cache hit rate 会下降。

3. **Proxy 本身有延迟**：每个请求多经过一跳 proxy，增加了约 5-10ms 延迟。在 3600s timeout 的场景下可忽略，但在低延迟场景下需要考虑。

**改进方向**：

- 支持多种 provider 的 cache 机制，自动检测并注入对应的 marker
- 考虑 client-side prefix hashing，预测 cache hit rate 并调整请求策略

---

## 第二类：实验和方案验证能力

> 考察点：怎么证明方案有效，实验设计细节，对结果的深入理解

---

### Q2.1: Bare vs Full adapter 的实验设计怎么保证是公平对比？

**实验设置**：

| 条件 | Bare adapter | Full adapter |
|------|-------------|-------------|
| LLM | GLM 5.1 | GLM 5.1 |
| Task set | Full 350 | Full 350 |
| Docker image | 相同 | 相同 |
| Prompt | 相同（default.txt） | 相同（default.txt） |
| Timeout | 3600s | 3600s |
| Patch 来源 | **agent 输出的 unified diff** | **runner 侧 git diff** |
| Workspace prep | 最小化 | 完整（future-commit cleanup + gitignore） |

**关键控制变量**：

这个实验**不是**组件消融（ablation），而是**完整方案 vs 最小可行方案**的对比。Bare adapter 只做最低限度的 Docker 集成和公平性限制（禁止网络），不做 workspace 对齐、future-commit cleanup、shared phase prompting、git-based patch extraction。

**为什么这样设计**：

1. **回答核心问题**：adapter 是"工程包装"还是"必要条件"？如果 bare adapter 能达到 60%+ 的 Pass@1，说明 adapter 只是锦上添花；如果只有 19.1%，说明没有 adapter 通用 Agent 根本无法被 SWE-bench 评分。

2. **避免虚假归因**：如果做单组件消融（比如只去掉 future-commit cleanup），无法说明 "整个 adapter 是否必要"。用完整方案 vs 最小方案的对比，直接回答整体效果。

**面试可追问**：为什么不做一个 5 个组件的 ablation study？

**答**：
- 组件之间有交互：比如 future-commit cleanup 和 patch cleaning 可能有耦合，单独消融会误判
- 论文的目标是证明 "adapter 整体是否必要"，不是 "哪个组件最重要"
- 350 instance × 2 条件 = 700 runs 已经很贵了，再加 5 个消融条件 = 2100 runs，成本不允许

---

### Q2.2: Lite-80 的验证怎么证明它不只是"拟合了校准集"？

**验证策略**：

1. **17 列 calibration + 3 个 gate**：
   - R-A/R-B/R-C：resolve-rate parity gates
   - C-A/C-B/C-C：cost parity gates
   - Operational composite gate：所有 gate 同时 pass

2. **Cross-claw check**（不在 calibration pool 中的组合）：
   - 5 claws × 2 models = 10 个组合
   - Mean absolute Lite-full difference: 1.88pp
   - Max difference: 3.68pp (nanobot × Qwen 3.6-flash)

3. **Per-language parity**：
   - Go, JS/TS, PHP, Python 都在 1pp 以内
   - 最大偏差：C/C++ +2.94pp, Ruby +2.65pp

4. **K-sweep sensitivity**：
   - 扫描 K=1 到 K=20
   - 在 margin、restart、seed、mirror-parity 等 perturbation 下测试
   - K=10 是所有 scenario 都 pass 的最小点

**面试可追问**：如果我有一个新模型，用 Lite-80 评测的结果能代表 full-350 吗？

**答**：
- **大致可以，但有 caveat**。Lite-80 的 calibration pool 包含 9 个 model + 5 个 claw，覆盖了广泛的 capability 范围（48.6% 到 78.0% Pass@1）。新模型如果在这个范围内，Lite-80 的近似误差通常在 2-3pp。
- **但如果新模型的行为模式完全不同**（比如在某个语言上特别强或特别弱），Lite-80 可能不准。因为每个语言只有 10 个 instance，语言内的分布可能不代表 full-350。
- **建议**：先用 Lite-80 做快速迭代，最终报告用 full-350。

---

### Q2.3: Cache hit rate 的差异怎么影响成本分析？

**核心数据**：

| Claw | Model | Cache Hit Rate | Total Cost | Input Tokens |
|------|-------|---------------|-----------|-------------|
| OpenClaw | GLM 5.1 | 96.5% | $277.0 | 27.6M |
| ZeroClaw | GLM 5.1 | 90.4% | $383.4 | 989.7M |
| Generic | GLM 5.1 | 66.8% | $85.8 | 99.7M |
| Generic | Qwen 3.6-flash | 74.7% | $14.5 | 103.1M |

**为什么 ZeroClaw input tokens 是 OpenClaw 的 36 倍**：

ZeroClaw 可能把完整的文件内容放在 context 里（"文件越大，读取越多"），而 OpenClaw 有更高效的文件读取策略（可能只读相关行或用 grep 定位）。

**成本公式**：

```
cost = (input_tokens - cache_read_tokens) * fresh_input_price
     + cache_read_tokens * cache_read_price
     + output_tokens * output_price
```

对于 GLM 5.1：
- fresh_input: $0.00000098/token
- cache_read: $0.000000182/token (约 1/5 的 fresh price)
- output: $0.00000308/token

**面试可追问**：ZeroClaw 的 cache hit rate 90.4% 但成本比 OpenClaw 高 38%，为什么？

**答**：
- ZeroClaw 的 input tokens 是 OpenClaw 的 36 倍（989.7M vs 27.6M）
- 即使 cache hit rate 更高，**fresh input tokens** 的绝对数量仍然巨大
- 假设 cache_read 价格是 fresh 的 1/5：ZeroClaw 的 effective cost ≈ (989.7M × 9.6% × $0.98/M) + (989.7M × 90.4% × $0.182/M) ≈ $93.2M + $163.4M ≈ $256.6M
- 这说明 **token usage 比 cache hit rate 更重要**：减少 token 使用量的收益远大于提高 cache hit rate

---

## 第三类：问题定位能力

> 考察点：遇到问题怎么排查，思路是什么，怎么定位根因

---

### Q3.1: 如果一个 claw 的 Pass@1 突然下降了 10pp，你怎么排查？

**排查思路**（从外到内）：

**Step 1: 确认是不是评测环境问题**

```bash
# 检查 Docker 镜像是否正确
docker image inspect sweb.eval.x86_64.<instance_id>:latest

# 检查 predictions.jsonl 格式是否正确
python3 -c "from claw_swebench.prediction import validate_prediction_file; print(validate_prediction_file('predictions.jsonl'))"

# 检查是否有 instance 被 skip
grep '"state": "failed"' artifacts/<run_id>/state.jsonl | wc -l
```

**Step 2: 确认是不是 patch 质量问题**

```bash
# 检查 empty patch 比例
grep '"patch_empty": true' artifacts/<run_id>/state.jsonl | wc -l

# 检查 apply failure 比例
# (在评估日志里搜索 "apply failed" 或 "patch does not apply")
```

**Step 3: 看 agent 日志**

```bash
# 随机抽 10 个 failed instance，看 agent_stdout.log
for dir in artifacts/<run_id>/*/; do
    instance=$(basename $dir)
    state=$(jq -r '.state' "$dir/metadata.json")
    if [ "$state" = "failed" ]; then
        echo "=== $instance ==="
        tail -50 "$dir/agent_stdout.log"
    fi
done
```

**Step 4: 对比 baseline**

```bash
# 和之前成功的 run 对比
diff <(jq -r '.instance_id' artifacts/old_run/predictions.jsonl | sort) \
     <(jq -r '.instance_id' artifacts/new_run/predictions.jsonl | sort)
```

**Step 5: 检查 LLM API**

```bash
# 看是否有 rate limit / timeout / error
grep -i "error\|timeout\|rate.limit" artifacts/<run_id>/*/agent_stderr.log
```

**常见根因排序**：

1. **API key 过期或额度用完** → agent 直接失败
2. **Docker 镜像不匹配** → git diff 找不到正确的 base_commit
3. **Agent 超时** → timeout 设置太短或 agent 陷入死循环
4. **Model 更新** → provider 静默更新了模型版本
5. **Patch 清洗过于激进** → clean_patch 误删了有效改动

---

### Q3.2: GenericAgent 的 cache hit rate 从 97% 突然降到 67%，怎么定位？

**排查过程**（实际发生过的问题）：

**Step 1: 确认是 proxy 问题还是 agent 问题**

```bash
# 检查 proxy 是否还在运行
curl http://localhost:18093/v1/models

# 检查 proxy 日志
tail -100 /tmp/dashscope_proxy_usage.jsonl
```

**Step 2: 检查请求是否经过 proxy**

```bash
# 检查 GA 的 mykey.py 配置
cat claw_configs/generic/mykey.py | grep apibase
# 应该指向 http://host.docker.internal:18093/v1
```

**Step 3: 检查 cache_control 是否被注入**

在 proxy 中加 debug log：

```python
def add_cache_control(messages):
    # ... 原有逻辑 ...
    print(f"[DEBUG] Injected cache_control on message {i}", flush=True)
```

**Step 4: 发现根因**

**根因**：DashScope 的一个 bug——当 assistant message 的 content 为空字符串时（agent 只做了 tool_calls 没有输出文本），cache 机制完全失效。

**修复**：

```python
def normalize_empty_assistant_content(messages):
    for msg in messages:
        if msg.get("role") != "assistant":
            continue
        content = msg.get("content")
        if content == "" or content is None:
            msg["content"] = " "  # 替换为单个空格
```

**验证**：修复后 cache hit rate 从 67% 回到 97%。

**面试总结**：这个问题的排查路径是 "确认现象 → 缩小范围 → 深入细节 → 找到根因 → 修复验证"。关键是不要猜测，而是用数据说话。

---

### Q3.3: 如果 patch 越来越 empty，怎么分析原因？

**排查思路**：

**Step 1: 区分 "agent 没做事" vs "agent 做了但被回退"**

```bash
# 看 agent_stdout.log 中有没有文件编辑操作
grep -l "sed\|cat >\|edit\|write" artifacts/<run_id>/*/agent_stdout.log | wc -l

# 看中间 diff（如果有的话）
# 如果没有中间 diff，说明 agent 可能从未尝试编辑
```

**Step 2: 分析 prompt 是否有效**

```bash
# 看 agent 是否理解了任务
grep -i "Phase 1\|READING\|EXPLORATION" artifacts/<run_id>/*/agent_stdout.log | wc -l

# 如果 agent 没有按照 8 阶段 prompt 工作，可能是 prompt 渲染有问题
head -20 artifacts/<run_id>/<random_instance>/prompt.txt
```

**Step 3: 检查 agent 是否被工具限制**

```bash
# OpenClaw: 检查 deny list 是否过于激进
cat ~/.openclaw/openclaw.json | jq '.agents.list[0].tools.deny'

# NanoBot: 检查是否清理了工作文件
docker exec <container> ls /testbed/AGENTS.md 2>/dev/null
```

**Step 4: 检查 LLM 是否返回了有意义的响应**

```bash
# 看最后几个 turn 的输出
tail -100 artifacts/<run_id>/<random_instance>/agent_stdout.log
```

**常见原因**：

1. **Prompt 模板渲染失败**：`{problem_statement}` 没有被替换，agent 收到了空的 issue 描述
2. **Agent 超时过早**：timeout 设置太短，agent 还在探索阶段就被 kill
3. **工具被禁用过多**：比如 OpenClaw 的 deny list 包含了 `terminal`，agent 无法运行测试
4. **LLM 能力不足**：小模型（如 Seed 2.0-mini）可能无法理解复杂的 codebase

---

## 第四类：工程落地能力

> 考察点：理论到实践的差距，系统稳定性，可扩展性，实际部署考量

---

### Q4.1: 如果要把 Claw-SWE-Bench 从实验系统变成生产级评测服务，需要改什么？

**当前系统的局限**：

| 问题 | 现状 | 生产级要求 |
|------|------|-----------|
| 并发控制 | ThreadPoolExecutor，手动 file lock | 需要分布式任务队列（Celery/RQ） |
| 错误恢复 | 手动 resume（读 state.jsonl） | 需要自动重试 + 指数退避 |
| 资源管理 | 本地 Docker，手动清理 | 需要容器编排（K8s）+ 资源池 |
| 监控 | 日志文件 | 需要 Prometheus + Grafana |
| API key 管理 | 环境变量 + 配置文件 | 需要 secret manager（Vault） |
| 结果存储 | 本地文件系统 | 需要对象存储（S3）+ 数据库 |

**具体改造方案**：

**1. 任务队列化**

```python
# 当前：ThreadPoolExecutor
with ThreadPoolExecutor(max_workers=3) as executor:
    futures = {executor.submit(run_one_instance, inst): inst for inst in to_run}

# 生产级：Celery + Redis
@app.task(bind=True, max_retries=3)
def run_instance_task(self, instance_id, claw_name, model_name, run_id):
    try:
        return run_one_instance(instance_id, claw_name, model_name, run_id)
    except Exception as exc:
        raise self.retry(exc=exc, countdown=2 ** self.request.retries)
```

**2. 容器资源池**

```python
# 当前：每次 run_one_instance 都 docker run + docker rm
# 生产级：预创建容器池，复用容器（只重置 /testbed）

class ContainerPool:
    def __init__(self, image_name, pool_size=10):
        self.pool = Queue()
        for _ in range(pool_size):
            container = self._create_container(image_name)
            self.pool.put(container)

    def acquire(self):
        return self.pool.get(timeout=300)

    def release(self, container):
        self._reset_container(container)
        self.pool.put(container)
```

**3. 结果持久化**

```python
# 当前：写本地 JSONL
with open(predictions_path, "a") as f:
    f.write(json.dumps(prediction) + "\n")

# 生产级：写数据库 + S3
def save_prediction(prediction, run_id):
    # 写数据库（用于查询和统计）
    db.predictions.insert_one({
        "run_id": run_id,
        "instance_id": prediction["instance_id"],
        "model_patch": prediction["model_patch"],
        "created_at": datetime.utcnow(),
    })
    # 写 S3（用于备份和重放）
    s3.put_object(
        Bucket="claw-swe-bench",
        Key=f"predictions/{run_id}/{prediction['instance_id']}.json",
        Body=json.dumps(prediction),
    )
```

---

### Q4.2: Docker 容器内的 agent 崩溃了但没被 subprocess 捕获，怎么处理？

**问题**：当前的 timeout 机制只覆盖了 subprocess 层面：

```python
try:
    result = subprocess.run(cmd, timeout=self.timeout + SUBPROCESS_TIMEOUT_BUFFER)
except subprocess.TimeoutExpired:
    # 只捕获 subprocess 超时
```

但如果 agent 进程在容器内 crash（比如 OOM killed），subprocess 可能返回 exit_code=137 而不是 raise exception。

**解决方案**：

```python
def send_task(self, prompt, agent_id, container_name, ...):
    # 1. 检查容器是否还活着
    def is_container_running():
        result = subprocess.run(
            ["docker", "inspect", "-f", "{{.State.Running}}", container_name],
            capture_output=True, text=True,
        )
        return result.stdout.strip() == "true"

    # 2. 带心跳的执行
    proc = subprocess.Popen(cmd, ...)
    while proc.poll() is None:
        if not is_container_running():
            proc.kill()
            return AgentResult(success=False, finish_reason="container_crashed", ...)
        time.sleep(5)  # 每 5 秒检查一次

    # 3. 检查 exit code
    if proc.returncode == 137:  # OOM killed
        return AgentResult(success=False, finish_reason="oom", ...)
```

---

### Q4.3: 怎么保证评测结果的可复现性？

**当前系统的复现性保障**：

1. **Docker 镜像固定**：`sweb.eval.x86_64.<instance_id>:latest` 是确定性的
2. **base_commit 固定**：每个 instance 的起始 commit 是确定的
3. **Prompt 固定**：`prompts/default.txt` 是确定性的
4. **Timeout 固定**：3600s 是确定性的

**但仍有不确定性来源**：

1. **LLM API 的不确定性**：temperature > 0 时，相同输入可能得到不同输出
2. **Docker 环境的不确定性**：不同机器的 Docker 版本、内核版本可能影响行为
3. **网络延迟的不确定性**：API 响应时间不同，可能导致 agent 在 timeout 内完成的 turn 数不同

**改进方案**：

```bash
# 1. 固定 LLM temperature
# 在 claw config 中设置 temperature=0

# 2. 记录完整环境信息
python3 -c "
import docker, platform, sys
client = docker.from_env()
print(f'Python: {sys.version}')
print(f'Platform: {platform.platform()}')
print(f'Docker: {client.version()}')
" > artifacts/<run_id>/environment.txt

# 3. 记录每个 instance 的 seed（如果用到了随机数）
# 在 metadata.json 中添加 seed 字段

# 4. 多次运行取平均
# 生产级评测应该跑 3-5 次，报告 mean ± std
```

---

### Q4.4: 如果评测跑到一半机器挂了，怎么恢复？

**当前的 resume 机制**：

```python
# orchestrator.py:run_batch()
completed_ids = _load_completed_ids(state_path) if resume else set()
to_run = [inst for inst in instances if inst["instance_id"] not in completed_ids]
```

**问题**：

1. **正在运行的 instance 状态丢失**：如果机器在 `run_one_instance` 执行过程中挂掉，state.jsonl 中不会有这个 instance 的记录，下次 resume 会重新跑它。但如果 agent 已经修改了 Docker 容器内的文件，重新跑可能有问题。

2. **Docker 容器泄漏**：机器挂掉后，正在运行的 Docker 容器不会被清理。

**改进方案**：

```python
# 1. 用 Docker container name 做幂等性检查
def run_one_instance(instance, adapter, ...):
    container_name = instance_id_to_container(adapter.name, instance["instance_id"])

    # 检查是否有残留容器
    result = subprocess.run(
        ["docker", "container", "inspect", container_name],
        capture_output=True,
    )
    if result.returncode == 0:
        # 有残留容器，先清理
        subprocess.run(["docker", "rm", "-f", container_name])

    # 2. 用文件锁标记 "正在运行"
    lock_file = artifact_dir / ".running"
    lock_file.touch()

    try:
        # ... 正常执行 ...
    finally:
        lock_file.unlink(missing_ok=True)
```

```python
# 3. Resume 时检查 .running 文件
def _load_completed_ids(state_path, artifact_root):
    completed = set()
    running = set()

    # 从 state.jsonl 加载已完成的
    if state_path.exists():
        for line in state_path.read_text().splitlines():
            entry = json.loads(line)
            if entry["state"] in ("patch_collected", "eval_done"):
                completed.add(entry["instance_id"])

    # 从 .running 文件加载正在运行的（需要重新跑）
    for run_dir in artifact_root.iterdir():
        if (run_dir / ".running").exists():
            running.add(run_dir.name)

    return completed, running
```

---

## 第五类：业务与实际场景理解

> 考察点：方案的适用场景，用户关心什么，上线成本，优化优先级

---

### Q5.1: Claw-SWE-Bench 适合什么场景？不适合什么场景？

**适合的场景**：

| 场景 | 为什么适合 |
|------|-----------|
| **Agent harness 开发** | 开发新 claw 时，用 Lite-80 快速迭代，用 full-350 做最终评测 |
| **LLM 选型** | 固定 claw，比较不同模型的 coding 能力 |
| **学术研究** | 研究 harness × model 交互、adapter 设计、prompt engineering |
| **CI/CD 集成** | 每次 harness 更新后，跑 Lite-80 做回归测试 |

**不适合的场景**：

| 场景 | 为什么不适合 |
|------|-------------|
| **生产环境代码修复** | 评测环境是隔离的 Docker，无法访问生产数据库/服务 |
| **非 GitHub issue 的任务** | 只支持 "fix this bug" 类型的任务，不支持 "add feature" 或 "refactor" |
| **实时交互式评测** | 当前是 batch 模式，不支持 streaming 或实时反馈 |
| **跨 repo 评测** | 每个 instance 是独立的 repo，无法评测跨 repo 的依赖关系 |

---

### Q5.2: 如果资源有限，只能优化一个环节，应该优化哪个？

**成本拆解**（以 OpenClaw × GLM 5.1 为例）：

| 环节 | 占总成本比例 | 优化空间 |
|------|-------------|---------|
| LLM API 调用 | ~95% | 减少 turn 数、优化 prompt 长度、提高 cache hit rate |
| Docker 运行 | ~3% | 优化镜像大小、复用容器 |
| 评测 harness | ~2% | 并行化 |

**结论**：应该首先优化 **LLM API 调用成本**。

**具体优化策略**（按 ROI 排序）：

1. **换更便宜的模型**（ROI 最高）
   - DeepSeek-V4 Flash: $8.2, Pass@1=70.3%（vs GPT 5.5: $1399, Pass@1=78.0%）
   - 成本降低 170 倍，Pass@1 只降 7.7pp

2. **用 Lite-80 替代 full-350**
   - 成本降到 23%，Pass@1 近似误差 <1pp

3. **提高 cache hit rate**
   - 注入 cache_control marker（DashScope 特定）
   - 优化 agent 的 context 管理，减少不必要的 token 重复

4. **减少 agent turn 数**
   - 当前 max_turns=300，很多 instance 只需要 50-100 turns
   - 可以用 "early stopping"：如果连续 N 个 turn 没有产生新的 diff，提前终止

5. **优化 prompt 长度**
   - 当前 default.txt 有 81 行，每个 turn 都要发送
   - 可以用 prompt compression 或只发送必要的阶段

---

### Q5.3: 上线一个 Agent 评测服务，用户最关心什么？

**用户画像与需求**：

| 用户 | 关心指标 | 为什么 |
|------|---------|--------|
| **Agent 开发者** | Pass@1, turn count, 失败 case 分析 | 需要定位 harness 的弱点 |
| **LLM 提供商** | Pass@1, cost, latency | 需要证明模型的 coding 能力 |
| **学术研究者** | 可复现性, 公平性, 详细的 per-instance 结果 | 需要写论文、做对比 |
| **企业决策者** | ROI, 上线成本, 维护成本 | 需要决定是否采用 |

**核心功能优先级**（P0 > P1 > P2）：

```
P0: Pass@1 评测 + per-instance 结果 + 成本统计
P1: Lite-80 快速评测 + 结果对比 + 失败 case 分析
P2: 多次运行取平均 + 实时进度 + API 集成
```

---

### Q5.4: 如果你是面试官，会怎么考察候选人对这个项目的理解？

**考察维度**：

1. **是否理解核心 insight**（不只是复述结果）
   - 问："为什么 harness 的影响和 model 一样大？"
   - 好的回答：能解释 agent loop、tool interface、stopping policy 的差异如何影响最终结果

2. **是否理解工程 tradeoff**
   - 问："为什么用 git diff 而不是让 agent 输出 patch？"
   - 好的回答：能讲清楚格式脆弱性、输出形态不统一、agent 语义 vs repo 状态变化

3. **是否理解局限性**
   - 问："这个评测有什么问题？"
   - 好的回答：能指出 single-run variance、harness × model 交互未完全分解、成本依赖 provider pricing

4. **是否有动手经验**
   - 问："你实际跑过这个评测吗？遇到了什么问题？"
   - 好的回答：能讲具体的问题（比如 Docker 镜像不兼容、API rate limit）和解决方案

5. **是否有业务视角**
   - 问："如果公司要上这个评测，你会怎么做？"
   - 好的回答：能讲成本优化、用户需求、优先级排序

---

## 附录：面试话术模板

### 项目介绍（30 秒版本）

> "Claw-SWE-Bench 解决了 SWE-bench 评测中 harness 和 model 混淆的问题。我们设计了一个 adapter protocol，让通用 Agent（如 OpenClaw）能接入 SWE-bench 的评分体系。核心创新是 runner-side patch extraction——agent 只管编辑文件，patch 由 runner 从 git diff 采集。实验证明 harness 选择带来的 Pass@1 差异（27pp）和 model 选择（29pp）几乎一样大。"

### 遇到的困难（1 分钟版本）

> "最大的技术挑战是 DashScope 的 cache 机制。我们发现 GenericAgent 的 cache hit rate 突然从 97% 降到 67%，排查了两天才发现是 DashScope 的一个 bug：当 assistant message 的 content 为空时（agent 只做了 tool calls），cache 完全失效。我们在 proxy 层加了一个 normalize_empty_assistant_content 函数，修复后 cache hit rate 恢复到 97%。这个问题让我学到：LLM provider 的 API 有很多文档里没写的 edge case，需要在 proxy 层做防御性编程。"
