# AGENTS.md — SpecEverything Skill 开发规范

本仓库是 SpecEverything 的 Skill 规范库。在本仓库内新增、修订或重构任何 Skill（`skills/`、`mudules/`）、规格文档（`specs/`）或总览文档（`README.md` / `README.en.md`）时，必须遵守以下纪律。

## 1. 全篇术语统一（强制）

开发或修订 Skill 时，引入新术语、调整概念边界或统一命名（如环境名称、角色称谓、阶段名称、文档路径）必须做到**全篇与跨文件一致**：

1. **同步覆盖五处**：
   - 目标 Skill 的 `frontmatter description`（注册层触发描述，决定新会话能否准确命中）；
   - 目标 Skill 的全部正文章节（不漏掉前置条件、互斥检查、验收、记录、边界等段落）；
   - 配套模板文件（`assets/*.md`）；
   - 上下游联动 Skill（引用或衔接该流程的其他 Skill）；
   - 总览文档（`README.md` 与 `README.en.md`）。
2. **禁止局部改名留旧词**：修改完后必须用旧术语关键词做一次全库检索，确认无残留混用（例如同一套流程内混用旧称与新称导致口径冲突）。

## 2. 单一事实源与重构纪律

- **唯一定义处**：每条横切纪律只在唯一定义处完整书写，其他 Skill 仅用一行引用（如 `speceverything-spec-standards §12`），避免触发审计第 6 节双定义检测与后续漂移。
- **直接重构、不打补丁**：修订条款时直接重写为当前最新完整表述，不在旧条款后追加“补充：/注意：”，不保留已废弃的旧说法。
- **模板引用归属**：`assets/` 目录下的 `.md` 模板路径仅允许在同级 Skill 目录内的 `SKILL.md` 中直接引用（审计第 2 节按同级目录校验存在性）；跨 Skill 提及模板时引用对方 Skill 章节。

## 3. 改动后机械验证（必跑）

修改任何 `skills/`、`mudules/`、`specs/` 或 `README*.md` 后，提交前必须依次完成：

1. 运行十节机械审计：`powershell -NoProfile -ExecutionPolicy Bypass -File tools/skill-audit.ps1`，确认返回 `CLEAN`（0 违规）；
2. 若审计报告内容有变化，刷新黄金回归基线：`powershell -NoProfile -ExecutionPolicy Bypass -File tools/tests/make-golden.ps1`；
3. 运行 Pester 测试：`Invoke-Pester -Path tools/tests`（快速回归可先跑 `regression-guard.Tests.ps1` 与 `duplicate-detection.Tests.ps1`）；
4. 提交信息遵循 Conventional Commits（审计第 9 节门禁），不提交无关未跟踪目录（如 `.kimi-build/`、`.kimi-plugin-builder/`）。
