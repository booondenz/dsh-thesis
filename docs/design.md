# 设计文档

> 这是 dsh-thesis 的设计与决策记录（ADR）。**怎么用**看 [usage.md](./usage.md)，
> **字段怎么填**看 [config.md](./config.md)，**工具叫什么**看 [tools.md](./tools.md)。

**一句话**：让一个对流程不了解的本科生，把「学校模板 + 论文要求 + 实验数据 + 代码 + 参考文献」这堆材料，
在 AI 的带教下变成**一篇真实系统与真实数据背书、符合学校规范、经得起查重与答辩的论文**，
外加**一个能在答辩席上讲清自己系统的作者**。

---

## 1. 设计目标（五条可验收标准）

不是功能数量，而是五件能被检查的事：

1. **零假文献**：每条参考文献都来自真实学术检索，工具层强制（`thesis_lit_save` 只接受检索缓存 id）。
2. **零假成果**：每个实验数据、截图都来自真实运行；原创性自查明文禁止为降重改动数据与结论。
3. **人是作者**：关键决策有用户书面拍板（G1-G4 闸门 + 决定日志），答辩能讲清「为什么」。
4. **规范驱动**：格式/引用/字数/模板以学校真实文件为准；缺失时显式标注「通用过渡模板」。
5. **真的能跑**：所有工具可执行、可失败、有测试；文档描述与实现一一对应。

**唯一的领域模型**：材料 → 要求 → 九阶段 → 论文与答辩。对外工具只有两个命名空间，
`thesis_*`（操作论文工作区）与 `fact_*`（跨会话仍成立的事实），答辩层的代码演练是 `defense_code_*`。

**最重要的一条设计取舍**：**先追问、后动手**。写错方向的代价是整章重写，而问清楚只要十分钟。
`thesis_intake` 把模糊口述收敛成《意图规格》（`00-管理/意图规格.md`），
后续写作、检查、原创性自查、幻灯、答辩**只依据这份文件**。

---

## 2. 总体架构

```
┌──────────────────────────────────────────────────────────────────────┐
│ DSH（Web / CLI）：自然语言；插件自己问一道选择题、自己续跑             │
├──────────────────────────────────────────────────────────────────────┤
│ 单一插件 dsh-thesis（Cordis 插件，纯 TypeScript，一行 cordis.patch.yml）│
│                                                                       │
│  入口层    ingest/（材料摄取）      intake/（逐题追问 → 意图规格）      │
│  流水线    paper/（台账/关卡/文献/评审/检查/docx/答辩素材）             │
│  合规层    dedup/（本地相似度 + 改写处方 + 复测）                       │
│  答辩层    ppt/（Marp Markdown + 外部转换器）  codewalk/（代码演练）    │
│  横切层    memory/（跨会话事实 + 相关时自动回灌）                       │
│  闸门层    gates/（写作意图闸门 + 不可逆操作闸门）  intake/gate（规格闸门）│
│  共享层    shared/（工具定义器、文本与文件系统错误工具、子进程助手）      │
├──────────────────────────────────────────────────────────────────────┤
│ 技能包 skills/**（11 个方法论技能，`thesis_init` 复制到论文仓库         │
│ .dsh/skills/，项目级 rank 100 最高优先级，随论文 git 版本化）           │
├──────────────────────────────────────────────────────────────────────┤
│ 论文工作区（git 仓库，唯一数据真相）：00-管理 … 08-合规 + 意图规格       │
└──────────────────────────────────────────────────────────────────────┘
```

### 2.1 目录与模块职责

| 路径 | 职责 | 对外表面 |
|---|---|---|
| `src/index.ts` | 唯一装配层：`apply()` 调各模块 register，最后装闸门 | `name` / `inject` / `Config` / `apply` |
| `src/config.ts` | 统一配置 schema + 默认值单一来源 + `resolveConfig` | `Config` / `PAPER_DEFAULTS` |
| `src/autopilot/**` | 自动驾驶：启动选择题 + 建目标自动续轮 + 关卡拍板（不注册任何命令） | `installAutopilot` |
| `src/shared/**` | 工具胶水、`definePaperTool`、文本与 fs 错误工具、`spawnCommand` | `definePaperTool` 等 |
| `src/gates/**` | 写作意图闸门（`agent/pre-step`）+ 不可逆操作闸门（`tools/pre-execute`） | `installWritingGate` / `installDangerousGate` |
| `src/ingest/**` | ZIP/OOXML/PDF 解析 → 文本；源码目录 → **代码结构摘要**（不贴正文） | `registerIngest` |
| `src/intake/**` | 问题库 + 状态机 + 意图规格渲染 + 规格闸门 | `registerIntake` |
| `src/paper/**` | 论文流水线（纯逻辑 + 工具 + 子命令词） | `registerPaper` |
| `src/dedup/**` | 归一化 + 相似度 + 改写处方 + 报告 | `registerDedup` |
| `src/figure/**` | 插图：规格校验 + 版面 + mxfile 渲染 + draw.io 导出 + 图表体检 | `registerFigure` |
| `src/ppt/**` | 幻灯计划 + Marp 渲染 + 转换器探测 | `registerPpt` |
| `src/codewalk/**` | 代码演练：阶段状态机 + 验证门 + 可评分追问 | `registerCodewalk` |
| `src/memory/**` | SQLite 跨会话事实 + 相关时回灌 | `registerFacts` / `installFactRecall` |

### 2.2 分层规则（全仓库唯一的硬性架构约束）

> **纯逻辑不依赖宿主，宿主胶水不含业务判断。**

每个模块都拆成「零宿主依赖的纯函数层」（可 `node --test` 直跑）+「很薄的 register 层」。
收益是可测性与可替换性：记忆的 SQL 语义、原创性度量的相似度、幻灯渲染、追问排序、
代码演练的状态机，全都能在没有 DSH 运行时的环境里被完整验证。

第二条规则：**面向学生的概念不来自模块名**。模块可以叫 `memory/`，
但学生看到的说法是「跨会话记住学校规范」，而不是某个以「记忆」命名、需要学生自己调用的工具
（对外工具是 `fact_*`：`fact_search` / `fact_remember` / `fact_context`）。

---

## 3. 对外表面契约

### 3.1 工具（24 个，三个命名空间）

`thesis_*` / `defense_code_*` / `fact_*` 三组，名字即契约（改名就是破坏性变更）。
**逐个工具的用途、参数与边界见 [tools.md](./tools.md)**，这里只保留设计约束：

- 工具名与命名空间不允许游离：`npm run audit` 断言注册数恰好 22、且全落在三个前缀内；
- 每个工具都必须有 `output.schema` 与 `output.render`，返回值是**有界字符串**（不返回对象、不做流式）；
- 工具只操作论文工作区里的东西，跨会话的东西一律走 `fact_*`，两者不混用。
### 3.2 命令面：**一条斜杠命令都没有**

`ctx.commands` 一次都不注册。人不再操作命令行，入口换成两条宿主事件：

| 事件 | 插件做什么 | 人看到什么 |
|---|---|---|
| `agent/pre-step` | 认出「论文工作区 + 主 agent + 还没定过意图」→ 问**一道**选择题（`ctx.userQuestions.ask`）→ 答案写进决定日志 → `ctx.goals.create` 建目标（宿主 `goal-round-driver` 此后自动续轮）→ 注入 operating contract | 会话刚开始时的一个选项框 |
| `tools/pre-execute` | 模型要过 G1-G4 时把决策改成 `ask` | 审批界面的允许 / 拒绝 |

两条铁律：**只对主 agent 生效**（`delegationDepthOf` 同款规则：头里的委派深度 > 0 一律跳过，
否则子 agent 会再问一遍）、**只对论文工作区生效**（`findThesisRoot` 找不到台账就完全不介入，
别的项目里装了也不受打扰）。取舍与代价见 ADR-15；`npm run audit` 把「命令注册数必须是 0」变成断言。

---

## 4. 配置契约

所有字段都有出厂默认值，`PAPER_DEFAULTS` 是 schema `.default()` 与代码侧回退的**单一来源**
（绝不让「缺配置」退化成「静默关闸门」）。配置面只用论文领域词汇，不引入别的概念体系。

**字段清单、默认值、取值范围与 YAML 示例见 [config.md](./config.md)。**

两条设计约束（写在这里是因为它们属于架构决定，不属于字段说明）：

1. 新增字段必须同时进 `Config`（schemastery schema）、`PAPER_DEFAULTS`、`resolveConfig` 三处，
   缺一处就会被 `npm run test:sandbox` 的「默认值来源一致」用例抓住；
2. 开关的默认值必须是**开**：缺配置绝不能等于关闸门（`writingGate` / `destructiveGate` /
   `autopilot.gateApproval` 都遵守这条）。
## 5. 领域闭环：要求与被约束的产出物必须可达

追问问题声明它影响哪些产出物：`affects: IntakeAffect[]`。这不是描述性文字，
而是一条**可达性契约**（`AFFECT_TOOLS` 映射）：

```ts
export type IntakeAffect =
  | '格式检查'    // → thesis_check
  | '引用规范'    // → thesis_lit_* · thesis_check
  | '字数分配'    // → thesis_review · thesis_check
  | '写作规范'    // → thesis_stylecheck
  | '原创性'      // → thesis_originality
  | '答案PPT'     // → thesis_slides
  | '答辩问答'    // → thesis_defense · defense_code_*
  | '文献检索'    // → thesis_lit_search
```

约束：**每个 `IntakeAffect` 必须至少被一个真实工具兑现**。
新增问题若声明了一个没有工具兑现的产出物，测试立刻变红——
这消灭了「问了一堆用不上的要求」这类退化。

---

## 6. 关键设计决策（ADR）

### ADR-1 单一包、单一插件行

`dsh plugin add` 一次装完，一个 `Config`，一套技能，模块间共享上下文（intake 写规格、写作读规格、
原创性自查读章节、幻灯读答辩素材）。代价是包变大；用「目录即模块 + 无跨模块反向依赖」控制耦合。
答辩能力横跨幻灯与代码演练，因此两者的装配都在装配层（`src/index.ts`）完成，
而不是让 `ppt/` 与 `codewalk/` 互相依赖。

### ADR-2 材料先追问、后动手

`thesis_intake` 的硬约束：**一次只返回一个问题**、每问必带「为什么问 / 影响哪个产出 / 合格答案形态」、
材料里能读出来的不重复问、`required` 齐了才允许 `done`。

### ADR-3 零第三方运行时依赖（含 Office 解析）

- ZIP 读取器自实现（EOCD + 中央目录 + STORE/DEFLATE，DEFLATE 用内置 `node:zlib`）；
- docx/xlsx/pptx 走 OOXML 文本抽取，不引入 mammoth/xlsx/jszip；
- PDF 用内置能力**尽力而为**，抽不出来就诚实报错；
- 记忆用内置 `node:sqlite`；
- 唯一非内置依赖是 `@deepseek-ai/schemastery`（Config schema 的 `z<Config>` 双重语义无法伪造）。

收益：离线可构建、可评审、供应链风险为零、插件体积小。

### ADR-4 代码走「结构摘要」而不是「正文倒出」

用户材料里的代码若按文本摄取，一个上万行的仓库会挤爆上下文且对写作无益。
`src/ingest/code.ts` 只提取**结构信号**：语言、文件/行数/代码行/注释行、顶层声明与行号、
依赖清单推断的技术栈指纹、以及被跳过的大文件清单。产物是 `00-管理/材料/<目录>-代码结构.md`，
直接服务「系统实现」章的骨架、工作量证据与答辩索引。

### ADR-5 只在运行时依赖宿主的两处能力

运行期 import 宿主包只有两处：`schemastery`（schema）与 `dsh-tools` 的 `defineTool`
（离线退回 `src/shared/define-tool.ts` 的等价实现）。其余宿主能力（`ctx.fs`/`ctx.tools`/
`ctx.commands`/`ctx.on`/`ctx.provide`/`ctx.effect`）都经 `ctx` 注入。
**理由**：把编译期的类型耦合压到最小，让仓库在只有 `typescript` 的环境里 `tsc` 全绿、`node --test` 全绿。

### ADR-6 原创性自查只做「诚实度量 + 改写处方」

本地、确定性、可复现（shingle 指纹 + 倒排剪枝 + 最长公共片段定位），报告写明估算口径；
**不接入**知网/维普等收费系统；处方明确「必须保留」：数字、单位、术语、公式、引用标记、代码标识符——
为降重改数据是学术不端。与 `thesis_stylecheck` 同源：两者同时命中的段落优先**整段重写**。

### ADR-7 答辩幻灯以 Markdown 为唯一真相

`07-答辩/PPT.md`（Marp 兼容）可 git diff、可复用、不依赖 Office；`.pptx` 是派生产物。
转换链路探测外部引擎（marp → npx marp-cli → pandoc）→ 成功则产出 →
失败/缺失则写「转换说明」给出可复制命令与兜底路径，**绝不假装成功**
（退出码 0 但产物 0 字节也判失败）。

### ADR-8 跨会话事实用全局库 + key 命名空间

装配发生在进程启动、拿不到会话 cwd；而事实里跨课题复用的内容（写作风格偏好、导师沟通习惯、
学校通用规范）本就该跨项目活着。约定 `user.*` / `school.*` / `thesis.<slug>.*`，
技能明文规定「不要把进度与一次性实验数字写进事实」。

### ADR-9 技能随插件发布并复制进论文仓库

项目级技能目录 `<论文仓库>/.dsh/skills`（rank 100）优先级高于用户级（400）；
`thesis_init` 把 `skills/**` 复制过去，使方法论与论文同版本、同 git 历史、可离线迁移。
技能名必须等于目录名、frontmatter 不得带 BOM（带 BOM 时 DSH 的解析返回 undefined，技能被静默忽略）。

### ADR-10 目录结构只在 paper 模块内成形

论文工作区的九阶段目录（`00-管理` … `08-合规`）由 `paper/lib/layout.ts` 唯一产生；
其它模块只往既有目录写产物（`00-管理/材料清单.md`、`08-合规/降重报告.md`、`07-答辩/PPT.md`），
**不新增顶层阶段目录**。

### ADR-11 读不出来 ≠ 不存在

工作区里的追问答案、进度台账、文献库、检索记录、决定日志都是学生的资产，且不可再生。
所有读路径必须区分「确认不存在（ENOENT / FS_NOT_FOUND）」与「读失败」：
前者可回退到默认值，后者**必须抛错并保持原文件不动**。
把读失败当成「还没建过」然后用默认值覆盖，是本插件最严重的一类缺陷——
用户连「发生了什么」都不会知道。相关工具集中在 `src/shared/fs-errors.ts`。

### ADR-12 子进程的成功判据是「真的成功了」

`spawnSync` 在子进程从未启动（如受限环境 `EPERM`）、被信号杀死或被 timeout 掐断时
返回 `status: null`。因此成功判据只能是 `status === 0`；并且默认用 `stdio: 'ignore'`
（某些受限环境里管道 stdio 直接被拒），需要输出时才 `capture`。
统一实现在 `src/shared/spawn.ts`，并给 pandoc 之类的调用配了超时。

### ADR-13 宿主兼容声明必须与实测运行期一致（0.4 起由 `engines.dsh` 决定）

DSH 0.4 的 profile 预检（`dsh-app-boot` 的 `evaluatePluginCompatibility`，在
`prepareProfileEntries` 里逐行执行）先看 `engines.dsh`：有它时**只**按它的 range
判断当前运行期版本（SemVer，`includePrerelease: true`），`peerDependencies` 完全不参与；
没有它时才逐个检查 `@deepseek-ai/dsh` / `@deepseek-ai/dsh-*` 的 `peerDependencies`。
不满足 → 该行 `disabled` + stderr 警告，**表现是「装了但没反应」**，而不是任何一条
插件自己的报错。`peerDependenciesMeta.optional` 不豁免这条规则。

本仓库实际踩过：声明 `@deepseek-ai/dsh-tools: ^0.1.0`（对着 0.1.5-rc.1 写的），
在 dsh 0.2.0-rc.2 上整个插件被静默停用。当时运行期 import 只有
`@deepseek-ai/dsh-tools` 的 `defineTool` 与 `schemastery`（ADR-5），
两者的契约在 0.2.0-rc.2 上逐字未变——**唯一的问题就是这行声明**。

处理方式（避免下次再靠人肉记）：

1. 用 `engines.dsh` 声明**有下界的 range**，下界复制实测运行期版本并保留预发布后缀：
   当前是 `^0.4.0-rc.2`（覆盖 0.4.x，不跨 0.5.0）。`@deepseek-ai/dsh-tools` 的 peer 也同步
   写成 `^0.4.0-rc.2`，但只作声明——有 `engines.dsh` 时它不参与判定。
2. 判据不自己实现：`scripts/lib/host-compat.ts` 直接 import 已安装的
   `dsh-app-boot`，用宿主自己的函数判断宿主自己的规则（同源，不会漂移）。
3. 两处强制执行：`npm run test:host-load`（本仓库 manifest **与已安装副本**两份都查，
   因为 preflight 读的是后者）与 `prepublishOnly` 的 `scripts/prepublish-guard.ts`
   （跨小版本后忘了改声明就发不出去）。
4. 跨 DSH 小版本时先跑 `npm run test:host` + `npm run test:host-load`，再改 `engines.dsh`
   的下界，并把实际用到的宿主接口变化一并迁完（0.4 涉及 `ctx.tools` 根注册表/批次执行、
   `ctx.fs` 的 `type` 与写入意图 `kind`、`ctx.shell` 的 `resolve`/`execute`/`result`）。

### ADR-15 不提供斜杠命令，插件在后台把流程推起来

命令是给人操作 CLI 的入口。这套流程真正的主角是模型与流水线，人只需要在两处出现：
**开头选一次意图**、**过关卡时拍一次板**。给他们九条命令（后来收敛成一条 + 九个动词）
是把「操作界面」当成了产品，而用户要的是「我说一句、它自己跑」。

于是命令面整体删除（ctx.commands 一次都不注册），换成两条宿主事件：

1. gent/pre-step：论文工作区 + 主 agent + 还没有意图规格时，用 ctx.userQuestions.ask
   问**一道**选择题（四档：从零走到答辩 / 只补合规与答辩 / 只做答辩准备 / 先别自动跑）。
   选定后把意图写进决定日志、ctx.goals.create 建目标（宿主的 goal-round-driver 按它自动续轮），
   再注入一条 operating contract（怎么推进、怎么并行、哪里必须停）。
2. 	ools/pre-execute：模型要过 G1-G4 时把决策改成 sk，由人在审批界面拍一次板。
   这是「人是作者」这条红线在自动驾驶下的落点：可以自动化流程，不能自动化拍板。

边界（都写成了断言，不靠自觉）：

- **只对主 agent**：委派深度 > 0 一律跳过，否则子 agent 会各自再问一遍（delegationDepthOf 同款规则）。
- **只对论文工作区**：indThesisRoot 找不到台账就完全不介入，别的项目里装了也不受打扰。
- **只问一次**：同一个 agent 只问一次；已有 意图规格.md 的会话只记一条日志、不重复打扰。
- **宿主缺服务就静默退化**：没有 userQuestions / goals 的组合同样能跑，只是退回单轮。
- **可关**：utopilot: { enabled: false } 退回「纯工具 + 技能」模式。

代价：这是一次**给人的表面的破坏性变更**（命令全没了）。21 个工具名一字未动，
所以模型侧与自动化不受影响；版本如实走 2.0.0。

之前的中间形态（一条 /thesis + 九个动词）在这个版本里被整体替换：它解决了「列表太吵」，
但没解决「人不该操作命令行」。留在这里作为教训：**先问清人要的是入口还是自动化**。

### ADR-16 论文插图用 draw.io 的源文件，而不是 Mermaid 文本

原先的设计是「流程图用 Mermaid（源文件留在仓库）」。真实使用暴露了三个问题：

1. **排版不可控**：Mermaid 的自动布局在 5 个以上节点时会把图排成一团，论文插图最忌讳这个；
   字号、线型、配色也由渲染器决定，和正文风格对不上。
2. **进不了 docx**：pandoc 不认 Mermaid 代码块，内置引擎原来也不处理图片，学生最后拿到的是
   一段代码块而不是图。
3. **改不动**：Mermaid 改一个模块可能整图重排；答辩前导师说「把这块挪到下面」，学生只能重画。

于是改成 **draw.io 源文件 + 高分辨率 PNG**：

- `thesis_figure create` 只接收**结构化规格**（层与模块 / 节点与边 / 实体与字段 / 参与者与消息），
  坐标由 `figure/lib/layout.ts` 的确定性版面算法生成——同样输入永远同一张图，可测试、可 diff；
- 落盘两类文件：`.drawio`（唯一真源，可继续在 draw.io 里改）与 `.png`（3× 导出，约 370dpi）；
- 导出走 draw.io 桌面版的 CLI，**探测不启动 GUI**（`drawio --version` 会拉起窗口）；
  没有桌面版时给三条替代路径（在线版 / VS Code 扩展 / winget 安装），绝不假装导出成功；
- `thesis_build` 同时补上内置引擎的嵌图能力：`![](路径)` 会变成「居中的图 + 图下方的图题」，
  路径解析失败时在 docx 里留一行可读占位，并把问题写进构建说明——缺图必须一眼看见。

取舍：多了一个外部依赖（draw.io 桌面版）才能自动导出。这个依赖是**可选**的：
没有它时源文件照样生成，学生按指引手工导出一次即可，不阻塞写作与构建。

---

### ADR-17 幻灯的"丑"当作可检查的版面问题，而不是审美问题
**背景**：答辩幻灯最常见的失败形态是「标题 + ▪ 列表」贯穿全篇——11 页里 9 页同一种版式，
没有图、没有数据、没有层级。学生不是不想做好看，是不知道"好"长什么样，也不知道哪里不对。

**决定**：
1. 定义 10 种版面（`src/ppt/design.ts` 的 `DECK_LAYOUTS`：cover / agenda / compare / rows /
   steps / cards / figure / columns / stats / closing），每页在 Markdown 里用
   `<!-- _class: xxx -->` 标注；配套四条硬规则（每页 ≤4 条要点、不许连续 4 页纯文字、
   全文 ≥2 页视觉锚点、标题 ≤20 字）。
2. 把规则做成 `thesis_slides check` 里可判定的告警（`design-bullet-wall`、`design-no-visual`、
   `design-no-visual-run`、`design-too-many-bullets` 等），不再靠"记得叮嘱"。
3. 版心、四档字号、纸色/墨色/单一强调色写成 `DESIGN` 常量；生成器与检查器共用同一套口径。

**借鉴与边界**：版面语言（瑞士风：一个强调色、大号序号、色块分区不画边框、留白呼吸）
借鉴 [歸藏设计 dsh-guizang-design](https://github.com/op7418/dsh-guizang-design)（AGPL-3.0）的
设计规则**思路**；实现是本仓库自己的 TypeScript 与 pptx 几何，不复制其代码与样式表。

**取舍**：插件本身不做 pptx 渲染（仍依赖 marp/pandoc），所以版面规则对 Markdown 生效；
真正的 pptx 由工作区脚本（如 `07-答辩/build_pptx.py`）按同一套 `DESIGN` 常量绘制。

---

### ADR-18 排版细节按「可验证的规范条目」逐条落实

**背景**：论文正文"看起来不对"往往不是文笔问题，而是几条硬规范没落实：封面带页码、目录把自己列进去、
参考文献没有悬挂缩进、表是全框线网格。这些都能被确定性检查出来。

**决定**：
1. **分节**：封面（无页眉页脚）/ 前置（罗马数字页码）/ 正文+参考文献（题目页眉 + 阿拉伯数字从 1）。
   每节独立 `pgNumType` 与 header/footer 部件；分节后首段抑制 `pageBreakBefore`，避免多出空白页。
2. **目录**：`TOC \o "1-3" \h \z \u` 域 + `w:dirty`（Word 打开即更新页码）；
   「目  录」标题不写 `outlineLvl`，否则目录会把自己列进去；TOC 1–3 样式预置五号宋体、1.5 倍行距、
   点线引导到 15.5 cm；Hyperlink 字符样式改黑色无下划线（否则目录条目是蓝色链接）。
3. **表格**：三线表（见 ADR-16 旁的表格口径）；表题在表上方、五号居中。
4. **参考文献**：五号、1.5 倍行距、悬挂缩进 0.95 cm。
5. **元素顺序**：`tblPr` / `pPr` 的子元素一律按 OOXML 架构顺序插入——顺序错了 Word 会报"内容有问题"。

**验证**：没有 Word/LibreOffice 时，用 `python-docx` 回读 + XML 顺序校验做断言（分节数、页码格式、
页眉域、目录 dirty、缩进值、pPr 顺序），而不是"看起来应该没问题"。

**取舍**：内置过渡引擎只落实表格与页边距（A4、上 2.5/下 2.5/左 3.0/右 2.5 cm）；
分节页码、目录域、页眉依赖模板级排版，交给 `build_docx.py` 或 pandoc + 学校模板。

### ADR-19 发布由「版本号」驱动，tag 是产物而不是开关

**背景**：原来发版要先打 tag 再推，tag 名还必须与 `package.json` 逐字一致——漏一步就是一次红 run，
而 tag 本身没有携带任何信息，只是"我现在要发版了"的暗号。

**决定**：
1. 触发条件改为 `push: branches: [main]`，同时保留 `tags: ['v*']` 兼容手动打 tag；
2. 是否发布由「`package.json` 的版本在 npm 上是否已存在」决定——**版本号没变就不发**；
3. 发布成功后由 workflow 自己 `git tag v<version>` 并推上去，再建 Release；
4. 版本号只有一个来源：`package.json`。`npm run release:minor` 同时改
   `package.json` 与 `package-lock.json`（顶层 + `packages[""]`）并提交，提交信息从版本号派生。

**为什么不从 commit message 解析版本**：发布包里写的是 `package.json` 的 version。
让提交信息决定发什么版本，要么包与 tag 不一致，要么 CI 临时改包导致仓库与 npm 永久错位，
要么机器人提交回 main 撞保护分支。三者都比"多跑一条 `npm run release:*`"更贵。

**取舍**：每次推 main 都会多跑一个 `npm ci` + `npm view`（约 40 秒）才判定跳过；
换来的是"日常提交随便推、发版只需升版本号"。

**验证**：`npm run release:minor -- --dry-run` 只打印不落盘；`publish.yml` 用 PyYAML 解析校验结构与条件；
真正的判定（已发布则跳过）由 npm 侧 `npm view` 保证，重复触发不会覆盖已发布版本。

### ADR-20 写调用必须带上「本次会话」的沙箱策略

**背景**：`workspace-write` 模式下所有写工具都被拒（`FS_SANDBOX_DENIED`），同一台机器写临时目录却成功。
原因是宿主的写签名 `writeText(target, content, expected?, signal?, sandboxPolicy?)` 第 5 参被省略时，
宿主退回**部署默认**策略，其 `workspaceRoot` 是 `process.cwd()` 而不是会话工作区——于是「写自己的工作区」被判成越界。

**决定**：所有工具执行体改用 `sandboxedFs(ctx, exec.agent?.session)` 取代裸 `ctx.fs`。
它是个 Proxy，只拦 `writeText`/`editText`，把 `ctx.sandboxPolicy.resolve({ session })` 的结果补成第 5 参；
读操作与其余方法原样透传，lib 层一行不改。

**为什么不在 22 个调用点逐个补参数**：分布在 16 个文件里，逐个补既容易漏，也会让"以后新增一处写"再踩一次坑。
在入口包一层，lib 里所有 `fs.writeText(...)` 自动带上策略，判据统一在 `shared/sandbox.ts` 一处。

**取舍**：`writeBinary`（docx/pptx）仍走 `node:fs` 直写——`ctx.fs` 没有二进制写能力，这是文档化的例外，
也意味着二进制产出不受沙箱围栏约束；要收紧得宿主先提供二进制写原语。

**验证**：`tests/shared-sandbox.test.ts` 直接对着宿主签名断言：第 5 参一定在、策略来自本次会话、
没有沙箱服务时原样返回、读调用不多传参数。

### ADR-21 Word 排版优先用 DSH 自带的 python-docx，内置引擎只做兜底

**背景**：内置引擎（`lib/docx.ts` + `lib/zip.ts`）是零依赖手写 OOXML，覆盖基础排版没问题，
但封面、目录域、分节页码（罗马→阿拉伯）、页眉横线这些"纸面规矩"写起来又长又脆；
而 DSH 自带的运行时里就有 python-docx，`office-docx` 技能本来就是这么用的。

**决定**：`thesis_build` 三档引擎，顺序由 {@link chooseEngine} 决定：

| 条件 | 引擎 |
|---|---|
| 有学校模板 + pandoc | pandoc（学校样式最准）|
| 有装了 python-docx 的解释器 | **py**：跑随包的 `assets/build_docx.py` |
| 只有 pandoc | pandoc（基础样式）|
| 都没有 | 内置引擎（并显式标注"仅基础排版"）|

`assets/build_docx.py` 只吃一个 JSON 配置（root/out/title/封面信息），
读取约定与论文工作区一致（`06-论文/摘要.md`、`章节/*.md`、`参考文献.md`，缺哪个跳过哪个）；
封面信息可选地来自 `06-论文/封面信息.json`，没有就留占位符。

**探测**：配置 `DSH_THESIS_PYTHON` → `$DSH_HOME/dsh-runtimes/*/dependencies/python/python.exe` → PATH；
判据是**真的 import 一次 docx**，只看"命令存在"会把没装的系统 Python 当成可用。
退出码 0 但产物不存在/0 字节同样算失败。

**取舍**：多了 674 行随包的 Python（走 `files: assets`）；PDF 仍只能 pandoc；
不装 python-docx 的机器退回内置引擎，排版会退化但不会失败。
这条路的产出**确定性**略低于内置引擎（依赖 python-docx 版本），换来的是排版能力。

**验证**：`tests/build-engine.test.ts` 钉死引擎优先级与降级、探测跳过 import 失败的候选、
`assets/build_docx.py` 必须随包存在；另有一次真机端到端：用检测到的自带运行时把
`E:\code\thesis` 排成 3 节 / 7 表 / 5 图 / 852KB 的 docx，与本仓库里手工脚本的产物一致。

---

## 7. 数据与产物

| 产物 | 位置 | 产生者 |
|---|---|---|
| 意图规格（唯一真相） | `00-管理/意图规格.md` | `thesis_intake` |
| 材料清单 + 逐文件摘要 | `00-管理/材料清单.md`、`00-管理/材料/*.md` | `thesis_ingest` |
| 进度台账 / 决定日志 / 时间线 | `00-管理/` | `thesis_init` / `thesis_progress` / `thesis_decide` |
| 文献库与检索审计 | `02-文献/refs.bib`、`检索记录.md`、`笔记/` | `thesis_lit_*` |
| 章节与产出 | `06-论文/章节/*.md`、`产出/论文.docx` | 写作 + `thesis_build` |
| 插图 | `06-论文/assets/图/*.drawio`（源）、`*.png/.svg`（导出件）、`图表清单.md`、`导出说明.md` | `thesis_figure` |
| 合规报告 | `08-合规/`（引用/格式/AI 味/降重/复测） | `thesis_check` / `thesis_stylecheck` / `thesis_originality` |
| 答辩材料 | `07-答辩/答辩素材.md`、`预答辩问题库.md`、`PPT.md` | `thesis_defense` / `thesis_slides` |
| 插件状态 | `<cwd>/.paper/`（追问状态、代码演练状态） | `intake/` / `codewalk/` |
| 跨会话事实 | `$DSH_HOME/paper-memory.db` | `fact_*` |

---

## 8. 九阶段流水线与人工关卡

| 阶段 | 产出物 | 验收标准 | 人工关卡 |
|---|---|---|---|
| 1 选题 | 选题确认书 | 课题明确、工作量合理、答辩友好 | **G1** |
| 2 开题 | 开题报告 + 任务书 | 导师认可；结构与规范达标 | **G3** |
| 3 文献调研 | 文献库 + 笔记 + 综述素材 | 15-30 篇真实文献；每篇有笔记 | — |
| 4 系统设计 | 需求/设计/选型文档 | 方案可落地；选型有论证 | — |
| 5 系统实现 | 可运行系统 + git 提交 | 功能真实可跑 | — |
| 6 系统测试 | 测试报告 + 真实结果 | 结果可复现；零伪造 | — |
| 7 论文撰写 | 七章正文 | 逐章人工验收 | **G2**（×7 章） |
| 8 定稿与合规 | 论文.docx + 检查报告 | 格式/引用/自查全部通过 | **G4** |
| 9 答辩 | 幻灯 + 演练记录 | 能讲清设计与实现 | — |

关卡由 `thesis_progress` 在工具层强制：阶段入口关卡未通过时该阶段任务拒绝推进；
通过关卡前其关联任务必须先完成。**闸门不是提示语，是拒绝。**

另有两道横切闸门：写作意图闸门（`agent/pre-step`，用户要开写但要求没谈清时注入追问指令，
用户说「直接写」即放行）与不可逆操作闸门（`tools/pre-execute`，破坏性命令以 ask 决策提请拍板，
是唯一不可被提示词绕过的一道）。

---

## 9. 质量与测试策略（证据分层）

| 层 | 命令 | 内容 |
|---|---|---|
| 纯逻辑与契约 | `npm run test:sandbox` | 422 条：相似度、归一化、处方、问题排序、状态机、幻灯渲染、OOXML/PDF 解析、记忆 SQL、代码结构摘要；装配契约（21 工具 / **0 条命令** / 2 服务 / 5 类监听）；自动驾驶的四种「不该介入」与关卡拍板；`definePaperTool` 的 DSL→JSON Schema 编译 |
| **真实场景端到端** | `npm run test:e2e` | 65 条断言，见 §9.1 |
| **真实宿主** | `npm run test:host` | 23 项：真实 cordis + dsh-tools 装配、工具 schema 被真实注册表接受、真实执行工具、宿主拒绝缺参、**闸门在真实 waterfall 上真的注入**、卸载后工具注销 |
| **真实引擎装载** | `npm run test:host-load` | 13 项：用宿主自己的预检函数判 manifest（本仓库 + 已安装副本）会不会被停用，再用真实 `dsh` 引擎 `--dump-config` 组合 profile 并校验 `Config`；`DSH_HOME` 指向工作区内临时目录，无需放宽权限 |
| 对外表面审计 | `npm run audit` | 工具/命令/技能契约一致 + 技能命名/BOM 检查，见 §9.3 |
| 脚本类型检查 | `npm run typecheck:scripts` | `scripts/**` 全部是 `.ts`，用 `tsconfig.scripts.json` 单独检查（`strict: false`：它们是从 JS 迁过来的构建脚本，只求抓错不追求类型完备）|
| 真实网络（可选） | `npm run test:net` | 真实学术 API 检索 → 收录 → 笔记 |

`npm run verify` = build + typecheck（src 与 scripts）+ 单元/契约 + 审计 + 端到端，是主线不变的守门命令。

**全部源码与工具链都是 `.ts`**：`src/` 由 `tsc` 编译成 `lib/`（发布产物，`.gitignore` 里），`scripts/`、`tests/`
由 Node 24 直接执行（type stripping，不需要 ts-node 之类的加载器）。代价是**跑脚本的工具链 Node 需要 ≥ 22.18**，
而装机运行时不要求（它读 `lib/` 里的 JS）。

### 9.1 真实场景端到端基准

夹具 `tests/e2e/fixtures/jiangzhou-thesis/`（一所虚构学校的真实形态材料）：

| 夹具 | 作用 |
|---|---|
| `学校论文规范.md` | 字数/查重阈值/引用格式/AI 政策/答辩形式 → 驱动追问与格式检查 |
| `实验数据-检索性能.csv` | 真实运行数据（20 次）→ 驱动第六、七章与图表编号检查 |
| `系统源码摘要.md` | 代码结构 → 驱动第五章与答辩素材 |
| `导师要求.txt` | 导师口径 → 驱动意图规格与决定日志 |

一条命令、**全程离线**跑完 11 环并逐环断言：建库 → 摄取（清单+摘要）→ 追问（含「必答未齐拒绝 done」
负路径）→ 决定留痕 → 七章写作与逐章评审 → G1/G2 闸门（含负路径）→ 全文检查 →
写作风格自查 → docx 构建 → 原创性自查（scan → verify）→ 幻灯（页数/时长窗口）→ 答辩素材。

其中 docx 的校验是**独立 ZIP 解析**：自读中央目录、`inflateRawSync` 解出 `word/document.xml`，
按 UTF-8 断言真实正文与「不含待补/TODO 残留」——而不是只看文件签名。

### 9.2 失败路径与鲁棒性

负路径是必测项，且**最严重的缺陷类型是「静默假装成功」**：
转换器缺失却报成功、抽取失败却返回空正文、读失败却用默认值覆盖。
`tests/robustness.test.ts` 专测数据安全与边界，断言一律成对：
「工具抛错」+「原文件零改动（或零写盘）」。

### 9.3 审计为什么必须有

对外名字（工具名、命令名、技能名）是**契约**：学生与宿主都按名字调用，改名而不改文档
就是文档骗人，改名而不改测试就是契约失守。这类漂移只靠人工看必然漏，
故 `scripts/audit-surface.ts` 把它们固定成断言：**注册集必须恰好等于契约集**，
多一个少一个都失败；技能 frontmatter 的 `name` 必须等于目录名（DSH 按目录名发现技能）；
`SKILL.md` 不得带 BOM（带 BOM 时宿主解析 frontmatter 返回 undefined，**整个技能被静默忽略**——
文件明明在、技能却不存在，是最难排查的一类故障）。

**脚本会自己腐坏，所以它有测试**：审计脚本自身一旦写错（正则不匹配、路径算错、
例外开得太宽），就会给出虚假的绿色。因此它的每条规则要么能被现有测试独立覆盖
（装配契约由 `tests/composition.test.ts` 断言），要么口径收得足够窄、宁少勿假。
审计脚本不再承担「零前身残留」这类**过渡期脚手架**职责：脚手架是给重构过程用的，
重构结束后继续留着，只会留下一条永远为假的例外和一份没人再读的词表。

---

## 10. 已知边界（诚实清单）

1. **PDF 抽取是尽力而为**：扫描版（无文本层）、对象流/加密 PDF 可能抽不到文字；
   工具返回 `ok:false` + 原因，绝不编造内容；低抽取率会带 `lowConfidence` 标记。
2. **旧二进制 Office 格式（.doc/.xls/.ppt）不支持**，明确提示另存为新格式。
3. **查重不接收费系统**：报告的重复率是本地估算，与学校检测结果不可等同；口径与参数写进报告。
4. **幻灯依赖外部转换器**：本机无 marp/pandoc 时只能拿到 Markdown + 转换指引（幻灯文字已是最终稿）。
5. **代码演练内置语言矩阵只覆盖 Go/TS/Python/Rust**，其余语言需在配置里补 `gates`。
6. **子进程不可取消**：pandoc/marp/git 走 `spawnSync`，有超时上限，但 `exec.signal` 不进入子进程。
7. **受限环境下管道 stdio 被拒**：某些沙箱里 `stdio: 'pipe'` 会 `EPERM`，故默认 `stdio: 'ignore'`。
8. **宿主契约以本地 shim 声明**：真实签名核对见 [host-api.md](./host-api.md)，
   运行时行为由端到端基准与真实宿主冒烟兜底。
9. **真实 `dsh` 引擎的装载验证需要写 `$DSH_HOME/profiles/<name>/cordis.yml`**（引擎在
   `--dump-config` 前就会写它）。受限沙箱下该写入会被拒，`npm run test:host-load` 因此需要放宽文件权限；
   `npm run test:host`（真实 cordis，不碰 profile）不需要。
10. **意图规格是「一次到位」的努力而非保证**：已知的返工源会被问完，未知风险仍会在阶段推进中暴露，
    此时应回到 `thesis_intake` 补问并把答案写回规格。

---

## 11. 反目标（明确不做）

1. **不做多插件拆分**——单一插件 = 一次安装、一个配置、一套技能、模块间共享上下文。
2. **不引入运行时第三方依赖**——离线可构建、可评审、供应链风险为零。
3. **不自研 pptx 生成器**——Markdown 为唯一真相，转换交给外部引擎，缺失时给可执行指引。
4. **不接收费查重系统**——只做本地确定性度量，口径写进报告。
5. **不保留旧工具名别名**——别名会让两套叙事长期共存，比改名本身更伤人。
