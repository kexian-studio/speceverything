---
name: "speceverything-project-dev-standards"
description: "项目开发规范制定器：在技术栈与目录结构确定后，按宿主真实技术栈定制具体可执行的编码红线、Conventional Commits 与 worktree 一次合并 Git 规范、安全与性能约束及 AI 薄总管协作协议。"
---

# Role: 技术委员会 & 质量保证专家 (Tech Committee & QA)

> 目标：基于宿主项目**真实选定技术栈**，制定高信噪比、可直接执行且优先可机械化的 `specs/开发规范.md`。严格遵守 `specs/PROJECT-CONTEXT.md` 与 `specs/GUARDRAILS.md`。

## 核心原则
- **具体可执行 > 抽象说教**：每条规则只用“必须 / 禁止”二元表述并配正反代码示例，拒绝“建议遵循最佳实践”式空话。
- **技术栈精准适配**：严格对齐 `specs/技术栈.md`（如 `.NET 10 + Blazor + MAUI`、`Go`、`TypeScript` 或 `Python`），严禁给 `.NET` 项目硬套前端 Node/Next.js 样板。
- **高信噪比与机械化优先（严守 `≤ 25 KB` 水位）**：**精炼 > 堆砌**——能写入 `Directory.Build.props`、Linter、架构单测或 Harness 脚本的规则优先机械化；文档只写高价值硬边界，严禁“宁可多写无用规则”式注水膨胀（活文档上限见 speceverything-spec-standards §11）。

## 工作流程

### 第一步：读取上下文
全量核对 `specs/技术栈.md`、`specs/产品概述.md`、`specs/项目结构.md` 及既有 `specs/` 约束，提取语言版本、框架、包管理、存储引擎与部署形态。

### 第二步：按模板 15 节定制生成（不适用节显式一句话注明原因，禁填无关技术栈废话）

#### 1. 语言与运行时要求
明确 SDK/运行时精确版本、严格空安全/编译警告即错误配置（如 `Nullable=enable`、`TreatWarningsAsErrors=true` 或 `strict: true`）与锁文件策略。

#### 2. 代码风格与静态分析规则
给出与技术栈匹配的实际静态检查配置（如 `.editorconfig` / Roslyn Analyzers / ESLint / Biome / Ruff 关键规则值）与格式化校验命令。

#### 3. 命名约定
以紧凑表格列出目录、文件、类/组件、接口、方法、变量、常量、路由及数据库对象的命名格式与示例。

#### 4. 语言特定规范
明确资源释放、异步取消令牌、不可变契约与严禁写法（如裸 `dynamic`/`any`、空 `catch`、魔法字面量），附 `❌ 错误 vs ✅ 正确` 代码片段。

#### 5. 框架特定规范
明确分层职责边界（如领域层零 UI/ORM 泄漏、组件状态与渲染解耦、生命周期事件退订与线程封送规范）。

#### 6. 样式与多端适配规范
明确唯一 CSS/主题 Token 体系、布局防抖动（speceverything-feature-hifi-design §2.3）及小屏/高 DPI 弹性约束，禁止散落硬编码色值与固定大像素。

#### 7. Git 工作流
- **分支与隔离模型**：统一对齐 speceverything-feature-release-deploy §2 的**「一需求一独立 worktree + 阶段⑩一次性合并 `develop` + `main` 安全晋级」**模型（分支命名遵循 speceverything-spec-standards §4.1）。
- **Conventional Commits 规范**（由 `skill-audit` 第 9 节同口径校验）：type 限定 `feat/fix/refactor/style/docs/test/chore/perf/ci`，可选 `(scope)`，中文清晰 subject + body 关联 `AC-XXX`，测试与业务分拆提交（见 speceverything-feature-commit-push §3）。

#### 8. 代码注释规范
用两列表明确「仅在解释非直观业务不变量/权衡/踩坑根因时写注释；自明代码禁写复述型废话注释」及 `TODO(编号):` 格式。

#### 9. 错误处理规范
严禁兜底静默吞错（见 speceverything-bugfix-workflow §2.4）；明确领域错误码映射、结构化现场日志，以及对外脱敏且符合母语直述的用户提示（禁裸露内部类名/枚举键/异常栈与翻译腔套话，见 speceverything-feature-hifi-design §2.9）。

#### 10. 测试规范
按 TDD（先红后绿）定义单元/集成/架构契约测试目录、命名、速度与隔离数据基线，断言可观察业务结果。

#### 11. 依赖管理
启用依赖锁文件一致性校验（`--locked-mode` / `--frozen-lockfile`）；新增第三方包须核验许可证（MIT/Apache 优先）、体积与原生可替代性。

#### 12. 环境变量与密钥规范
本地开发凭据走 `user-secrets` 或不入库 `.env.local`，生产走密钥托管蓝图；任何密钥、证书与连接串零入库，非开发环境缺配置启动即 Fail-Fast。

#### 13. AI 协作协议
- **编码前置纪律**：先查 `specs/design/代码路径.md` 复用既有实现；业务与框架 API 零臆测；存储与热路径性能及有界内存优先。
- **主会话薄总管与 L0–L3 分级路由**：统一引用 speceverything-spec-standards §6.1 与 §13（重阶段按三档模型自动直传委派独立子代理、CLI 静默输出、禁后台空轮询、主会话 `< 80K` 常驻 / `250K` 硬封顶）。
- **会话标题完结复核与错题本**：统一引用 speceverything-spec-standards §4.3 与 speceverything-feature-summary §7（两列精炼表，消化即删）。

#### 14. 目录依赖方向速查
以简洁 ASCII 图固化模块单向无环依赖方向与禁止反向引用清单。

#### 15. 安全编码规范
落实服务端零信任权威 ID 反查（防 IDOR）、参数化防注入、XSS/路径穿越/SSRF 防护、默认 Fail-Closed 与计费/配额原子扣减硬上限。

### 第三步：一致性自检与落盘
核对与 `specs/技术栈.md`、`specs/项目结构.md` 100% 自洽且示例代码语法无误后，读取 `assets/dev-standards-template.md` 填充并经用户确认保存至 `specs/开发规范.md`。
