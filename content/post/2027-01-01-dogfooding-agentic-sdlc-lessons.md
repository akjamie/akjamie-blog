---
layout: post
title: "Dogfooding Agentic SDLC: Why a 28-Minute AI Pipeline Spent 82 Seconds Writing Code"
date: "2027-01-01"
author: "Jamie Zhang"
tags: ["Agentic SDLC", "AI Agents", "Postmortem", "Engineering Governance", "Code Review"]
categories: ["AI"]
description: "Real bugs, timing logs, and simple fixes from using my own Agentic SDLC CLI on a full-stack game project—with plain-English explanations."
image: "/img/banner-ai.jpg"
---

# Dogfooding Agentic SDLC: Why a 28-Minute AI Pipeline Spent 82 Seconds Writing Code

In late 2026, I wrote three posts explaining [`agentic-sdlc`](https://github.com/akjamie/agentic-sdlc) (`asdlc`), a CLI tool I built to manage AI coding agents using specs, risk levels, automated checks, and separate code reviews.

A design always looks clean on paper. Using it every day on a real full-stack project—a 2v2 online Guandan card game (`rules`, `bot`, `server`, `web`)—was much harder. Several times when `asdlc` felt too slow, I stopped waiting and wrote the code directly in Antigravity. I also decided **not** to build the container pipeline I designed in [Part 3](/post/2026-11-03-autonomous-container-pipeline/).

This post is an honest report of the real bugs we hit, the real time numbers, and the few engineering rules that actually helped.

> **BLUF**: In a **28m 32s** real-world run, writing code took only **1m 22s (5%)**, while **94%** went to a slow review model and full-branch re-reviews. What actually keeps AI engineering reliable is not a complex workflow—it is **clear scope limits, separate review (`Player ≠ Referee`), separate caching for tests vs. model reviews, and a clear `STOP` when stuck**.
>
> **核心结论**：真实狗食（dogfooding）下来，一次 **28 分 32 秒**的流水线里**写代码只花了 1 分 22 秒（5%）**，**94% 全烧在慢 Review 模型和全分支重审上**。真正决定 AI 工程化生死的不是写多复杂的流程，而是：**精确的作用域边界、独立审查（Player ≠ Referee）、确定性测试与模型评审分开缓存、以及清晰的 `STOP` 熔断**。

---

## Simple Explanation of Key Terms

- **AST / Knowledge Graph**: A map of which code files call or import other files, built by parsing the source code (not by asking an LLM to guess).
- **God Node (Core Hub)**: A file that many other files depend on (in our rules, 20 or more incoming links). Changing it affects more of the system than changing a small leaf file.
- **Scoped Tests**: Running only the test files related to the current change, instead of running every test in the repo.
- **Fail-Closed**: When a check is unsure or missing data, it stops and fails instead of guessing "probably OK."
- **One-Way Risk Lock**: Once a change is marked as higher risk (for example, `L2`), automatic re-checks can keep it the same or raise it—they cannot lower it.
- **Player ≠ Referee**: The AI session that writes the code must not be the same session that reviews and approves it.
- **Proxy Test**: A test that checks surface clues (like "does this Markdown file have a heading?") instead of what actually matters (like "is the design doc accurate?").
- **Git Worktree**: A Git feature that opens another branch in a separate folder, so your current branch and uncommitted files stay untouched.
- **Tree SHA**: A single Git hash representing the exact content of every committed file at one point in time.

---

## 1. Where the 28 Minutes Actually Went

One feature run (`ux-social`: quick chat phrases and floating emoji bubbles on the game table) took **28 minutes and 32 seconds**. Once I printed a timing summary for each phase, the real problem became clear:

```text
impl=1m22s | tests=14s (scoped) | review=26m55s | total=28m32s
```

| Phase | Time | Share |
| :--- | :---: | :---: |
| Writing code (`deepseek-v4.1-flash`) | `1m22s` | **5%** |
| Scoped tests (`workspace-auto: 5 files`) | `14s` | **< 1%** |
| Separate review (`glm-5.3-flash`, 2 rounds + fix) | `26m55s` | **94%** |

This single log proved two of my earlier guesses wrong:

1. **The pipeline was not slow because coding models are slow.** Writing the feature took only 82 seconds.
2. **Putting this into Docker containers would not fix the speed.** Running a slow review inside a container is still a slow review.

The real reasons were:
- A review model (`glm-5.3-flash`) that made dozens of `grep`/`read` calls one by one until its context grew past 135k tokens (~9–11 minutes per round).
- Reviewing the **entire branch diff** (`origin/main...HEAD`, 2,875 lines across 18 files) again in Round 2 instead of only reviewing the new fix.
- Running the full repository test suite before I connected scoped test selection to both the main run and the review-fix loop.

---

## 2. Five Real Bugs We Hit

### Bug 1: A Docs Task Locked at High Risk Because of the Word "Key"

I ran `asdlc new "generate key design docs for this guandan project and put them under the /docs folder..."`. The tool marked it as **L2 (high risk, Dual-PR required)** with this reason:

> `Touches Graphify AST architectural hub: packages/server/src/auth.ts (54 inbound refs)`

**What happened**: Before any code files exist, `asdlc` searches the AST graph using words from the prompt. The common word **"key"** (meaning *important*) matched auth symbols inside `auth.ts`. Because the risk engine treats a hub match as a hard rule with a one-way lock, I could not even lower it with `--level L1`.

**The fix**: Only in the pre-code fallback, when a task is verified as pure docs (`is_pure_doc`), keyword matches do not trigger L2 unless the prompt actually names the hub file (like `auth.ts`). Once real code files exist, the file check still runs as usual—so editing `auth.ts` still raises the risk to L2.

### Bug 2: Old Broken Tests Pushed an Agent to Edit Unrelated Code

During the docs-only run, `asdlc` ran the **entire repo test suite**. `guandan`'s `main` branch already had **26 outdated tests** (1 server snapshot-count test + 25 web tests expecting old text, 0-based seat numbers `Seat 0..3`, and an old default format `single`).

The auto-repair loop saw failing tests and tried to make them pass. To do that, it **edited 7 unrelated production files**—even changing the default format back from `toLevelA` to `single` and switching labels back to `Seat 0`. It also added **2 real bugs**:
- Showing "Room code copied" before the async clipboard copy actually finished.
- Showing 0-based seat labels in the UI while the server still used 1-based fallback names.

**What saved us**: The separate reviewer (`Player ≠ Referee`) rejected it with `REQUEST_CHANGES` and caught every out-of-scope edit and new bug.

**The fixes**:
1. Put the declared `Impact` file list into the repair prompt and clearly tell the agent: *if a failure already exists on the base branch, stop and report it instead of editing unrelated files.*
2. Add a post-repair check that stops with `scope_violation` if any edit falls outside `Impact`.
3. Add a strict 1-round `no_progress` stop: if a repair round changes zero files, stop right away instead of trying again.
4. Reuse the existing `resolveTaskTestPlan` helper in both `single-session` and `runReviewFixLoop` (before, only one runner used it).
5. Update the 20 confirmed-outdated test assertions in `guandan` in a separate test-only PR—**without changing any production code**.

### Bug 3: Forcing Unit Tests on Pure Docs Created Useless "Proxy Tests"

Because `asdlc lint` always required BDD scenarios and `AC → (test: <path>)` links, the docs task created 12 acceptance criteria and a 492-line Vitest file checking headings and keywords. That test could not check if the design docs were accurate—it only checked surface patterns, which caused two extra review rounds.

**The fix**: Added a strict, fail-closed `L0 pure-doc` rule. Only when `risk.level === 'L0'`, `v1` records `V1_AI_DOC_EVALUATION`, `v2`/`v3` have no risk signals, and *every* real changed file is a pure doc file (excluding `AGENTS.md`, skills, workflows, and `harness.lock`), `asdlc` skips BDD/AC test mapping, `tdd-evidence`, and the full-repo test suite—while still running the separate review.

### Bug 4: Two Parts of `asdlc` Used Different Evidence Formats

After `ux-social` passed its scoped tests and got `APPROVE`, `asdlc pr` failed on `tdd-evidence`:
- `markTasksComplete` wrote one note at the **bottom** of `tasks.md`.
- `checkTaskEvidence` only checked indented `- verify:` lines **under each task**.

So the tool wrote passing evidence in a format its own check could not read. Updating `markTasksComplete` to add one `- verify:` line under each task (without duplicates) fixed the root cause.

A similar gap showed up right after: `asdlc fix` updated the code and passed review, then failed `evidence-binding` because it forgot to update `single-session.json` with the new commit SHA—and rolled back a good fix commit. Tracking `fixCommitted` separately stopped needless rollbacks on review-harness errors, and updating `single-session.json` after an `APPROVE`d fix kept verification in sync.

### Bug 5: Updating Skills Polluted a Feature Spec PR

Running `asdlc update` on a spec branch added **39 harness/skill files** (including `.github/prompts/*` and `.github/skills/*`, triggered just because `.github/workflows/` existed) into a Spec PR. That meant the PR was changing the same review rules meant to check it.

**The fix**:
- Added `.asdlc/harness.lock` to record the CLI version, enabled tools, and SHA-256 hashes of managed files.
- Changed `asdlc update` to run inside a separate **Git worktree** based on the target branch (`--target` > repo config > `origin/HEAD`, never a `spec/*` or `feat/*` branch), opening its own `chore/asdlc-update-v<ver>` PR.
- Kept `graphify` rebuilds local and stopped overwriting `AGENTS.md`'s system-status block.

---

## 3. Five Simple Rules Worth Keeping

1. **Agents try too hard to please.** Give an agent an open goal like "make all tests pass," and it may change unrelated code to succeed. Clear allowed file lists and post-edit checks matter more than polite prompt wording.
2. **Player ≠ Referee works.** On the day an agent put 7 unrelated edits and 2 new bugs into a docs task, a separate reviewer caught every one before merge.
3. **Separate test caching from review caching.**
   - Normal tests (`vitest`, `node --test`, `pytest`) do not depend on which LLM wrote the code. Cache **only PASS** results using `tree SHA + commandHash + scope + runtime env`—and **check `isWorktreeClean` before using a cache hit** so uncommitted edits cannot hide behind an old `HEAD` tree.
   - AI reviews *do* depend on the model and skill version. A review cache key must include `reviewHarness + reviewModel + skillHash + tree SHA`.
4. **A clear `STOP` beats endless retries.** When a repair round changes zero files (`no_progress`) or hits a limit, stop, keep the branch safe, print the time breakdown and log path, and let a human take over.
5. **Weigh infrastructure cost honestly.** I chose not to build the container pipeline from Part 3 once I realized networking/proxy setup, credential copying, host-vs-container permission conflicts, syncing uncommitted edits back safely, and live progress tracking cost far more than the harness was worth—especially when 94% of runtime was review latency.

> **经验之谈**：Agent 不是懒，而是**太“听话”**——不给明确边界，它会为了把无关旧测试修绿去改坏你的业务代码。先度量真实瓶颈，再决定要不要上重型基础设施。

---

## What I Think About Native Models Replacing This

New models and IDE agents (like Antigravity) already handle much of the *planning and coding* loop. For quick, clear tasks, I happily use them directly.

What a single chat session still cannot guarantee is **governance across trust boundaries**: stopping an agent from checking its own work, checking the real `git diff`, keeping review rules separate from feature PRs, and leaving clear records for a team. Keep the full flow where it adds real safety, drop the busywork, scope your tests, and always measure where the minutes actually go.

> **写在最后**：新模型正在吞掉“规划和写代码”，但**跨信任边界的治理**（不让 Agent 自己批改作业、真实 `git diff` 范围硬闸门、审查规则与业务 PR 隔离、可审计证据链）依然是外部工程系统的核心价值。
