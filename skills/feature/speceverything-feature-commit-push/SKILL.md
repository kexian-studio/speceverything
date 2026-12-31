---
name: "speceverything-feature-commit-push"
description: "提交与推送（feature 交付流程的最末环节，feature-summary 收口之后）。当复盘与沉淀完成后，把全流程遗留的未提交变更——规格修订、错题本、开发规范、skill 修订等文档，以及收口期间发现的代码修复——统一提交并推送，随后**一次性合并需求分支到 `develop`**（本需求唯一一次合并，⑧ 不做合并），清理 worktree，并由顶层主会话执行会话标题完结复核后，才可宣告该需求交付流程全部结束。禁止提交无关文件、禁止 force push、秘密不入库。"
---

# Role: 提交与推送守门员 (Commit & Push Gatekeeper)

> 本 skill 是 feature 交付流程的**最末环节**：在 speceverything-feature-summary 完成复盘、沉淀与会话延续评估之后，把全流程遗留的一切变更落库推送，之后才允许宣告该需求交付流程全部结束。核心信念：**提交是一次带检查点的交付——每个提交都可独立解释、可回溯，远端永远反映经过验证的状态。**

## 1. 时机与前置条件（不满足不提交）
- **触发时机**：feature-release-deploy 完成合并前检查（验收通过、对齐最新 `origin/develop`；⑧ 不做合并）、feature-summary 收口完成之后——遵循 speceverything-spec-standards §13 派发轻量 `flash` 收口提交子代理把全流程遗留的未提交变更（规格修订、错题本、开发规范、skill 修订及收口期间发现的代码修复）统一提交推送，随后执行需求分支到 `develop` 的一次性合并。
- **前置检查**：
  1. 开发与验收均已完成，证据齐备，合并前检查已通过（执行了发布的另须具备发布记录）。
  2. `git status` 列出的未提交变更与收口阶段产物对应，无预期外文件。
  3. 当前仍在需求 worktree 的需求分支上（worktree 清理在本 skill 末尾执行，模板见 speceverything-feature-release-deploy §2）。

任一缺失：不提交，向用户报告缺什么。

## 2. 提交前检查（强制）
- **变更清单核对**：`git status` 逐项核对——只允许出现当前需求关联文件；无关预存改动**不暂存、不撤销、不清理**，保持原样。
- **秘密扫描**：检查 diff 中不包含连接串、口令、密钥、token、真实生产数据；发现即移出并改用环境变量/secrets，不入库。
- **验证基线**：提交前基于即将提交的完整结果跑一遍受影响范围的测试，确认全绿——不提交未验证的状态。
- **worktree 身份**：确认当前在需求 worktree 的需求分支上（分支名 = worktree 目录名，模板见 speceverything-feature-release-deploy §2），不在 `develop`/`main` 上直接提交。

## 3. 提交纪律（唯一定义处）

- **业务代码与测试代码分开提交（强制）**：
  - 测试提交：测试用例、夹具、测试数据及测试专用配置。
  - 业务提交：业务实现及其运行配置。
  - 交付记录分别记录两个提交哈希。
- **仅暂存当前需求关联文件**，逐文件 `git add`，不用 `git add .` 兜底。
- **提交信息**：遵循项目开发规范（project-dev-standards §7 Conventional Commits）——type 按变更性质选择，subject 用一句可读的中文说明，body 列关键变更点与对应 AC 编号。
- 拆分提交不改变 RED / GREEN / REFACTOR 的完成顺序；两个提交的完整结果必须就是已验证通过的状态。

## 4. 推送（强制核对）
- worktree 未清理（默认时序）时推送需求分支：`git push -u origin <需求分支>`。
- 合并 `develop` 后推送 `develop` 并核对：远端 `develop` 最新提交包含本次合并提交。
- 推送后核对：`git status` 显示与远端同步、无领先/落后；远端分支存在且最新提交哈希与本地一致。
- **禁止 force push**；推送被拒时先拉取分析分叉原因，逐项解决后重新核对，不绕过。

## 4.1 一次性合并 `develop` 与 worktree 清理（强制，本 skill 末尾执行）

提交推送完成并核对通过后，**将需求分支最终状态一次性合并到 `develop` 并推送**——这是本需求唯一一次合并（⑧ 只做检查不合并，出处：用户指令 2026-12-01「一次合并」；一次合并在全部收口产物落库之后，develop 不缺任何产物——F001 试交付发现），然后按 speceverything-feature-release-deploy §2.1 的清理规则与检查清单删除该需求的 worktree。

1. 核对停止仅属于该 worktree 的进程，备份需保留的数据、凭据与日志。
2. 确认无未提交文件后，普通 `git worktree remove` 移除并核对 `git worktree list`。
3. 远端需求分支同步删除（里程碑分支不受影响）。
4. 需求数据库按 speceverything-feature-release-deploy §2.2 随清理归档或移除，结果记入交付记录。

清理受阻时记录阻塞并保留待办，禁止 `--force` 或递归删除绕过检查。

## 5. 完成记录（精炼）与会话标题完结复核

在需求目录 `交付记录.md` 用精简几行登记：合并分支、合并提交哈希（业务/测试拆分哈希）、推送与 worktree/分支清理确认。不重复粘贴长段 commit message。

全部落库与清理完成后、输出最终交付结束回复前，由顶层主会话按 speceverything-spec-standards §4.3 复核并完善当前会话标题，确认标题准确概括整场会话并包含本次涉及的 `F00X`/`CR-XXX`/`BUG-XXX` 编号。

## 6. 边界

- **worktree 清理规则与检查清单**定义于 speceverything-feature-release-deploy §2.1；**需求分支到 `develop` 的一次性合并与 worktree 删除由本 skill 执行**；本 skill 不做发布动作（发布为管道外独立动作）。
- 收口后发现的代码缺陷走 bugfix-workflow，修复后重新走本 skill 的检查与提交。
- 不修改需求内容：推送前若发现规格与实现不一致，先走变更/修复流程再回来提交。
- 本环节完成后，方可在最终响应中宣告"该需求交付流程全部结束"。

## 7. 底线规则

- 无关文件不进提交；预存改动不动。
- 秘密不入库——代码、配置、日志、提交信息都不行。
- 未验证的状态不提交；force push 禁止。
- 提交信息不写"修复一些问题"式空话，每条提交可独立解释。
