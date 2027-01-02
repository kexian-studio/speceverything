# Vendored third-party skill packages（provenance 台账）

## ibelick/ui-skills（UI 设计包）

| 项 | 值 |
|---|---|
| 上游 | github.com/ibelick/ui-skills（Skills for Design Engineers，11.5k star） |
| 锁定 commit | `4b5bf7bbde7852d2904aa2bcd1d6bcc62823f721`（2026-11-27 vendor） |
| 许可证 | **MIT**——全文见同目录 `ui-skills-LICENSE.txt` |
| 包（11 个） | baseline-ui · component-canvas · create-canvas · create-design-md · device-frames · fixing-accessibility · fixing-metadata · fixing-motion-performance · improve-ui · photographing-software · ui-skills-root |
| 更新方式 | 重新下载 `codeload.github.com/ibelick/ui-skills/tar.gz/<新SHA>`，逐包替换本目录同名目录，更新本文件 SHA 行后提交——vendor 内容必须永远可复现到具体 commit |
| 与仓库的关系 | 位于 Agent Skills 标准项目发现路径（`.agents/skills/`），随 git 克隆分发给任何按标准扫描的工具（Claude Code/Codex/Cursor/OpenCode 等）；**不入 `skills/` 与 `mudules/`**——预算与审计门禁只治理自有库，审计有意排除 `.agents/` |
| 自主调用 | 各包 description 即触发层：UI 设计（create-design-md 等）、UI 修复（improve-ui + fixing-* 三件）、UI 证据（device-frames/photographing-software）、上下文路由（ui-skills-root） |

## 外部全局安装（不入库）：tt-a1i/archify（架构/流程图与 PR 可视化）

| 项 | 值 |
|---|---|
| 上游 | github.com/tt-a1i/archify（Archify：交互式可编辑离线 HTML 架构/工程图 + 代码架构诊断 + PR 变更可视化） |
| 许可证 | **Apache-2.0**（含 MIT 组件，详见上游 `LICENSE` / `LICENSE-MIT`） |
| 包（2 个） | `archify`（10 种工程图型、离线 `Shift+E` 编辑、结构化校验、SVG/PNG/Excalidraw/PPTX 导出与 8 语言本地代码分析）· `archify-pr`（Git Diff / PR / MR 变更可视化，依赖核心 `archify`） |
| 安装与更新方式 | 因含多语言代码分析与渲染器模块（800+ 文件 / ~26.5 MB），**不 vendor 入库**，采用本机全局安装：`npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent <agent> --global --copy --yes`（也可从 `tt-a1i/archify` 安装；装后可执行 `node <installed-path>/bin/archify.mjs doctor` 验证） |
| 与仓库的关系 | 作为仓库内规格与工程图表的统一绘图引擎（见 speceverything-spec-standards §9，禁用 Mermaid）：所有架构图、数据流程图、状态机、ER 图与依赖图均产出 JSON 源 + 交互 HTML + SVG/PNG 嵌入 Markdown 正文；`archify-pr` 负责 PR/Diff 变更可视化 |
| 自主调用 | description 即触发层：任何需要工程图、PR 变更可视化或本地代码架构诊断的场景均直接调用；工作流内由 spec-standards §9 统一约束，在 project-structure、tech-design 与 task-planning 阶段直接落盘 |

## MiniMax-AI/skills（技术栈开发包，17 个）

| 项 | 值 |
|---|---|
| 上游 | github.com/MiniMax-AI/skills（MiniMax 官方 Agent Skills 仓库，Beta，13.9k star） |
| 锁定 commit | `02853d885acb1abc157477ce00c4d98a8ed14a71`（2026-11-28 vendor） |
| 许可证 | **MIT**——全文见同目录 `minimax-skills-LICENSE.txt`；内含 Apache-2.0 组件，全文见 `minimax-skills-LICENSES-Apache-2.0.txt` |
| 包（17 个） | android-native-dev · buddy-sings · flutter-dev · frontend-dev · fullstack-dev · gif-sticker-maker · ios-application-dev · minimax-docx · minimax-multimodal-toolkit · minimax-music-gen · minimax-music-playlist · minimax-pdf · minimax-xlsx · pptx-generator · react-native-dev · shader-dev · vision-analysis |
| 更新方式 | 重新下载 `codeload.github.com/MiniMax-AI/skills/tar.gz/<新SHA>`，取其中 `skills/*` 逐包替换本目录同名目录，更新本文件 SHA 行后提交——vendor 内容必须永远可复现到具体 commit |
| 与仓库的关系 | 位于 Agent Skills 标准项目发现路径，随 git 克隆分发；**不入 `skills/` 与 `mudules/`**（同 ui-skills 先例：预算与审计门禁只治理自有库，审计有意排除 `.agents/`）。**上游 verbatim 不改动**：`minimax-docx` 的 frontmatter 为多行折叠 description 且带非标 `triggers` 字段（上游原样）——标准 YAML 解析器可正常读取，仅本库 §10 的单行解析器不覆盖该形态（该目录本就不入审计扫描） |
| 与 mudules 的分工 | mudules/*-usage = 自有提炼（强制技术目录树 + 官方出处）；本包 = 上游 verbatim 通用技术指导。feature-tech-design 检索优先级不变：specs/ 项目红线 > mudules/*-usage > 官方文档；本包仅作 mudules 未命中栈的扩展层（如未来项目用 React/Android/iOS/Flutter） |
| 自主调用 | 各包 description 即触发层：前端/全栈/移动端/shader 开发质量指导（*-dev 7 个）、文档四件（pdf/pptx/xlsx/docx）、多模态生成（multimodal-toolkit/music-gen/music-playlist/gif-sticker-maker）、视觉分析（vision-analysis）、buddy-sings（趣味件） |
| 常驻代价 | 17 条 description ≈ 2,065 tokens/轮（绝对值 ×1.3 ≈ 2,685）注册层常驻——纳入前全局常驻 ≈ 4,800，纳入后 ≈ 6,900 |
