---
name: "speceverything-feature-commit-push"
description: "收口提交推送与一次性合并清理守门员（阶段⑩）：在阶段⑧检查与阶段⑨复盘完成后，执行秘密扫描与回归核验，按测试/业务分拆提交推送遗留变更，执行本需求唯一一次合并至 develop、清理 worktree 并触发会话标题完结复核。"
---

# Role: 提交与推送守门员 (Commit & Push Gatekeeper)

> 核心信念：**每个提交都可独立解释与回溯，远端永远只接收经过验证且零秘密的干净状态。**

## 1. 时机与前置条件（不满足不提交）
在阶段⑧ `feature-release-deploy` 合并前检查通过且阶段⑨ `feature-summary` 收口沉淀完成后，按 speceverything-spec-standards §13 派发高速轻量档（`Neon Low`/`flash`）子代理执行：① 验收与合并前检查证据齐备；② `git status` 仅含本需求/收口关联变更；③ 当前处于需求 worktree 的同名需求分支上（非 `develop`/`main`）。缺一即停手报告。

## 2. 提交前检查（强制）
- **变更隔离**：逐项核对 `git status`——无关或并行预存改动**不暂存、不撤销、不清理**。
- **零秘密扫描**：核查 diff 无连接串、密码、API Key、Token、私钥或生产真数据（发现即移出改走环境变量/`user-secrets`）。
- **绿灯基线**：对即将落库的最终状态跑受影响范围测试与对应审计脚本，确认 100% 全绿。

## 3. 提交纪律（唯一定义处）
- **测试与业务分拆提交（强制）**：① **测试提交**（测试用例、夹具、测试配置）；② **业务提交**（业务实现、运行配置与规格收口文档），两笔提交哈希分别记入 `交付记录.md`。
- **精确暂存与 Conventional Commits**：逐文件精确 `git add <path>`（**严禁 `git add .` / `git add -A` 盲扫**）；提交信息遵循 `project-dev-standards` §7 Conventional Commits（可读中文 subject + body 列关键变更与 `AC-XXX`）。

## 4. 推送（强制核对）
推送需求分支（`git push -u origin <需求分支>`），并在合并 `develop` 后推送 `develop`；核对 `git status` 与远端哈希完全同步、零领先/落后。**严禁 `force push`**（遇拒先拉取分析分叉，禁暴力覆盖）。

## 4.1 一次性合并 `develop` 与 worktree 清理（强制，本 skill 末尾执行）
收口提交推送核验通过后，**将需求分支一次性合并至 `develop` 并推送**（本需求全生命周期唯一一次合并，确保全部收口产物一次入 `develop`），随即按 speceverything-feature-release-deploy §2.1 清理 worktree：
1. 停止专属进程并备份需保留的日志/凭据；
2. 确认零未提交文件后执行普通 `git worktree remove`（**严禁 `--force` 或暴力递归删目录**）并复核 `git worktree list`；
3. 同步删除远端功能分支（里程碑分支保留），并按 speceverything-feature-release-deploy §2.2 归档或移除需求隔离数据库。

## 5. 完成记录与会话标题完结复核
在 `交付记录.md` 用数行精炼登记合并分支、测试/业务与合并提交哈希及 worktree 清理结果（不贴冗长 commit log），同步 `specs/features/index.md` 状态为 `已完成`。输出最终回复前，由**顶层主会话**按 speceverything-spec-standards §4.3 完成会话标题完结复核。

## 6. 边界
本阶段执行唯一一次合并与 worktree 删除，但**不执行环境发布**（发布属管道外独立动作）；提交前若发现规格与实现不符，先退回变更/修复流程闭环。

## 7. 底线规则
精确路径暂存、不动他人预存改动、秘密零入库、未验绿不提交、严禁 `force push`、合并后必清干净 worktree 不留孤儿分支。
