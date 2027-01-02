# SpecEverything V2.0

**English** | [中文](README.md)

A spec-driven AI collaboration workspace. Core philosophy: **every conclusion has verifiable evidence, and every delivery step is traceable and reproducible**.

## Key Features & Advantages

### 1. Single Owner per Stage — Stay on Track

A single feature spans ten stages (Requirements → Design → Tech Design → Task Planning → TDD → Code Review → Acceptance → Release → Retrospective → Commit & Push). Each stage has **only one lead skill**, which exclusively defines the deliverables and quality gates for that step. Cross-cutting disciplines (numbering / directory layout / naming) are owned by a single source of truth that wins on any conflict. Third-party workflow tools participate only under constraints (intermediate artifacts only; never replacing required deliverables) — **so AI never does the wrong thing in the wrong stage**.

### 2. Continuous Flow by Default — No Need to Keep Saying "Continue"

Transitions between stages have **no pacing gates** — once a skill finishes, it reports and proceeds immediately, reserving human involvement for moments that genuinely require judgment (design sign-off, acceptance verdict, architectural/plan-level rulings). A full end-to-end delivery requires only 3 human checkpoints instead of 10.

### 3. 10-Section Mechanical Gates — Every Rule Has a Falsifiable Check

| Check | What It Blocks |
|---|---|
| §1 Reference Integrity | Broken cross-skill references |
| §2 Template Existence | References to non-existent document templates |
| §3 Path Conventions | Singular `spec` (missing trailing `s` directory prefix) slipping in |
| §4 Budget Gate | Uncontrolled bloat in the SKILL library |
| §5 `mudules` Directory Tree | Missing required files in the tech best-practices library |
| §6 Duplicate Definition Check | The same normative sentence written in two files (drift waiting to happen) |
| §7 CJK Script Encoding | PowerShell 5.1 silently corrupting CJK string literals |
| §8 Index Status Enum | Status names outside the allowed set |
| §9 Commit Message Format | Non-Conventional Commits |
| §10 Agent Skills Compliance | Frontmatter fields / `name` / `description` violating the open standard |

Everything is deterministic — anyone re-running the audit gets the exact same result. **The audit itself is verified by mutation testing** (all 11 injected defects caught).

### 4. Ticket-Based Numbering — Collision-Free Parallel Sessions

IDs are not assigned by "checking a snapshot and taking max + 1" (race-prone), but by **claiming a number from a registry**: `git fetch` → register in `specs/编号登记册.md` → push immediately to `origin/develop` → a successful push grants ownership. Two sessions claiming at the same time? The second pusher bumps to the next available number — no conflicts, no overwrites.

### 5. One-Merge Model — No More Parallel Release Deadlocks

Each feature merges into `develop` exactly once (executed by ⑩ after closure commits are pushed; ⑧ only runs the pre-merge check). Releases are decoupled from the delivery flow as **out-of-pipeline standalone actions** — single-entry batch releases to the test environment (or a single-concurrency CI/CD queue), and safe promotion to the production environment from `main` only on demand, with target-environment confirmation, branch-consistency, and live-version pre-flight checks as guardrails — eliminating multi-session lock contention and orphaned Git lock files.

### 6. Provenance or Delete — No Aspirational Rules

Every rule must be backed by either a **real failure incident** (git ledger, mistake log, delivery trace) or a **falsifiable gate** (mechanical check, diagnostic probe). Any clause backed by neither is deleted — enforcement density is 64/64 = 100%, with zero pending items.

### 7. Agent Skills Open Standard — Plug-and-Play Across Tools

- 23 first-party skills live under the standard discovery path `.agents/skills/` (directory junctions pointing to the git source, so edits in the repo take effect globally right away)
- 11 third-party UI skill packages (`ibelick/ui-skills`, MIT) vendored into the repo and distributed on clone
- Any tool scanning the open standard (Claude Code / Codex / Cursor / OpenCode…) can discover and autonomously invoke them by description

### 8. Mistake Log with Teeth — The Same Issue Never Happens a Third Time

Every entry in the mistake log distills **verifiable preventive measures** (default rules, mechanical checks, audit gates), not just one-off incident notes. Already mechanized traps: the three PowerShell 5.1 encoding pitfalls (BOM / stderr / console decoding), volatile generated fields, and row/column list name shadowing — all caught by dedicated audit sections.

### 9. Token Economics — Always-On Cost & Runtime Context Both Controlled

- Registry layer (23 descriptions) + protocol layer + vendored catalog ≈ 4,800 tokens/turn always-on
- All skill bodies load on demand (progressive disclosure), with a maximum single-trigger cost of 4,539 tokens
- Runtime execution defaults to **Thin Coordinator Main Session + Batched 3-Tier Stage Subagents** (`speceverything-spec-standards` §13): the user stays in one main session (`< 80K` target, mandatory `/compact` at `250K`, no multi-feature chaining), while all subagent types (built-in `self`/`research`/`browser` and custom `define_subagent` such as `code-fixer`) must pass explicit tier models (never omit `Model` or fall back to `inherit`, target model announced before dispatch), enforce single-process isolation across heavy workflows (branch merge / core TDD / `>5`-module sweeps / browser verification never bundled; `150K` cross-process handoff), and apply dual turn/context circuit breakers — fast tier (explicit `Model="Gemini Neon (Low)"` / `--model gemini-4-neon --effort low` or `flash`) for read-only research, browser acceptance (`browser ≤ 50` steps / `180K`), stage ⑧ routine pre-merge checks, stage ⑩ commit/merge cleanup, copy/ledger updates, and light unit tests; workhorse tier (explicit `Model="Gemini Neon (Medium)"` / `--model gemini-4-neon --effort medium`) for routine ② prototype, routine ③ tech design, ④ task planning, ⑤ pure automated TDD coding (1–2 heavy / 2–3 standard Task batches capped at `≤ 60` turns / `250K` context, deferring full real-browser UI acceptance once to stage ⑦), ⑥ code review, ⑦ blackbox/blind-test orchestration (split by page/module at `40` turns / `200K`), ⑧ complex conflict/initial deploy, ⑨ retrospective, complex bugfixes, and custom `code-fixer`/cross-repo batch fixes (capped at `≤ 80` turns / `250K`); high-end tier is on-demand single-shot only (never default; no default `Carbon`/`high`/`xhigh`/`Opus`, reserved for major cross-base refactors, global architecture, hard debugging, and global security sign-off) — paired with exact path handoff, chunked large-file reads, quiet CLI build/test output, passive background wakeup, and cold-cache reload guards
- Estimation formula calibrated against empirical measurements: underestimate factor 1.298 (multiply estimates by ×1.3 for actuals)

### 10. Locatable Sessions — Name on Claim, Review on Close

Update the session title to `ID-Name-Date` immediately upon claiming an ID, keep it synced when the topic shifts, and **review and refine the session title before every session closes** (`speceverything-spec-standards` §4.3) so it accurately reflects the whole session's actual work and includes all involved feature (`F00X`), change request (`CR-XXX`), and bug (`BUG-XXX`) IDs (via native rename APIs such as Antigravity `UpdateConversation` or OpenCode `session.rename`, or by presenting the refined title explicitly when no rename API exists).

### How It Differs from Common AI Coding Workflows

| Common Workflow | SpecEverything |
|---|---|
| AI jumps straight to code and backfills docs later | Requirements AC → Design sign-off → Tech design → Code |
| Finishes coding and says "Done" | Deliverables persisted across all 10 stages, dual-track evidence (disk + chat display), per-AC acceptance evidence |
| Changes made ad hoc | Feature changes use `CR` IDs; spec deviations use `BUG` IDs — never mixed |
| Gates rely on willpower | 10-section mechanical audit + mutation self-test + 24 Pester tests, reproducible by anyone in one command |
| "I'll be careful next time" | Mistake log with verifiable preventive measures, mechanically enforced by audit gates |
| Requirements, plans, and code scattered everywhere | One spec directory per feature; IDs, statuses, and docs all tracked in the index |
| Human has to say "continue" at every step | Continuous flow by default; pauses only at irreplaceable human checkpoints |

#### 0→1 Projects: Spec-Driven vs. Ad-Hoc

The real difference isn't whether you *can* build something, but **whether the project spirals out of control by its 5th–10th feature**:

- **Without spec-driven development (Prompt-to-Code / Vibe Coding) = Fast start, slow later**: Prototyping in the first 1–2 days is blazingly fast, but across multiple sessions AI loses early architecture and domain boundaries — fixing A breaks B, interfaces drift, wheels get reinvented; hidden rework token costs pile up, and the human is forced to act as "walking context + full-time babysitter".
- **With spec-driven development (SpecEverything) = Slower start, fast later**: Upfront investment is higher (product overview, tech stack, architecture, and ACs), but every new session restores full context in seconds from `specs/` on disk, marginal complexity stays flat, rework stays low, and the human moves up from "watching code details" to "product and architecture decision-maker".

| Dimension | Without Spec-Driven | With Spec-Driven |
|---|---|---|
| **Requirement Clarity** | Scattered across chat history; AI guesses edge cases, leading to post-build rework | Write ACs first (GWT + edge/error cases) to surface ambiguity before coding |
| **Architectural Consistency** | Every new session improvises, tending toward a patchwork codebase | Global `架构.md` + `技术栈.md` + upfront tech design constraints |
| **Cross-Session / Team Handoff** | Switching windows or people causes amnesia; context must be re-fed repeatedly | `specs/` + `features/index.md` act as persistent memory — resume anytime |
| **Token Ledger** | Cheap per prompt, expensive in mid/late-stage churn and rewrites | Explicit upfront doc cost in exchange for low rework and predictable long-term cost |

#### Applicability & Recommended Pace

- **Great fit for full spec-driven flow**: Long-lived products, complex core domains, multi-session / multi-person parallel work, and projects requiring regression safety and traceability.
- **Not a fit for heavy spec-driven flow**: One-off scripts or half-day throwaway MVPs / Demos (running all 10 stages before validating direction is over-investment).
- **Recommended 0→1 pace**: Use lightweight prototyping during the **0→0.1 exploration phase** to validate direction; once committed to long-term evolution, switch to spec-driven at **0.1→1** to lock down architecture, index, and ACs.

## Directory Structure

> The tree below shows the **full post-execution state**: under `specs/` and `docs/`, all documents other than `PROJECT-CONTEXT.md` and `GUARDRAILS.md` are generated by stage skills during actual delivery. The first feature **F001 (Audit Mutation Testing) completed end-to-end delivery on 2026-11-27** (evidence: `specs/features/F001-审计变异测试-20261127/交付记录.md`); remaining sample paths in the tree illustrate the structure populated as subsequent features are delivered.

```text
SpecEverything/
│
├── README.md                        # Chinese overview
├── README.en.md                     # This file: English workspace overview
│
├── specs/                           # Spec system (single source of truth)
│  ├── PROJECT-CONTEXT.md           #   Mandatory project context protocol (required reading for every skill)
│  ├── GUARDRAILS.md                #   Boundary guardrails: stage interception rules & scripts
│  ├── 产品概述.md                  #   Product vision / users / scenarios (project stage output)
│  ├── 技术栈.md                    #   Tech stack selection decisions
│  ├── 项目结构.md                  #   Module boundaries & dependency directions
│  ├── 开发路线图.md                #   Development sequence & milestones
│  ├── 开发规范.md                  #   Coding standards + AI collaboration protocol (§3 includes mistake log)
│  ├── 错题本.md                    #   Defect log: symptom / root cause / fix / verifiable prevention
│  ├── design/
│  │  ├── 架构.md                  #   Global architecture diagram (Archify: module roles + dependencies, spec-standards §9)
│  │  ├── 代码路径.md              #   Full symbol-level code path ledger (feature-summary §4.5)
│  │  ├── 终端与分辨率基线.md      #   Cross-platform × multi-resolution tiered baseline (spec-standards §10)
│  │  ├── 盲测用例总表.md          #   Project-wide up-to-date blind test master table (feature-blackbox-test §10)
│  │  └── 安装部署与发布说明/      #   Cold-start install, deploy & test/prod release runbook dir (index + per-OS & per-client docs, spec-standards §12)
│  └── features/
│      ├── index.md                 #   Feature index: ID / Name / Status (Planning → … → Done)
│      ├── F001-某功能-20261120/  #   One directory per feature (monotonic, non-reused IDs)
│      │  ├── 需求说明.md          #     Main spec: AC-XXX (GWT, 3 scenario categories)
│      │  ├── UI设计图/            #     Hi-fi prototype + region annotation map (feature-hifi-design)
│      │  ├── 技术方案.md          #     Approach + architecture + data flow + API/DB (tech-design)
│      │  ├── 任务规划.md          #     Task-XX vertical slices + verification + reflection blocks
│      │  ├── 变更任务_CR-001-XX.md#     Change request record (feature-evolution)
│      │  ├── 编码复核.md          #     3-dimension code review conclusions (feature-code-review)
│      │  ├── 测试用例.md          #     Step-by-step AC test cases (blackbox-test)
│      │  ├── 盲测用例.md          #     Feature-level isolated blind test cases, synced to master table (feature-blackbox-test §10)
│      │  ├── 验收截图/            #     F001-AC003-移动端选中状态.png (blackbox-test)
│      │  ├── 过程复盘.md          #     Efficiency loss analysis + closed-loop improvements (feature-summary)
│      │  ├── F001_实现阶段_完成报告.md #     Phase completion report (feature-implementation)
│      │  ├── 交接-YYYYMMDD-F001.md #     Optional handoff doc (only when continuing an unfinished feature across sessions)
│      │  └── 交付记录.md          #     Commit hashes / release log / seed data evaluation
│      └── F002-…
│
├── docs/
│  └── 初始化记录.md                #   Project initialization record (project-initialization)
│
├── skills/                          # Skill library (see Skills Overview below)
│  ├── standard/
│  │  └── speceverything-spec-standards/          #   Single source of truth for spec creation standards
│  │      └── SKILL.md
│  ├── speceverything-bugfix-workflow/
│  │  ├── SKILL.md                 #   Bugfix: root-cause decision order, minimal diff, no silent fallbacks
│  │  └── assets/
│  │      └── bugfix-report-template.md
│  ├── feature/                     #   Feature-level: stage executors across a feature's lifecycle
│  │  ├── speceverything-feature-requirements-clarification/  # ① Requirements dialogue & ACs
│  │  ├── speceverything-feature-hifi-design/                 # ② Hi-fi UI design (prototype + annotation map)
│  │  ├── speceverything-feature-tech-design/                 # ③ Tech design (3 core elements + global arch sync)
│  │  ├── speceverything-feature-task-planning/               # ④ Task breakdown (vertical slices)
│  │  ├── speceverything-feature-implementation/              # ⑤ TDD implementation (7-question reflection block)
│  │  ├── speceverything-feature-code-review/                 # ⑥ Code review (over-engineering / arch / standards)
│  │  ├── speceverything-feature-blackbox-test/               # ⑦ Real-user simulation acceptance (dual-track evidence)
│  │  ├── speceverything-feature-release-deploy/              # ⑧ Pre-merge check + release (single source for worktree model)
│  │  ├── speceverything-feature-summary/                     # ⑨ Retrospective & closure (2 templates included)
│  │  ├── speceverything-feature-commit-push/                 # ⑩ Commit & push (final stage)
│  │  └── speceverything-feature-evolution/                   # Change request workflow (CR-XXX)
│  └── project/                     #   Project-level: bootstrap & technical governance
│      ├── speceverything-project-requirements-clarification/  # Project kickoff requirements clarification
│      ├── speceverything-project-product-overview/            # Product overview
│      ├── speceverything-project-tech-stack/                  # Tech stack selection
│      ├── speceverything-project-structure/                   # Directory structure (also establishes global arch)
│      ├── speceverything-project-roadmap-planning/            # Development roadmap
│      ├── speceverything-project-dev-standards/               # Dev standards (AI collaboration protocol)
│      └── speceverything-project-initialization/              # Project initialization executor
│
├── mudules/                         # Tech best-practices library (see mudules/README.md)
│  └── <tech>-usage/                #   SKILL.md + references/ (must include *directory-tree*.md)
│      └── references/
│
└── tools/                           # Mechanical gates & reusable assets: skill-audit.ps1 (10-section audit) · skill-mutate.ps1 (mutation self-test) · tests/ (24 tests + golden anchors) · measure-tokens.py (token calibration) · ledgers & audit evidence; run audit before committing skill changes
└── .agents/                         # Dual-layer skills/: 23 local directory junctions pointing to repo sources (not committed) + 28 vendored third-party skill packages (11 UI + 17 MiniMax tech-stack packages, **committed**, provenance/SHA/license in .agents/skills/VENDORED.md, distributed on clone to all standard-compliant tools; architecture/PR visualization tools `archify` / `archify-pr` are installed globally rather than vendored); worktrees/ = temporary agent workspaces (gitignored)
```

## Delivery Workflow (Full Feature Lifecycle)

```text
① Requirements → ② Hi-Fi UI Design → ③ Tech Design → ④ Task Planning → ⑤ Implementation (TDD) → ⑥ Code Review → ⑦ Black-Box Acceptance
→ ⑧ Pre-merge check (acceptance passed, aligned with origin/develop — no merge; releases are out-of-pipeline standalone actions, not part of the flow)
→ ⑨ Retrospective & Closure (seed data evaluation → process retrospective → knowledge capture → session continuity assessment)
→ ⑩ Commit & Push (commit remaining changes, push, single merge into develop, clean up worktree)
```

Each stage is executed by one feature skill; cross-cutting disciplines (spec directory & index, worktree model, acceptance evidence, closure gates, stage subagent isolation) are owned by their respective single-source-of-truth skills. At runtime, orchestration follows the **Thin Coordinator Main Session** model (`speceverything-spec-standards` §13): the top-level session handles requirement decisions, renders design/acceptance images directly for the user, and dispatches isolated stage subagents so intermediate context resets automatically between stages without switching chat windows or manual `/compact`.

Upon completing a stage, the skill reports the next stage (ID + name) and **proceeds directly** — gates block **scope jumps** (doing the wrong thing in the wrong stage), not **pacing** (waiting for a nudge at every step). The user can say "stop" at any time to pause.

**Continuous flow by default.** The workflow pauses for human confirmation only at these irreplaceable checkpoints:
- ② **Design Sign-off** — user approval required before entering tech design (`hifi-design` gate)
- ⑤ **Pre-Development Parallel Conflict Assessment (High Conflict)** — pauses when substantial code overlap is detected with other in-progress features, waiting until they finish and merge before pulling latest code to start (low/no conflict proceeds normally and resolves at merge; see `speceverything-feature-implementation`)
- ⑦ **Acceptance Verdict** — user confirmation required before merging (`blackbox-test` gate)
- **C2 plan-level issues / C3 spec-behavior mismatches** found during review — requires user routing decision
- **Multiple viable options with trade-offs** affecting core behavior in ③④⑥ — state recommendation and continue; pause only if the user objects
- The user explicitly says "stop"

All other stage transitions have **no pacing gates** — once a skill finishes, it reports and moves forward, keeping human attention on decisions that truly matter.

**Design Principle (Three-Layer Ownership)**: Each development stage is **led** by one dedicated skill — the sole executor and deliverable owner for that step; cross-cutting disciplines are held by their single-source-of-truth skill (see table below; it wins on conflict); third-party tools (such as vendored `ui-skills` or globally installed `archify` / `archify-pr`) participate under the constraints of their owning first-party skills (see `hifi-design` deliverables and `spec-standards` §9 diagram asset standard) and never alter stage ownership, mandatory deliverables, or sign-off gates.

**Routing for Non-UI Features**: Stage ② (`hifi-design`) is gated by its registry description ("when requirements involve UI, screens, pages, interactions, prototypes, or mockups") — pure CLI/backend features skip ②, log the skip rationale in the session, and verify the routing basis during ⑨ Retrospective (origin: discovered during F001 pilot delivery where the linear README flow lacked a skip path).

## Skills Overview

### Feature-Level (`skills/feature/`)

| Skill | Responsibility | Key Clauses |
|---|---|---|
| `speceverything-feature-requirements-clarification` | Requirements dialogue & AC authoring | Numbered ACs + Given-When-Then; clarifies scale expectations and core business boundary rules (interruption/settlement/locking when applicable); spec dir `specs/features/XXX-Name-YYYYMMDD/` & `index.md` status; ID mentions must include "ID + Name". |
| `speceverything-feature-hifi-design` | Hi-fi UI design | Design precedes tech design; inspects peer-level design styles first before setting UI delivery direction to keep overall style consistent (§2.6); enforces layout stability (anti-layout-shift, §2.3), composite interaction states & context-reset contracts (pointer+keyboard sync, entity-switch state reset, shortcut gate parity, reveal/edit lock exclusivity, §2.8), complete standalone mockups for every finished draft, candidate, recommended, and hybrid UI option—never asking users to mentally imagine A+B combinations (§2.4 / §3), left-to-right, top-to-bottom design and operation flow with clear visual primacy so secondary elements never overshadow core content or primary CTAs (§2.5), alternating horizontal/vertical hierarchy layout for navigation and information levels (§2.7), and native-idiomatic UI/prompt copy free of translationese or bureaucratic/engineering jargon while preserving standard domain terminology (§2.9); interactive prototype & region annotation map rendered directly in chat; requires user sign-off to proceed. |
| `speceverything-feature-tech-design` | Tech design (approach / architecture / data flow) | Every AC mapped (`→ AC-XXX` traceability); enforces scope-appropriate gates for architecture anti-entropy (acyclic DAG, anti-God-file, registry convergence & legacy retirement), data lifecycle & bounded capacity, zero-trust & state-machine integrity, async/concurrency/poison-pill resilience, and AI-generated content & prompt native-language/anti-tampering contracts (§1–§5 / §4.2). |
| `speceverything-feature-task-planning` | Task breakdown | Vertical slices; every AC traced to at least one task. |
| `speceverything-feature-implementation` | TDD implementation | Pre-development parallel conflict assessment (pause on high conflict until merged & pull latest; proceed on low conflict and resolve at merge); no production code without a failing test; per-task self-check; separate business/test commits; never overturn tech design. |
| `speceverything-feature-code-review` | Code review (quality gate before black-box acceptance) | Gate 1 mechanical checks (acyclic deps, large-file cap, non-dev bypasses, lockfiles) + Gate 2 clean-context review across 3 dimensions: over-engineering audit (exempting required tech-design engineering baselines) / architecture, security & capacity realization / standards compliance; C1 fix inline, C2 return to tech design, C3 route to `bugfix-workflow`; blocks acceptance until passed. |
| `speceverything-feature-blackbox-test` | Real-user simulation acceptance (scenario routing, on-demand blind test & master table) | Exercise real entry points across all target platforms (routing across 5 acceptance modes by S1–S7 scenario: Chrome DevTools CLI/MCP, built-in browser, repo inspection scripts, direct HTTP/CLI/DB, and native entry points; Tier 1 full unmocked cross-module flows + Tier 2 boundary checks); dual-track screenshots mandatory; routine features/UI CRs complete in a single AC acceptance pass, triggering isolated blind tests only for brand-new core flows, global navigation overhauls, or pre-release full-site sweeps while keeping the blind test master table up to date. |
| `speceverything-feature-evolution` | Requirement changes | Changes follow `CR` numbering; behavior deviating from spec goes to `bugfix-workflow` — never conflated. |
| `speceverything-feature-release-deploy` | Worktree branch model + pre-merge check & release | One worktree per feature (incl. cleanup & per-feature DB isolation, single source of truth); one-merge model: ⑧ runs pre-merge check only, ⑩ merges into `develop` exactly once; test-env batch releases and safe test-to-prod promotion (from `main` only, §2.5) are out-of-pipeline standalone actions requiring target-env confirmation, lockfile/packaging/runtime-config assertions, and runbook checks; release log required before declaring done. |
| `speceverything-feature-commit-push` | Commit & push (final stage after retrospective) | Diff audit + secret scan; separate business/test commits (single source of truth); **single merge into `develop`** after closure commits before removing worktree; verify remote after push and run final session title review before declaring delivery complete. |
| `speceverything-feature-summary` | Retrospective & knowledge capture (closure) | Seed data evaluation → process retrospective → knowledge capture (opportunistically compress touched docs losslessly without compressing for its own sake, §4.4; run lightweight system-health signal checks for periodic governance & prioritize clearing same-domain P0 base defects, §4.9) → session continuity assessment (no handoff doc once fully closed); all 4 steps required before marking delivery complete. |

### Project-Level (`skills/project/`)

| Skill | Responsibility |
|---|---|
| `speceverything-project-requirements-clarification` | Project kickoff requirements clarification |
| `speceverything-project-product-overview` | Product overview document |
| `speceverything-project-tech-stack` | Tech stack selection |
| `speceverything-project-structure` | Directory structure design |
| `speceverything-project-roadmap-planning` | Development roadmap |
| `speceverything-project-dev-standards` | Dev standards (incl. AI collaboration protocol & mistake log) |
| `speceverything-project-initialization` | Project initialization executor |

### Others

- **`speceverything-spec-standards`**: Single source of truth for spec creation standards — spec directory `specs/features/XXX-Name-YYYYMMDD/`, stage document naming, `index.md` statuses, numbering system, session title & end-of-session review rules, ID communication rules, and stage subagent orchestration.
- **`speceverything-bugfix-workflow`**: Root-cause decision order, minimal diff, same-pattern codebase sweep (preventing "fix A, leave B", §2.1 / §3), no silent fallbacks without a root cause (log as "Pending Investigation" in the mistake log).

## Single Source of Truth for Cross-Cutting Disciplines

| Discipline | Defined In |
|---|---|
| Spec directory structure & stage document naming | `speceverything-spec-standards` §1–§2 |
| Index statuses, numbering system, ID communication rules & L0–L3 risk-tiered routing | `speceverything-spec-standards` §3–§6 / §6.1 |
| Session title rules & end-of-session review (name on claim, sync on shift, review whole session & include `F00X`/`CR-XXX`/`BUG-XXX` IDs on close) | `speceverything-spec-standards` §4.3 |
| AC quality standards (IDs / GWT / 3 scenario categories) | `speceverything-feature-requirements-clarification` |
| UI layout stability (anti-layout-shift: non-shifting alerts, variable-length text bounds, reserved placeholders) | `speceverything-feature-hifi-design` §2.3 |
| Complete UI draft delivery & multi-option decisions (deliver complete standalone mockups for every candidate, recommended, and hybrid option; no text-only descriptions or giving A/B while asking users to imagine an A+B combination) | `speceverything-feature-hifi-design` §2.4 / §3 |
| UI design, operation flow & visual primacy (left-to-right, top-to-bottom reading/action flow; clear primary vs. secondary weight so auxiliary elements never overshadow core content or the primary CTA) | `speceverything-feature-hifi-design` §2.5 |
| UI overall style consistency (inspect peer-level pages/modules first before setting UI delivery direction) | `speceverything-feature-hifi-design` §2.6 |
| UI hierarchy design (alternating horizontal/vertical axes across adjacent navigation and information levels; same-axis stacking forbidden by default) | `speceverything-feature-hifi-design` §2.7 |
| UI composite interaction states & context reset (pointer+keyboard sync, entity-switch state reset, shortcut gate parity, reveal/edit lock exclusivity) | `speceverything-feature-hifi-design` §2.8 |
| UI & prompt copy native-language expression (idiomatic phrasing, zero translationese or bureaucratic/internal jargon, standard domain terminology preserved without infantilized nicknames, idiomatic localization) | `speceverything-feature-hifi-design` §2.9 |
| Architecture anti-entropy, data lifecycle & bounded capacity, zero-trust security, concurrency resilience & 5-plane orthogonal edge-case pre-check | `speceverything-feature-tech-design` §1–§5 / §4.1 |
| AI-generated content & prompt native-language contract (anti-metalanguage contagion, standard terminology & define-before-metaphor rule, pure-function anti-tampering guard & zero-charge silent background polish) | `speceverything-feature-tech-design` §4.2 |
| Worktree branch model & naming | `speceverything-feature-release-deploy` §2 |
| Phase completion & handoff docs (inside feature spec dir) | `speceverything-spec-standards` §2 |
| Worktree lifecycle & per-feature database isolation | `speceverything-feature-release-deploy` §2.1 / §2.2 |
| Pre-development parallel conflict assessment, TDD iron law, regression scope & task reflection blocks | `speceverything-feature-implementation` |
| Code review 3 dimensions & disposition routing (C1/C2/C3) | `speceverything-feature-code-review` |
| Commit discipline (separate business/test commits) & push verification | `speceverything-feature-commit-push` §3–§5 |
| Scenario-based testing & acceptance routing (5 modes × S1–S7 routing & fallback chains) | `speceverything-feature-blackbox-test` §2 |
| Acceptance evidence discipline (dual-track: disk + chat display) | `speceverything-feature-blackbox-test` §6 |
| Information-isolated blind testing mode (triggers / isolation / gating) | `speceverything-feature-blackbox-test` §10 |
| Seed data evaluation, retrospective, session continuity assessment & closure gates | `speceverything-feature-summary` |
| Document refactoring & opportunistic lossless compression (no compression for its own sake) | `speceverything-feature-summary` §4.4 / §4.7 |
| System health signals, periodic governance triggers & same-domain P0 base-defect clearance priority gate | `speceverything-feature-summary` §4.9 |
| Mistake log entry format | `speceverything-feature-summary` §7 |
| Stage boundaries & scope-jump interception | `specs/GUARDRAILS.md` + each skill's boundary declaration |
| Global architecture asset (`specs/design/架构.md`) & sync duty | `speceverything-spec-standards` §9 + `speceverything-feature-tech-design` global arch sync clause |
| Platform & resolution baseline asset (all-platform Tier 1/Tier 2 matrix) | `speceverything-spec-standards` §10 |
| Iteration staleness & authority hierarchy (legacy spec back-tagging & verification) | `speceverything-spec-standards` §11 + `specs/PROJECT-CONTEXT.md` |
| Install, deploy & release runbook asset (dir: index + per-OS & per-client docs) | `speceverything-spec-standards` §12 + `speceverything-feature-release-deploy` §1 / §2.5 |
| Stage subagent dispatch & context isolation (Thin Coordinator Main Session) | `speceverything-spec-standards` §13 |
| Mandatory project context reading | `specs/PROJECT-CONTEXT.md` |
| Tech best-practices lookup (`mudules/*-usage`, fallback to official docs) | `speceverything-feature-tech-design` preconditions · tech practices lookup |
| 3–5 year data & cache longevity gates (ordered PKs, externalized large blobs, retention/cleanup, cache destructibility & steady-state memory, runtime param alignment) | `speceverything-feature-tech-design` data model & capacity design |

## Key Conventions

- **ID Communication**: Always include the name alongside any `F00X` / `CR-XXX` / `BUG-XXX` / `Task-XX` / `AC-XXX` reference.
- **Ticket-Based Numbering & Session Title Review**: Picking an ID = claiming it — add a row to `specs/编号登记册.md` and **immediately commit and push** to `origin/develop`; a successful push grants ownership. Always `git fetch` first and treat the registry as authoritative (`speceverything-spec-standards` §4.2). Update the session title upon claiming and **review and refine it before every session ends** to match the full session and include any `F00X`/`CR-XXX`/`BUG-XXX` IDs (`speceverything-spec-standards` §4.3).
- **Continuous Flow by Default**: No pacing gates between stages — skills report and proceed upon completion; pause only at ② design sign-off, ⑤ pre-development high-conflict pause, ⑦ acceptance verdict, C2/C3 routing points, or when the user says "stop".
- **Pre-Development Parallel Conflict Assessment**: Before coding, inspect other in-progress features (active worktrees / unmerged branches) for code overlap — pause on high conflict until they finish and merge, then pull latest code before starting; on low/no conflict, proceed normally and resolve at merge (see `speceverything-feature-implementation`).
- **One-Merge Model & Release Guardrails**: Each feature merges into `develop` exactly once (executed by ⑩ after closure commits); releases are out-of-pipeline standalone actions — test-env batch releases via single entry or a CI queue, production only from `main` via safe test-to-prod promotion on demand (`speceverything-feature-release-deploy` §2.5); target-env confirmation, branch-consistency, and live-version pre-flight checks instead of Git lock files (`speceverything-feature-release-deploy` §2.3).
- **Dual-Track Evidence**: Acceptance screenshots must both be saved to `验收截图/` in the spec directory and rendered immediately in the chat for the user to inspect.
- **Closure Gate**: Never declare "delivery fully complete" until seed data evaluation, retrospective, knowledge capture, and session continuity assessment are finished; force-delete workarounds are prohibited.
- **Mistake Log**: `specs/错题本.md` is maintained as a concise two-column table grouped by topic (`Scenario / Pitfall | Fix / Guardrail`, `≤ 12 KB`); entries already codified into automated tests/scripts or `开发规范.md` are deleted immediately (`speceverything-feature-summary` §7).
- **Scope Discipline & L0–L3 Risk-Tiered Routing**: Changes are deterministically routed by diff fingerprint across `L0` (static copy/docs), `L1` (`≤3` non-UI source files), `L2` (standard feature / UI), and `L3` (migrations, billing, auth, containers, shared contracts) (`speceverything-spec-standards` §6.1); out-of-pipeline single-shot tasks finish only what was asked (`specs/GUARDRAILS.md`, Section 1.1).
- **Iteration Staleness & Authority Hierarchy**: On conflict, truth follows `current code + specs/design/ global assets > in-progress feature/CR > archived specs/features/`; live documents delete or rewrite stale sections in place without `deprecated` markers, and archived feature directories are never back-tagged (`speceverything-spec-standards` §11).
