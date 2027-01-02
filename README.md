# SpecEverything V2.0

**中文** | [English](README.en.md)

规格驱动的 AI 协作工作区。核心理念：**每一个结论都有可核对的证据，每一步交付都可追溯、可复现**。

## 这套 skill 的特点与优势

### 1. 每步有主导——不会走偏

一个需求十个阶段（需求→设计→技术→拆解→TDD→复核→验收→发布→复盘→落库），每个阶段**只有一个 skill 主导**：它独占定义该步骤的产出物格式与质量门禁。横切纪律（编号/目录/命名）由唯一定义处持有，冲突以它为准。第三方过程工具只做受约束参与（中间态，不替代产出物）——**AI 不会在错误的阶段做错误的事**。

### 2. 默认连续推进——不需要反复说"继续"

阶段间衔接**不设节奏门**——skill 完成即报告即进入，把人的参与留给真正需要判断的时刻（设计定稿、验收结论、方案级问题裁决）。一次全流程交付只需 3 次人工介入，而非 10 次。

### 3. 十节机械门禁——每条规则都有可伪造的验证

| 检查 | 拦什么 |
|---|---|
| §1 引用完整性 | 跨 skill 引用断链 |
| §2 模板存在性 | 引用了不存在的文档模板 |
| §3 路径约定 | `spec` 单数（缺 s 的目录前缀）混入 |
| §4 预算门禁 | SKILL 库篇幅失控 |
| §5 mudules 目录树 | 技术实践库缺必需文件 |
| §6 双定义检测 | 同一条规范句写了两个文件（漂移前夜） |
| §7 CJK 脚本编码 | PS 5.1 静默劣化中文字面量 |
| §8 索引状态枚举 | 状态名不在合法集合内 |
| §9 提交信息规范 | 非 Conventional Commits |
| §10 Agent Skills 合规 | frontmatter 字段/name/description 违反开放标准 |

全部确定性、任何人复跑同结果——**审计本身也被变异测试验证**（11 处植入缺陷全捕获）。

### 4. 领号制——多会话并行不撞号

编号不靠"查快照取最大"（竞态），靠**登记册领号**：`git fetch` → 在 `specs/编号登记册.md` 登记 → 立即推送 origin/develop → 推送成功即持有。两会话同时领号？后推方跳号顺延，不冲突、不覆盖。

### 5. 一次合并模型——多会话不互锁

每个需求到 `develop` 只合并一次（⑩ 收口提交推送后执行，⑧ 只做合并前检查）；发布与交付流程解耦，为**管道外独立动作**——测试环境批次发布单入口执行（或由 CI/CD 单并发队列托管），正式环境上线只从 `main` 按需安全晋级触发，并在发布前确认目标环境、核对分支一致性与线上前值作为防呆兜底——根治多会话并发发布互锁与孤儿锁。

### 6. 出处或删除——没有愿景式条款

每条规则要么挂**真实失灵事件**（git 台账、错题本、交付痕迹），要么挂**可伪造门禁**（机械检查、判读探针）。两者都不是的条款一律删除——执行密度 64/64 = 100%，零待审。

### 7. Agent Skills 开放标准——跨工具即插即用

- 23 个第一方 skill 位于标准发现路径 `.agents/skills/`（junction 指向 git 源，仓库一改全局即生效）
- 11 个第三方 UI skill 包（ibelick/ui-skills，MIT）vendor 入库随克隆分发
- 任何按标准扫描的工具（Claude Code / Codex / Cursor / OpenCode…）都能发现并按描述自主调用

### 8. 错题本有牙齿——同类问题不出现第三次

每条错题沉淀**可核对的预防措施**（默认规则、机械检查项、审计门禁），不只是记录个案。已被机械化的陷阱：PS 5.1 编码三坑（BOM / stderr / 控制台解码）、生成物易变字段、行列表同名遮蔽——全部有审计节拦截。

### 9. Token 经济——常驻成本与运行时水位双控

- 注册层（23 条 description）+ 协议层 + vendor 目录 ≈ 4,800 tokens/轮常驻
- 全部 skill 正文按需加载（progressive disclosure），单次触发成本最大 4,539 tokens
- 运行时采用**主会话薄总管 + 阶段子代理分批与三档分流隔离**（speceverything-spec-standards §13）：用户全程留在同一主会话窗口（常驻目标 `< 80K`、触达 `250K` 强制 `/compact`、禁多需求串烧），全类型子代理（含内建 `self`/`research`/`browser` 与自定义 `code-fixer`）均须显式传模（严禁省略 `Model` 或偷懒 `inherit`，派单前明示模型）、遵守四类重工序物理切分（合并/编码/`>5` 模块横扫/浏览器复验禁混包，跨工序 `150K` 即换新代理）并实施轮数/Context 双熔断——只读调研/浏览器验收（`browser ≤ 50 步 / 180K`）/⑧常规合并检查/⑩收口提交合并清理/文案台账/轻量单测走高速轻量档（显式 `Model="Gemini Neon (Low)"` / `--model gemini-4-neon --effort low` 或 `flash`），常规②原型/常规③方案/④任务规划/⑤纯代码自动化 TDD 编码（重型 1~2 Task、常规 2~3 Task 且 `≤ 60` 轮/`250K` 硬封顶，整需求真机 UI 验收统一收口阶段⑦）/⑥代码复核/⑦黑盒与盲测编排（超 `40` 轮/`200K` 按页分批）/⑧复杂冲突与首次部署/⑨复盘/复杂 Bug 修复与自定义 `code-fixer` 跨仓修复（`≤ 80` 轮/`250K` 硬封顶）锁定开发与质量主力档（显式 `Model="Gemini Neon (Medium)"` / `--model gemini-4-neon --effort medium`），高档强模仅重大跨底座重构/全局架构设计/疑难攻坚/全局安全终审时按需单次启用（绝不设为默认，不默认 `Carbon`/`high`/`xhigh`/`Opus`），配合精确坐标直传、大文件分段控流、CLI 静默输出、禁后台空轮询与冷却胖会话防冷重载护栏，完结即释放中间过程上下文
- 估算公式经实测校准：偏低系数 1.298，绝对值按 ×1.3 读数

### 10. 会话可定位——领号即命名、完结必复核

领号后立即更新会话标题为「编号-名称-日期」，主题显著演进时同步调整，且**每次会话完成前必须通盘复核并完善会话标题**（speceverything-spec-standards §4.3）——确保标题准确匹配整场会话的实际产出，并纳入涉及的全部需求（`F00X`）、变更（`CR-XXX`）与缺陷（`BUG-XXX`）编号（支持 Antigravity `UpdateConversation`、OpenCode `session.rename` 等宿主改名接口，无接口时显式给出建议标题），多会话并行与历史回溯一眼可辨。

### 与常见 AI 编码工作流的区别

| 常见工作流 | SpecEverything |
|---|---|
| AI 直接写代码，事后补文档 | 先需求 AC → 再设计定稿 → 再技术方案 → 才写代码 |
| 写完说"搞定了" | 十阶段各产出物落盘，证据双轨（磁盘+会话展示），验收逐 AC 留证 |
| 改了就改了 | 变更走 CR 编号，行为与规格不符走 BUG 编号，两者不混用 |
| 门禁靠自觉 | 十节机械审计 + 变异自证 + 24 个 Pester 用例，任何人一条命令复验 |
| 说"下次注意" | 错题本带可核对预防措施，审计门禁机械化拦截 |
| 需求/方案/代码散落各处 | 一个需求一个规格目录，编号/状态/文档全部入索引 |
| 每步都要人说"继续" | 默认连续推进，只在不可替代的人工确认点停下 |

#### 0→1 项目：使用 vs 不使用规格驱动

本质区别不在“能不能写出来”，而在**项目长到第 5~10 个功能后会不会失控**：

- **不用规格驱动（对话直出 / Vibe Coding）= 前快后慢**：前 1~2 天出原型极快，但几轮换会话后 AI 逐渐丢失早期架构与业务边界，容易改 A 坏 B、接口漂移、重复造轮子；隐性返工 Token 消耗高，人被迫充当“人肉上下文 + 全程监工”。
- **使用规格驱动（SpecEverything）= 前慢后快**：前期需先沉淀产品概述、技术栈、架构与 AC（前置 Token 较高），但每个新会话都可凭磁盘上的 `specs/` 秒级恢复上下文，边际复杂度平稳，返工率低；人的角色从“盯代码细节”上移为“产品与架构裁决者”。

| 维度 | 不用规格驱动 | 使用规格驱动 |
|---|---|---|
| **需求清晰度** | 需求散落在聊天记录，AI 靠猜补全边界，做完才返工 | 先写 AC（GWT + 异常场景），写代码前暴露歧义 |
| **架构一致性** | 每次新会话自由发挥，易演变成“缝合怪” | 全局 `架构.md` + `技术栈.md` + 技术方案前置约束 |
| **跨会话 / 多人交接** | 换窗口或换人即“失忆”，需反复重喂背景 | `specs/` + `features/index.md` 即持久化记忆，随时续跑 |
| **Token 账本** | 单次省、中后期扯皮与推倒重写的隐性成本高 | 前置文档开销明确，换取低返工与可控长期成本 |

#### 适用边界与推荐节奏

- **适合直接上规格驱动**：长期迭代的正式产品、核心业务复杂、多会话/多人并行、对回归与可追溯有要求。
- **不适合重度规格驱动**：一次性脚本、半天验证想法的抛弃型 MVP / Demo（方向未定时走完十阶段属于过度投入）。
- **推荐 0→1 节奏**：**0→0.1 探索期**可轻量跑通原型验证方向；一旦确认长期演进，在 **0.1→1** 立刻切入规格驱动，把架构、索引和 AC 钉死。

## 目录结构

> 下图为**运行后完整状态**：`specs/` 与 `docs/` 下除 PROJECT-CONTEXT.md、GUARDRAILS.md 外的文档均由各阶段 skill 在实际交付中生成。首个需求 **F001（审计变异测试）已于 2026-11-27 完成全流程交付**（证据：`specs/features/F001-审计变异测试-20261127/交付记录.md`）；树中其余示例路径仍为示意结构，由后续需求逐目录落成。

```text
SpecEverything/
│
├── README.md                        # 本文件：工作区总览
├── README.en.md                     # 英文版工作区总览
│
├── specs/                           # 规格体系（唯一事实源）
│  ├── PROJECT-CONTEXT.md           #   项目上下文强制协议（每个 skill 必读）
│  ├── GUARDRAILS.md                #   边界守卫：阶段拦截规则与话术
│  ├── 产品概述.md                  #   产品愿景/用户/场景（project 阶段产出）
│  ├── 技术栈.md                    #   技术选型结论
│  ├── 项目结构.md              #   模块划分与依赖方向
│  ├── 开发路线图.md                #   开发顺序与里程碑
│  ├── 开发规范.md                  #   代码规范 + AI 协作协议（§3 含错题本机制）
│  ├── 错题本.md                    #   缺陷沉淀：现象/根因/修复/预防（可核对的拦截措施）
│  ├── design/
│  │  ├── 架构.md                  #   全局架构图（Archify：模块职责 + 依赖方向，spec-standards §9）
│  │  ├── 代码路径.md              #   全量符号级调用链账本（feature-summary §4.5）
│  │  ├── 终端与分辨率基线.md      #   全端 × 多分辨率分级基线（spec-standards §10）
│  │  ├── 盲测用例总表.md          #   全项目最新盲测用例总表，供全面盲测消费（feature-blackbox-test §10）
│  │  └── 安装部署与发布说明/      #   新环境冷启动安装、部署与测试/正式发布手册目录（总览 + Linux/Windows 环境 + Web/Windows/App 客户端独立说明，spec-standards §12）
│  └── features/
│      ├── index.md                 #   需求索引：编号/名称/状态（规划中→…→已完成）
│      ├── F001-某功能-20261120/  #   每个需求一个独立目录（编号递增不复用）
│      │  ├── 需求说明.md          #     主文档：AC-XXX（GWT，三类场景）
│      │  ├── UI设计图/            #     高保真原型 + 区域标注图（feature-hifi-design）
│      │  ├── 技术方案.md          #     开发思路 + 架构图 + 数据流程图 + API/DB（tech-design）
│      │  ├── 任务规划.md          #     Task-XX 垂直切片 + 验证标准 + 执行反省块
│      │  ├── 变更任务_CR-001-XX.md#     变更登记（feature-evolution）
│      │  ├── 编码复核.md            #     代码复核三维度结论（feature-code-review）
│      │  ├── 测试用例.md          #     细到操作步骤的常规 AC 用例（blackbox-test）
│      │  ├── 盲测用例.md          #     本需求信息隔离盲测用例，同步至总表（feature-blackbox-test §10）
│      │  ├── 验收截图/            #     F001-AC003-移动端选中状态.png（blackbox-test）
│      │  ├── 过程复盘.md          #     效率损失排查 + 改进闭环（feature-summary）
│      │  ├── 代码路径.md          #     本需求增量符号调用链（feature-summary）
│      │  ├── 交接-YYYYMMDD-F001.md #     按需临时交接件（仅未完结续跑时由 feature-summary 生成，收口即删）
│      │  └── 交付记录.md          #     提交哈希/合并记录/种子评估结论
│      └── F002-…
│
├── docs/
│  └── 发布记录.md                #   批次发布与正式上线单表台账（feature-release-deploy §6）
│
├── skills/                          # Skill 库（本文档 §Skill 一览）
│  ├── standard/
│  │  └── speceverything-spec-standards/          #   规格创建规范唯一定义处
│  │      └── SKILL.md
│  ├── speceverything-bugfix-workflow/
│  │  ├── SKILL.md                 #   Bug 修复：根因决策顺序、最小改动、不兜底
│  │  └── assets/
│  │      └── bugfix-report-template.md
│  ├── feature/                     #   功能级：一个需求从生到死的各阶段执行器
│  │  ├── speceverything-feature-requirements-clarification/  # ① 需求对话与 AC
│  │  ├── speceverything-feature-hifi-design/                 # ② UI 设计稿（原型 + 标注图）
│  │  ├── speceverything-feature-tech-design/                 # ③ 技术方案（三要素 + 全局架构同步）
│  │  ├── speceverything-feature-task-planning/               # ④ 任务拆分（垂直切片）
│  │  ├── speceverything-feature-implementation/              # ⑤ TDD 实现（七问反省块）
│  │  ├── speceverything-feature-code-review/                  # ⑥ 代码复核（过度设计/架构/规范三维度）
│  │  ├── speceverything-feature-blackbox-test/                # ⑦ 真实用户模拟验收（证据双轨）
│  │  ├── speceverything-feature-release-deploy/              # ⑧ 合并 + 发布（worktree 模型唯一定义处）
│  │  ├── speceverything-feature-summary/                     # ⑨ 复盘收口：复盘/沉淀/会话评估（含 2 个模板）
│  │  ├── speceverything-feature-commit-push/                 # ⑩ 提交与推送（最末环节）
│  │  └── speceverything-feature-evolution/                   # 变更流程（CR-XXX）
│  └── project/                     #   项目级：启动与技术治理
│      ├── speceverything-project-requirements-clarification/  # 启动需求澄清
│      ├── speceverything-project-product-overview/            # 产品概述
│      ├── speceverything-project-tech-stack/                  # 技术选型
│      ├── speceverything-project-structure/                   # 目录结构（顺带建立全局架构）
│      ├── speceverything-project-roadmap-planning/            # 路线图
│      ├── speceverything-project-dev-standards/               # 开发规范（AI 协作协议）
│      └── speceverything-project-initialization/              # 初始化执行
│
├── mudules/                         # 技术最佳实践库（约定见 mudules/README.md）
│  └── <tech>-usage/                #   SKILL.md + references/（必含技术目录树 *directory-tree*.md）
│      └── references/
│
└── tools/                           # 机械门禁与复用资产：skill-audit.ps1（十节审计）· skill-mutate.ps1（变异自证）· tests/（24 用例 + golden 锚点）· measure-tokens.py（token 实测校准）· 台账与审计证据；改动 skill 库后先跑审计再提交
└── .agents/                          # 双层 skills/：23 个指向仓库源目录的 junction（机器本地，不入库）+ 28 个 vendor 第三方 skill 包（11 个 UI + 17 个 MiniMax 技术栈开发包，**入库**，来源/SHA/许可证见 .agents/skills/VENDORED.md，随克隆分发给所有按标准扫描的工具；架构/PR 可视化工具 `archify` / `archify-pr` 采用本机全局安装、不入库）；worktrees/ = 代理工具临时工作区（内容全忽略）
```

## 交付流程（一个需求的完整生命周期）

```
① 需求分析 → ② UI 设计稿 → ③ 技术设计 → ④ 任务规划 → ⑤ 实现(TDD) → ⑥ 代码复核 → ⑦ 黑盒验收
→ ⑧ 合并前检查（验收通过、对齐 origin/develop，不合并；发布为管道外独立动作，不属于流程步骤）
→ ⑨ 复盘收口（种子数据评估 → 过程复盘 → 知识沉淀 → 会话延续评估）
→ ⑩ 提交与推送（统一提交遗留变更、推送、一次性合并 develop、清理 worktree）
```

每个阶段由一个 feature skill 执行；跨阶段的横切纪律（规格目录与索引、worktree 模型、验收证据、收口门禁、阶段子代理上下文隔离）由对应 skill 作为唯一定义处持有。运行时默认按**主会话薄总管模式**（speceverything-spec-standards §13）调度：顶层主会话只负责需求澄清拍板、向用户渲染展示设计图/验收截图与跨阶段衔接，各重执行阶段派发独立子代理落地并在阶段结束时自动释放上下文，用户无需手动切新会话或频繁 `/compact`。

每个阶段完成时，由该阶段 skill 报告下一阶段（编号 + 名称）并**直接进入**——门禁拦的是**内容越级**（在错误的阶段做错误的事），不是**节奏停顿**（每步等人推）。用户随时可说"停"中断。

**默认连续推进。** 仅在以下不可替代的人工确认点停下等用户点头：
- ② **设计定稿**——用户点头才能进技术设计（hifi-design 自身门禁）
- ⑤ **开发前并行冲突评估（高冲突）**——检测到与其他正在开发的需求代码冲突较大时暂停，等前置需求开发完成合入后再拉取最新代码开发（冲突小不暂停，留待合并时解决；见 `speceverything-feature-implementation`）
- ⑦ **验收结论**——用户确认才能进合并（blackbox-test 自身门禁）
- 复盘中发现 **C2 方案性问题 / C3 行为与规格不符**——需用户裁决路由
- ③④⑥ 中发现**多种可行方案各有利弊**且影响核心行为——列出推荐继续，用户反对才停
- 用户明确说"停"

其余一切阶段间衔接**不设节奏门**——skill 完成即报告即进入，把人的参与留给真正需要判断的时刻。

**设计原则（主导权三层分工）**：每个开发步骤由一个对应的 skill **主导**——它是该步骤唯一的执行主导与产出物定义者；横切纪律由唯一定义处 skill 持有（见下表，冲突以它为准）；第三方工具（如 vendor 的 ui-skills、全局安装的 archify / archify-pr）在对应第一方 skill 约束下参与产出（见 hifi-design 产出物节与 spec-standards §9 图表资产规范）——参与不改变阶段主导权、强制产出物与定稿门禁。

**无 UI 需求的路由**：阶段②（hifi-design）的适用门禁是其注册层 description「需求涉及 UI、界面、页面、交互、原型、设计稿」——纯 CLI/后端需求跳过②，跳过判定在会话中留痕，⑨ 复盘核对路由依据（出处：F001 试交付发现，README 线性流程曾未定义跳过路径）。

## Skill 一览

### 功能级（skills/feature/）

| Skill | 职责 | 关键条款 |
|---|---|---|
| speceverything-feature-requirements-clarification | 需求对话与 AC 产出 | AC 编号 + Given-When-Then；按涉及属性前置摸清业务量级及异常中断/权益结算/结果锁定等核心业务边界；规格目录 `specs/features/XXX-功能名称-YYYYMMDD/` 与 `index.md` 索引状态；编号交流必须「编号 + 名称」。 |
| speceverything-feature-hifi-design | 高保真 UI 设计 | 设计稿先于技术方案；定 UI 交付方向前先看平级设计风格保持整体一致（§2.6）；满足布局稳定性（防布局抖动，§2.3）与复合交互态及上下文复位契约（键鼠协同、切对象防串状态、旁路门禁一致、揭示与编辑互斥，§2.8）；UI 完成稿及多方案抉择中每个候选、推荐与组合方案须完整独立成稿、禁止让用户脑补拼合（§2.4 / §3）；设计与操作逻辑遵循从左到右、从上到下且主次分明不喧宾夺主（§2.5）；导航与信息层级采用横竖交错排布（§2.7）；界面与提示文案母语化（去翻译腔与公文/工程黑话且保留标准专业术语，§2.9）；原型与标注图当即在会话中渲染展示，经用户定稿才可继续 |
| speceverything-feature-tech-design | 技术方案（含开发思路/架构图/数据流程图三要素） | 每条 AC 必须在方案中有着落（→ AC-XXX 追溯）；按功能涉及面前置落实架构防熵增（单向无环/防大文件堆叠/横向注册表收敛与旧轨清理）、长期数据生命周期与有界承载、零信任与状态机安全、并发异步生命周期与毒丸隔离、以及 AI 生成内容与提示词母语化防篡改契约（§1–§5 / §4.2）。 |
| speceverything-feature-task-planning | 任务拆分 | 垂直切片；每个 AC 可追溯到至少一个任务。 |
| speceverything-feature-implementation | TDD 实现 | 开发前并行冲突评估（高冲突暂停待合入拉新，低冲突继续留待合并解决）；无失败测试不写实现；每任务自检反省；业务/测试分开提交；不推翻技术方案。 |
| speceverything-feature-code-review | 代码复核（黑盒验收前的质量门） | Gate 1 机器护栏（防环/大文件禁增/非 Dev 旁路/锁文件等）+ Gate 2 独立复核三维度：过度设计清点（豁免技术方案必要工程基线） / 架构与安全承载落位 / 规范符合性；C1 直接修、C2 回技术方案、C3 走 bugfix-workflow；不通过不得进入验收 |
| speceverything-feature-blackbox-test | 真实用户模拟验收（含分场景路由、按需盲测与总表） | 全端真实入口按 AC 分级验收（按 S1–S7 场景在 5 套验收方案间路由：Chrome DevTools CLI/MCP、内置 browser、公共巡检脚本、直验与原生入口；Tier 1 全交互流与无内部 Mock 跨模块真实贯通 + Tier 2 边界巡检）；截图磁盘留证 + 会话展示双轨不可替代；日常单功能与常规 UI/CR 默认单遍验收，仅全新核心主流程/全局导航大改版或发版前整站回归触发信息隔离盲测并维护项目级盲测用例总表 |
| speceverything-feature-evolution | 需求变更 | 变更走 CR 编号流程；行为与既定规格不符走 bugfix-workflow，两者不混用 |
| speceverything-feature-release-deploy | worktree 分支模型 + 合并前检查与发布 | 一需求一 worktree（含清理与需求数据库隔离，唯一定义处）；一次合并模型：⑧ 只做合并前检查，需求分支由 ⑩ 一次性合并 `develop`；测试环境批次发布与正式环境安全晋级上线（只从 `main` 发，§2.5）为管道外独立动作，发布前确认目标环境、核对锁文件/打包过滤/运行配置与安装部署说明；发布记录齐全才可声明上线完成。 |
| speceverything-feature-commit-push | 提交与推送（feature 最末环节，复盘沉淀之后落库） | 变更清单核对 + 秘密扫描；业务/测试分开提交（唯一定义处）；收口提交后**一次性合并 develop**再清理 worktree；推送后核对远端并由顶层主会话完成会话标题完结复核后才可宣告交付全部结束 |
| speceverything-feature-summary | 复盘与沉淀（流程收口） | 种子数据评估 → 过程复盘 → 知识沉淀（顺手无损压缩触达文档、禁为压缩而压缩，§4.4；日常轻判系统健康水位、按信号触发跨需求周期治理且同域 P0 未清零优先治理，§4.9） → 会话延续评估（需求彻底收口不写交接文档）；四步未完成不得标记交付全部完成 |

### 项目级（skills/project/）

| Skill | 职责 |
|---|---|
| speceverything-project-requirements-clarification | 项目启动需求澄清 |
| speceverything-project-product-overview | 产品概述文档 |
| speceverything-project-tech-stack | 技术选型 |
| speceverything-project-structure | 目录结构设计 |
| speceverything-project-roadmap-planning | 开发路线图 |
| speceverything-project-dev-standards | 开发规范（含 AI 协作协议与错题本机制） |
| speceverything-project-initialization | 项目初始化执行 |

### 其他

- **speceverything-spec-standards**：规格创建规范唯一定义处——规格目录 `specs/features/XXX-功能名称-YYYYMMDD/`、各阶段文档命名、`index.md` 索引状态、编号体系、会话标题规范与完结复核、编号交流规则与阶段子代理调度协议。
- **speceverything-bugfix-workflow**：根因决策顺序、最小改动、同类反模式横扫（防修 A 留 B，§2.1 / §3）、无根因不兜底（记错题本「待查」）。

## 横切纪律的唯一定义处

| 纪律 | 定义处 |
|---|---|
| 规格目录结构与各阶段文档命名 | speceverything-spec-standards §1–§2 |
| 索引状态与编号体系、编号交流规则、L0–L3 变更风险分级路由 | speceverything-spec-standards §3–§6 / §6.1 |
| 会话标题规范与完结复核（领号更名、主题演进更新、会话完结匹配全会话并纳入 F00X/CR-XXX/BUG-XXX 编号） | speceverything-spec-standards §4.3 |
| AC 质量标准（编号/GWT/三类场景） | speceverything-feature-requirements-clarification |
| UI 布局稳定性（防布局抖动：提示不挤流/长短文案防换行跳动/切态预占位） | speceverything-feature-hifi-design §2.3 |
| UI 完成稿完整交付与多方案抉择（每个候选、推荐及组合方案须完整独立成稿，禁止仅文字描述或给 A/B 却让用户想象 A+B 组合） | speceverything-feature-hifi-design §2.4 / §3 |
| UI 设计与操作流向及主次分明（信息排布与交互动线遵循从左到右、从上到下；搞清主次、不喧宾夺主，核心内容与主 CTA 占视觉焦点，辅助元素降权退位） | speceverything-feature-hifi-design §2.5 |
| UI 整体设计风格一致性（定方向前先检视平级页面/模块既有风格并保持一致） | speceverything-feature-hifi-design §2.6 |
| UI 层级设计（横竖交错：相邻导航与信息层级横向/纵向交替排布，默认禁止同轴向连续堆叠） | speceverything-feature-hifi-design §2.7 |
| UI 复合交互态与上下文复位（指针+键盘协同、切对象状态复位、旁路门禁一致、揭示与编辑锁定互斥） | speceverything-feature-hifi-design §2.8 |
| UI 界面与提示文案母语化（地道母语直述、去翻译腔与公文/工程黑话、保留标准专业术语禁低龄化矮化、多语种母语达意） | speceverything-feature-hifi-design §2.9 |
| 架构防熵增、长期数据生命周期与有界承载、零信任安全、并发容错与定案前五维正交反例自检 | speceverything-feature-tech-design §1–§5 / §4.1 |
| AI 生成内容与提示词母语化契约（Prompt 防元语言传染、专业术语保真与比喻必先定义纪律、纯函数防篡改守卫与后台零扣费静默精修） | speceverything-feature-tech-design §4.2 |
| worktree 分支模型与命名 | speceverything-feature-release-deploy §2 |
| 阶段完成报告与交接文档落位（需求目录内） | speceverything-spec-standards §2 |
| worktree 生命周期与需求数据库隔离 | speceverything-feature-release-deploy §2.1 / §2.2 |
| 开发前并行冲突评估、TDD 铁律、回归口径、任务反省块 | speceverything-feature-implementation |
| 代码复核三维度与处置路由（C1/C2/C3） | speceverything-feature-code-review |
| 提交纪律（业务/测试分开提交）与推送核对 | speceverything-feature-commit-push §3–§5 |
| 分场景测试与验收方案路由（5 套方案 × S1–S7 路由与降级链） | speceverything-feature-blackbox-test §2 |
| 验收证据纪律（双轨：磁盘 + 会话展示） | speceverything-feature-blackbox-test §6 |
| 信息隔离盲测模式（触发/隔离/分级放行） | speceverything-feature-blackbox-test §10 |
| 种子数据评估、过程复盘、会话延续评估、收口门禁 | speceverything-feature-summary |
| 文档重构与顺手无损压缩（禁为压缩而压缩） | speceverything-feature-summary §4.4 / §4.7 |
| 系统健康水位、周期专项治理触发与同域 P0 底座缺陷优先清零门禁 | speceverything-feature-summary §4.9 |
| 错题本条目格式 | speceverything-feature-summary §7 |
| 阶段边界与越界拦截 | specs/GUARDRAILS.md + 各 skill 自带边界声明 |
| 全局架构资产（specs/design/架构.md）与同步义务 | speceverything-spec-standards §9 + speceverything-feature-tech-design 全局架构同步条款 |
| 终端与分辨率基线资产（全端 Tier 1/Tier 2 分级矩阵） | speceverything-spec-standards §10 |
| 迭代时效与事实优先级（历史需求回标与核验） | speceverything-spec-standards §11 + specs/PROJECT-CONTEXT.md |
| 安装、部署与发布说明资产（目录：总览 + 各环境与客户端独立手册） | speceverything-spec-standards §12 + speceverything-feature-release-deploy §1 / §2.5 |
| 阶段子代理调度与上下文隔离（主会话薄总管模式） | speceverything-spec-standards §13 |
| 项目上下文强制读取 | specs/PROJECT-CONTEXT.md |
| 技术最佳实践检索（mudules/*-usage，未命中则官方文档） | speceverything-feature-tech-design 前置条件·技术实践检索 |
| 数据与缓存 3～5 年长期承载门禁（有序主键/大字段外置/退场清理/缓存可销毁与稳态内存/运行参数联动） | speceverything-feature-tech-design 数据模型与存储 + 承载量与性能设计 |

## 关键约定

- **编号交流**：提及 F00X / CR-XXX / BUG-XXX / Task-XX / AC-XXX 时必须同时给出名称。
- **领号制与会话标题完结复核**：选号 = 领号——在 `specs/编号登记册.md` 登记一行并**立即提交推送** origin/develop，推送成功即持有；选号前必须 `git fetch` 以登记册为准（speceverything-spec-standards §4.2）。领号后立即更新会话标题，且**每次会话完成前必须重新审核并完善标题**以匹配整场会话内容并纳入涉及的 `F00X`/`CR-XXX`/`BUG-XXX` 编号（speceverything-spec-standards §4.3）。
- **默认连续推进**：阶段间衔接不设节奏门——skill 完成即报告即进入；仅在 ②设计定稿、⑤开发前高冲突暂停、⑦验收结论、C2/C3 路由点、用户说"停"时停下。
- **开发前并行冲突评估**：准备编码前先核查其他正在开发的需求（活跃 worktree / 未合并分支）与当前需求的代码冲突度——高冲突暂停等待其完成合入，再拉取最新代码开发；低/无冲突正常推进，合并时解决冲突（详见 speceverything-feature-implementation）。
- **一次合并与发布防呆**：每需求到 `develop` 只合并一次（⑩ 收口提交推送后执行）；发布为管道外独立动作，测试环境批次发布单入口或由 CI 队列执行，正式环境只从 `main` 经测试安全晋级按需触发（speceverything-feature-release-deploy §2.5）；发布前确认目标环境并核对分支一致性与线上前值，不用登记册写 Git 文件锁（release-deploy 第 2.3 节）。
- **证据双轨**：验收截图既要落盘到规格目录 `验收截图/`，也要当即在会话中渲染给用户看。
- **收口门禁**：种子评估、复盘、沉淀与会话延续评估未完成时，不得声明"交付流程全部完成"；禁止 force 删除等绕过手段。
- **错题本**：`specs/错题本.md` 按主题分组维护两列精炼表（`场景/雷区 | 正确做法/防线`），严控 `≤ 12 KB`；防线落入自动化测试/脚本或 `开发规范.md` 后立即消化即删（speceverything-feature-summary §7）。
- **范围纪律与 L0–L3 风险分级路由**：按变更路径与契约指纹确定性路由 `L0（纯静态文案/文档）`、`L1（≤3 源码文件非 UI 局部变更/修复）`、`L2（标准功能/涉 UI）`、`L3（高危底座/支付/鉴权/迁移/跨仓契约）` 最小充分门禁集（speceverything-spec-standards §6.1）；管道外单点任务改完即停（GUARDRAILS 第 1.1 节）。
- **迭代时效与事实优先级**：冲突时以 `当前代码 + specs/design/ 全局资产 > 进行中的需求/CR > 已归档历史需求` 为准；活文档过时即删或整节重写，严禁打 `已废弃`/`部分演进` 标签，亦不回头给已归档历史需求目录打时效回标（speceverything-spec-standards §11）。
