# 学到的技能总览（references/learned-skills.md）

> dsh-codepunk 历次迭代学到的外部技能/技巧及其落地决策号（技能索引 + 溯源单）。与 `standard.md`（编号权威释义）互补：standard 管编号定义，本文件管「从哪学到什么、应用到哪」。
> 维护：文档小组在每次借鉴落地时追加一行；run-lead 审定。版本列按 D083 §四 标记（v1.0 应用、升级递增、升级历史追记行下）。

## 技能清单（按决策号序）

| 决策号 | 学到什么（技能本质） | 来源（仓库/文档，License） | 应用到哪 | 版本 |
|---|---|---|---|---|
| **D024** | 并行软上限：S=1 / M=3 / L=6（本预设自律上限，非平台字段） | 流程设计（三档规模） | SKILL §2 ③ | v1.0 |
| **D031** | 双门闩齐即自动开工，不必再等人工点头 | 流程设计 | SKILL.md §2 ③ | v1.0 |
| **D034** | goal active 前 `product_acceptance[]` 必须非空 | 流程设计（验收先决条件） | SKILL.md §2 ① / artifacts.md | v1.0 |
| **D035** | sponsor 通道与 goal 终裁/确认记时归工程主责（`user_confirmed_at`） | 流程设计（sponsor 通道） | SKILL.md §2 ① / agent.cordis.yml | v1.0 |
| **D038** | 需求变更只走 `change_orders`（proposed→applied→closed） | 流程设计（变更管控） | SKILL.md §3 R6 / artifacts.md | v1.0 |
| **D065** | sponsor 可随时投喂信息，按类分诊并入 | 流程设计（sponsor 投喂） | SKILL.md §2 ① | v1.0 |
| **D066** | goal 自动续行 / 子代理回报自动递送：create 即 armed、idle 自动唤醒、resume 重武装 | DSH 平台机制（源码排查） | SKILL §0.1 / R10 | v1.0 |
| **D067** | checkpoint 断点续行：progress/handoff/evidence 即重放状态，中断后从断点续行 | langchain langgraph（durable execution） | SKILL §2③ | v1.0 |
| **D068** | 门禁即显式节点 + 双侧 guardrail：入口验输入、出口验输出 | crewAI Flow / Google ADK（tool confirmation） | SKILL §2④ | v1.0 |
| **D069** | schema 强约束：evidence/acceptance 生成期机器可校验 | dottxt/outlines + agentskills.io | references/artifacts.md | v1.0 |
| **D070** | 硬信号驱动评分-再规划 + 经验→skill 沉淀回路 | CAMEL（verifiable rewards）/ ChatDev（经验共学习）/ graphify | references/knowledge.md | v1.0 |
| **D071** | 委托契约：单轮受控输出 vs 多轮任务 + 双侧 guardrail | Google ADK Task API / openai swarm handoff | references/roles.md | v1.0 |
| **D072** | 总库语义：运行根统一用户级总库，工程目录零污染 | 自研工作区治理（含迁移/回滚窗） | SKILL §1 / README | v1.0 |
| **D073** | worktree 生命周期：创建登记→回收→prune，分支 refs 留审计 | 实战教训（worktree 残留根因复盘） | SKILL §2⑤/⑥ + knowledge/lessons/ | v1.0 |
| **D074** | 上下文纪律：证据只回引用、汇报≤1500 token、主会话防腐 | Anthropic 上下文工程（context rot/compaction/tool-result） | SKILL P07 + 三席人设 | v1.0 |
| **D075** | 消息层纪律：首行=结论、编号≤5、禁寒暄、调试螺旋防空转 | ayghri/i-have-adhd（ADHD 友好输出，MIT） | SKILL P07 + 全员人设 + R11 | v1.0 |
| **D076** | token 经济学：禁自造缩写/箭头、保护清单、Auto-Clarity 豁免、持久化产物完整行文 | juliusbrussee/caveman（极简输出，MIT） | SKILL P07 + R11 全员参考；sdet 终态拒绝线 / engineer 先取证后改码同源 | v1.0 |
| **D077** | 反幻觉纪律：完成断言须新鲜证据；不确定即明示；知识冲突显式化；防空壳绿；交叉验证 | superpowers vbc + Anthropic 防幻觉指南 + arXiv 综述 | SKILL P07 + sdet 人设 + references/anti-hallucination-rules.md | v1.0 |
| **D078** | 模型路由与成本工程：分岗位模型/thinking/错峰/cache | dsh-llm-deepseek（官方适配器，源码实证 agentOptions 覆盖） | references/model-routing.md | v1.0 |
| **D080** | 撰写标准：方块标签【节名】、禁 ##、一行一节、全角标点、动宾起头、禁修饰副词 | 实战教训 | references/roles.md | v1.0 |
| **D081** | 产出纪律（YAGNI）：七级阶梯+根因修复+简化留痕+自检配额+输出契约+审查五 tag | DietrichGebert/ponytail（~128k★ MIT） | references/anti-overengineering.md / engineer+sdet 人设 | v1.0 |
| **D082** | 文档配图：产出按场景配图+4px 网格+密度 4/10 | cathrynlavery/diagram-design（MIT，39 种视觉类型） | references/diagram-guide.md / docs 人设 | v1.0 |
| **D083** | 技能治理：外部 skill 系统性应用与升级（四态生命周期+三件套+版本标记） | 自研治理机制（承接全部 D066-D082） | references/skill-governance.md / 文档小组 | v1.0 |
| **D084** | 注入防护：工具返回不可信+阻断上报；记忆 canary；skill 供应链门；PIT-* 分类法 | defender/SkillSpector/rebuff/arc_pi（Apache-2.0/CC-BY） | references/prompt-injection-rules.md / 巡检 | v1.0 |
| **D085** | 知识库记忆增强：knowledge/ 三级化（L0/L1/L2）+ 过期三态 + 自包含互链 + 多信号检索 + 异步抽经验 | Mem0/OpenViking/Letta/OpenHuman（仅机制思想） | references/memory-enhancement.md / knowledge/ | v1.0 |
| **D086** | 限流自适应：自动发现 429 + 三档降级（L1 降并发 L2 串行 L3 暂停）+ 错峰标记 + 限流历史自学习 | 实战经验（第三方网关实测） | references/rate-limit-adaptation.md / SKILL §③ | v1.0 |
| **D089** | ⚠继承主张已被 D090 反驳·模型回退链：三级回退「主→备 1→本地兜底」（此部分仍有效） | 实战经验（模型分裂修复） | references/model-fallback.md / settings | v1.0 |
| **D090** | 子代理路由双要件（旧构建历史）：显式 agentOptions（部署方自配 provider/model）+ continuable 必须同时（当时 13 岗）；实测孩子不继承主模型。现行 12 个角色 preset 默认继承父路由 | 实战经验（2026-09-06 实测反驳 D089） | agent.cordis.yml / model-routing.md §五 | v1.0（⚠前提已反转） |
| **D094** | 启动自检与子代理恢复：客户端异常关闭后，主进程每次启动 MUST 查（`list_agents(scope=descendants)`）→ 比（本次会话 spawn 记录找中断席）→ 续（读断点 `send_message` 精确续行）；前置本地 spawn 固定可续行（D088），不落 `agents.yaml` 或每 spawn 登记 | 实战需求（重启致中断） | SKILL §1.1 第 4 条 / references/stages.md §③ / 各岗位 persona「可恢复」说明（外部后端除外） | v1.1 |
| **D095** | ~~定时巡检 + 独立 YAML 状态清单~~（**已废止**，取代者 D131/D132）：记账文件与固定轮次节奏整体移除，巡检改事件驱动、状态以 DSH 官方机制为事实源 | 内部需求 → 用户指令 m27663 | SKILL §1.1 第 5 条 | v1.2 |
| **D096** | 持久 shell 与工具调用超时：`persistent-shell` 隔离域同挂 PTY 服务、后端与持久 `bash`（Windows 为 pwsh），scope 遮蔽全局同名工具（状态持久/5 分钟超时/16k 输出上限）+ 全局超时策略（TOOL_TIMEOUT 由调用方判重试或拆任务）；官方 minimal 同款接法 | DSH 2.0.12 新增能力（dsh-terminal + dsh-tool-bash-persistent + dsh-tool-call-timeout-policy）；只挂工具曾致预挂载失败 | SKILL §4 / agent.cordis.yml | v1.1 |
| **D079** | 文件卫生：防残留/清理自查/终态门闩 | agent-housekeeping（MIT）+ davila7 + SoloDawn RB-37 | references/file-hygiene.md | v1.0 |

## 技能类别图谱（方便按需查找）

### 运行时机制类
- **goal 自动续行 / 自动递送（D066）**：主管无人值守处理排队消息；resume/fork 后重武装
- **checkpoint 断点续行（D067）**：中断后从最近断点续行，不整轮重来
- **worktree 生命周期（D073）**：创建登记→回收→prune→分支审计

### 提示词/上下文类
- **上下文纪律（D074）**：证据只回引用、摘要预算、主会话防腐、32KiB 预算
- **消息层纪律（D075）**：首行=结论、首末行双读、编号≤5、禁寒暄
- **token 经济学（D076）**：禁缩写/箭头、保护清单、Auto-Clarity 豁免、持久化产物完整行文

### 流程/质量类
- 门禁双侧 guardrail（D068）、schema 强约束（D069）、委托契约（D071）、硬信号评分（D070）
- 总库语义（D072）、文件归宿纪律（R13/R14）、结算通知辨识（R12）

### 输出风格参考（不设决策号，供撰写参考）
- **ADHD 友好输出**（D075 源）：action-first、状态回放、可见进展
- **caveman 极简**（D076 源）：压缩风格不压缩语言、净负即关、诚实数字
- **Anthropic 上下文工程**（D074 源）：context rot、compaction 先保召回、工具结果修剪

## 溯源档案（benchmarks/）

> **覆盖边界（2026-10-05 实测；篇数已按目录实况校正并加守护）**：下表为**已建档**的调研简报（**19 篇 = `benchmarks/` 目录内全部 `.md`**，文件均存在；篇数与目录的一致性由 `plans/preset-audit.sh` 组 B 的 B16 判据机械守护——表须列全、计数须相符）。另有若干来源仅出现在机制溯源列而未单独建档——如 LangGraph / crewAI / ADK / CAMEL / ChatDev （`grep -ril` 于 `benchmarks/` 内 0 命中）；引用它们时按「机制层引用」对待，不得声称已有调研档案。

| 简报 | 内容 |
|---|---|
| `benchmarks/agent-skills-open-source-benchmark.md` | agent-skills 生态：agentskills 规范 / superpowers / VoltAgent 质量门 |
| `benchmarks/prompt-context-compression.md` | 提示词压缩/上下文优化（14 个一手来源） |
| `benchmarks/adhd-workflow-analysis.md` | ayghri/i-have-adhd 输出纪律分析 |
| `benchmarks/loop-failure-diagnosis.md` | 长任务循环故障诊断（loop-failure-diagnosis）（F290 补登；原清单漏此篇） |
| `benchmarks/caveman-analysis.md` | juliusbrussee/caveman 极简分析 |
| `benchmarks/deepseek-harness-study.md` | DeepSeek Harness 官方机制调研（**原 §0.0** 对齐表来源；该节现名 §0，见 `harness-alignment.md`） |
| `benchmarks/anti-hallucination.md` | 防幻觉技术调研（D077 来源） |
| `benchmarks/dsh-deepseek-analysis.md` | dsh-llm-deepseek 适配器分析（模型路由/成本/thinking 规划输入） |
| `benchmarks/ponytail-analysis.md` | YAGNI 产出纪律分析（D081 来源） |
| `benchmarks/diagram-design-analysis.md` | 文档配图技能分析（D082 来源） |
| `benchmarks/prompt-injection-guardrails.md` | 注入防护调研（D084 来源） |
| `benchmarks/file-hygiene-skill.md` | 文件卫生技能调研（D079 来源） |
| `benchmarks/preset-tool-fixes.md` | 预设工具缺陷记录（F-001~F-004，D090 双要件实证来源，非决策号调研） |
| `benchmarks/agent-memory-management.md` | agent 记忆管理调研（D085 来源） |
| `benchmarks/agent-prompt-practice.md` | Agent 系统提示词精简工程实践（D074 延伸调研） |
| `benchmarks/prompt-compression-academic.md` | 提示词压缩学术方法与工具（D074 延伸调研） |
| `benchmarks/loop-incident-inventory.md` | 本 run 的 61 条自纠记录归类出的 10 条循环模式（R16 阈值的实测依据） |
| `benchmarks/dsh-latest-features.md` | DSH 版本快照与预设作者配置面调研（2.0.17 时点快照，当前基线见该篇文首；hooks 写盘护栏、cordis inspect、CLI 组合门；D095 来源） |
| `benchmarks/anti-loop-research.md` | 反思考循环机制调研（22 机制 / 36 一手来源；R16 思考循环熔断阈值的依据） |

## 应用原则（铁律）
1. **机制借鉴不抄码**：只借鉴思想/规则，不复制实现；MIT 来源保留 attribution。
2. **承重留正文、示例进 references**：SKILL.md ≤32 KiB（写完请以 `wc -c skills/dsh-codepunk-workflow/SKILL.md` 实测为准，勿在文档里写死体积），新内容优先进按需文件。
3. **净负即关**：技巧若在某场景净增负担则退回（借鉴 caveman 诚实数字立场）。
4. **豁免先于精简**：安全/不可逆/持久化产物场景完整行文优先（Auto-Clarity）。

## 已精简档案（2026-09-13）

删除 3 份零主动引用的研究档案（39,964B）；结论落位如下，溯源仍可追：
- dsh-deepseek-realrun-projection → D078 细则 model-routing.md（错峰/429/1M/cache）
- prompt-compression-methods-v2 → D074 细则 output-discipline.md §表达技巧 17 条
- multi-agent-open-source-benchmark → SKILL §7 + standard.md D067-D070 行
- prompt-compression-methods → D074 细则 output-discipline.md §六（有损精简负清单，含「子代理不加载 references」约束）
