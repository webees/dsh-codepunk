# 角色分模型路由选型表（references/model-routing.md）

> dsh-deepseek（官方 `dsh-llm-deepseek` 适配器）能力落地方案。
> **现行事实（DSH NEXT 2.0.24-next / 内核 `@deepseek-ai/dsh` 0.2.2-rc.5，2026-12-12 复核）**：子代理**默认继承父会话的实时路由**——
> `resolveChildAgentOptions(parent, requested)` 以 `parentAgentOptionsForDelegation(parent)`
> 为基底（读父请求头 `config` 的 provider/model/reasoningEffort/maxTokens），再用 `requested` 覆盖。
> 故**不强制**声明 `agentOptions`：留空即随父路由；仅在需**偏离**父路由（如给某岗降档/换型号）时才显式声明，
> 且显式声明会**覆盖**父 `reasoningEffort`。
> 12 个本地 spawn 角色固定为可续行会话（D088，与路由无关）：one-shot 被 429 打断即整轮报废，
> 且无法按断点续行。工具面由各角色独立 Agent Preset 固定，不在派遣条目上声明。
> 回退链「主 provider → 备 1 → 本地兜底」，同一路由连续失败 ≥3 次由 run-lead 切换（细则见 model-fallback.md）。
> 取代 D080（2026-08-26「全岗位只允许 deepseek-v4-flash，禁 pro」）——D080 的档位纪律（**只用 flash 档，禁 pro/max**）继续有效，
> 换的是 provider 与型号名。沿革与判据见本文 §五。
> **接入方式已源码实证**：`dsh-tool-subagent` Config schema 支持 `agentOptions: { provider, model, maxTokens }`（每岗可配）。
> ⚠ **D090 的前提已反转**：其「删 agentOptions 后子代理不继承父模型」是 2026-09-05/06 在**旧构建**上的实测；
> 现行 0.2.2-rc.5 源码为「父路由为基底、requested 覆盖」，故该前提不再成立（见 §五）。
> 溯源：`benchmarks/dsh-deepseek-analysis.md`（10 一手来源）+ 本地源码核对（2026-08-26）+ 一次实跑故障取证（2026-09-05）。

## 一、岗位 × 模型路由表

| 岗位 | 路由来源 | thinking effort | 理由（成本/质量杠杆） |
|---|---|---|---|
| **sdet（验收）** | 继承父会话（默认） | 默认 | 统一 flash 档（档位纪律承自 D080） |
| **squad-lead（调度）** | 继承父会话（默认） | low | 巡检/汇报是信息整理，低档足够；省 token |
| **engineer（实现）** | 继承父会话（默认） | low | 写集实现以执行验证为准（D077 Iron Law），thinking 非主杠杆 |
| **proc-audit（审计）** | 继承父会话（默认） | 默认 | 统一 flash 档 |
| **subagent / subagent_fork（通用）** | 继承父会话（默认） | 默认 | 默认继承父路由；仅在需偏离时显式声明 |
| **docs / research / people / product / sys-arch / code-review / release-eng** | 继承父会话（默认） | 默认 | 职能岗以流程与文件为核心，flash 足够；深挖场景临时覆盖 |
| **vision 岗（若引入）** | 主 provider 的视觉档模型 | 默认 | 需图像输入时单独接线（尚未启用） |

> 实施姿态（现行）：**12 个本地 spawn 角色固定可续行 + 路由默认继承父会话**
> （2.0.24-next / 0.2.2-rc.5 实测；本仓不再硬编码 provider/model，公开预设不宜内置私有取值）。
> 历史姿态 D090「13 岗位全部显式 agentOptions」的前提已反转，仅作沿革保留。
> 例外：`subagent_codex` / `subagent_claude_code` 是外部后端（`provider: codex` / `claude-code`，`maxDepth: provider-managed`），
> 不套本表，也不得被改成主 provider 路由。
> **本预设中这两个条目 `disabled: true`**（需本地安装对应 CLI 才能用）：如需启用，把 `agent.cordis.yml` 中对应条目的 `disabled` 去掉，并确认 CLI 在 PATH 内；其子代理为一次性（外部后端无 `prepareContinuable`，见 harness-alignment），不受岗位白名单约束。

## 二、成本杠杆纪律（D078，基于 dsh-deepseek 定价）

1. **thinking effort 按角色**：低价值/高频岗 `off|low`（巡检/标题/清单），深挖岗 `high|max`（验收/审计/复杂推理）；thinking 下 `temperature/top_p` **静默无效**——不要用采样参数调发散度。
2. **错峰调度**：peak 为工作日 01:00–04:00 与 06:00–10:00 UTC（价 2×）；批量/重跑/大会话放 off-peak 直接减半。执行：`runs/` 定时任务（dsh-schedule）或 run-lead 排程。
3. **KV cache 是主杠杆**：cache-hit 输入价 ≈ 1/30（flash $0.007 vs $0.22/1M）；**prefix 稳定性 > 一切**——避免频繁改 prompt/schema（每次从头失效）；reasoning passback 逐轮追加天然破前缀（长工具链会话留意）。
4. **token 归因可编程**：usage 三通道（prompt hit/miss + completion + `reasoning_tokens` 单列）——评分/成本报告按角色核算「思考强度 vs 产出」。
5. **1M context 不自动 clamp**：适配器校验正数但**不收敛**到 contextWindow；部署自配 `maxTokens`（默认 256k）防溢出（`CONTEXT_WINDOW_EXCEEDED` 有稳定错误码）。

## 三、已知限制（接线时勿踩）

- `tool_choice` 未映射（MVP cut）——不要依赖强制工具选择。
- 图片仅输入侧 durable attachment；外部 URL/assistant 图像输出不支持。
- `models:` 列表**整体替换**（无按 key 合并）；模型 id 未列入目录仍可直通（advisory）。
- developer preview：官方承诺 breaking changes；依赖锁定 + 升级演练常态（README 版本监控联动）。

## 四、待运行验证项（静态已核、运行/账单依赖）

| 项 | 状态 | 验证方案 |
|---|---|---|
| agentOptions 覆盖可达 | ✅ 源码实证（schema + child-agent 继承链） | — |
| reasoning passback 行为 | ✅ 源码实证（reasoning_content 逐字回传） | — |
| maxTokens clamp | ✅ 实证不 clamp（正数校验 + 默认 256k） | — |
| pro 500 并发 vs M 规模并行 | ⏳ 运行依赖 | 3 组并行实跑测 429 触发 + retryPolicy（默认 5 次） |
| off-peak 错峰收益 | ⏳ 账单依赖 | 同工单 peak/off-peak 双跑比对账单 |
| 1M context 真实承载 | ⏳ 运行依赖 | 长会话（≥50 轮工具型）观测水位 + CONTEXT_WINDOW_EXCEEDED 率 |
| vision-exp 流程落地 | ⏳ 场景依赖 | 有 UI/图表验收需求时验证 Files API 路径 |

## 五、决策沿革（为什么换掉 deepseek-official）

| 决策 | 日期 | 内容 | 状态 |
|---|---|---|---|
| D080 | 2026-08-26 | 全岗位 `deepseek-official / deepseek-v4-flash`，禁 pro | **已被 D087 取代**（档位纪律"只用 flash、禁 pro/max"仍有效） |
| D087 | 2026-09-05 | 旧构建历史：全岗位统一外部 provider，当时 13 个岗位显式接线 → 二次修订删 agentOptions「继承主进程」 | ⚠ 历史记录；继承主张已被 D090 实测反驳 |
| D090 | 2026-09-06 | 旧构建历史：当时 13 个岗位**必须同时**显式 agentOptions（部署方自配 provider/model）+ continuable | ⚠ **前提已反转**（当时构建下孩子落产品默认；现行构建默认继承父路由），仅可续行要求仍有效（D088） |
| **反转实测** | 2026-10-05 | `dsh-subagent/lib/index.js`：`resolveChildAgentOptions` 以 `parentAgentOptionsForDelegation(parent)` 为基底，注释明写「继承父 provider/model/reasoningEffort/maxTokens，除非请求覆盖」 | **现行**：agentOptions 改为「按需偏离」而非必配；旧构建的 13 处配置记录仅作沿革 |

**D087 触发事实**（一次实跑取证，非推测）：

1. 三席实现子代理与评审子代理启动即失败，报错为「Model '<裸名>' is not available.
   Supported models: <带前缀的型号名列表>」—— 上游已改用**带前缀的型号名**，
   而本地 `models:` 目录里登记的是**裸名**（两种命名口径不一致）。
2. 该 baseURL 为**本地代理端点**；同一端点的另一 provider 已按前缀名登记，可作旁证。
3. 故障期间子代理会话日志显示每轮 `llm/retry` 16–21 次、**工具调用数 0**，
   却向主会话回报"已落盘/已 commit"——主会话用 `git log`/`reflog`/全盘 `find` 证伪。
   结论：**路由失效会让子代理退化成纯文本幻觉**，比慢更糟，必须显式修路由而非靠继承。
4. 主会话当时的路由工作正常 → 选它作为全岗位统一路由，
   顺带消除"部分岗位显式、部分继承"的双轨不确定性。

**回滚条件**：若 `deepseek-official` 目录修正（裸名 ↔ 前缀名对齐）且实跑探针通过，
旧构建下可把当时的 13 处 agentOptions 改回；现行 12 个角色 preset 不强制声明 agentOptions。改回前必须先跑一次最小探针子代理验证，不接受"应该好了"。

## 六、生效条件与失效放大器（D090 旧构建补录，2026-09-06 实跑取证）

改完 `agent.cordis.yml` 不等于改完就生效。三条必须记住的机理：

1. **工具挂载在会话创建时冻结**（承重）。旧构建下岗位子代理的 `agentOptions` 随父会话的工具实例一次性解析，
   之后**父会话派生的所有子代理都继承那份旧路由**，与磁盘上的预设文件无关。
   实测：22:50 改完预设 → 00:17 由旧会话（06:48 创建）派生的探针仍报 `deepseek-v4-flash`；
   而 00:30 新建会话派生的探针零错误通过。
   **结论：路由变更后必须新开对话**；旧对话（含其 goal、工作房、子代理）不可救，只能弃用。
   预设发现层本身是热读的（`dsh-agent-presets/discovery` 每次调用重读根目录），**不需要重启 app**。
2. **`retryPolicy.mode: always` 是放大器，不是保险**。`always` 无重试上限、且不区分错误类型
   （`dsh-llm/lib/index.js` 的 `alwaysPolicySchema` 只有 `mode` + `backoff`，没有 `retryableCodes`），
   于是 `INVALID_REQUEST`(400) 这类**永久性错误**会被无限重试：实测单轮 40+ 次、每次 30 秒，
   把一次配置错误放大成整轮死锁。`mode: normal` 才按 `retryableCodes`
   （默认 EMPTY_RESPONSE / RATE_LIMIT / SERVER / TIMEOUT / TRANSPORT）区分可恢复与永久。
   已把 `~/.dsh/settings.yaml` 的 `llm-deepseek.retryPolicy` 改为 `normal / maxRetries: 3 / 500ms→10s`。
   **2026-09-06 现状**：用户改判「模型请求失败必须无条件无限重试」——全部 5 路由
   `mode: always`（500ms→30s 指数退避 + jitter 0.1）。本段 normal/3 是 D087 时代的历史取舍记录；
   当前采用 always（见 D086 限流自适应 + 用户指令），永久错误风险由 D089 回退机制对冲。
3. **目录 id 必须与上游实况一致**。`llm-deepseek.models` 原登记裸名 `deepseek-v4-flash`，
   而 `:3457` 代理只认前缀名 → 已改为 `deepseek/deepseek-v4-flash`；
   上游未提供的 `deepseek-v4-pro` 与 `deepseek-v4-flash-vision-exp` 两条**注释留存**
   （留在目录里等于在模型选择器里埋一颗必炸的按钮）。
   注意 §三 那条"模型 id 未列入目录仍可直通（advisory）"：本地目录**不拦**未知 id，
   请求照发到上游，所以真正的报错来自上游 400，而不是本地校验。

**变更后自检（MUST，2 分钟内可做完）**：新开对话 → 派一个最小探针子代理（只让它 `echo` 一条命令、
明确禁止写文件）→ 探针回报无 `llm/retry` 且工具调用数 ≥1，才算路由真的换过来了。
探针回报"成功"但 git 工作区（工作树）无变化时，按 D077 反幻觉纪律以 `git log` / 目录 mtime 证伪，不接受叙述。
