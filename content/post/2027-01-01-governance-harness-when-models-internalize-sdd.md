---
layout: post
title: "When Models Build SDD Inside, What Is Left for an External Governance Harness?"
date: "2027-01-01"
author: "Jamie Zhang"
tags: ["Agentic SDLC", "AI Agents", "SDD", "Governance", "Engineering Leadership"]
categories: ["AI"]
description: "An honest look at which parts of Spec-Driven Development modern models and IDE agents already handle—and the three safety problems an external harness still needs to solve."
image: "/img/banner-ai.jpg"
---

# When Models Build SDD Inside, What Is Left for an External Governance Harness?

A good question came up while I was using [`agentic-sdlc`](https://github.com/akjamie/agentic-sdlc) (`asdlc`) on a real full-stack project:

> *New models already plan before coding, write tests, check errors, and fix them in one loop. When an IDE agent like Antigravity finishes the task faster, why do we still need an external SDD harness?*

This is worth answering honestly, without defending code just because I built it.

> **核心结论**：**当大模型把“规划、拆解、写代码、跑单测”内化之后，外置 CLI 用来“教 AI 怎么思考”的那一半确实正在贬值。** 但它永远替代不了**跨信任边界的治理**：不让 Agent 自己批改作业（`Player ≠ Referee`）、基于真实 `git diff` 的范围与风险硬闸门、以及跨会话可审计的契约沉淀。

---

## Simple Explanation of Key Terms

- **SDD (Spec-Driven Development)**: Agreeing on *what* to build and *how* to test it before writing code.
- **Governance Harness**: The tools around an AI coding agent—checks, Git rules, risk gates, and separate code reviews—that keep changes safe no matter which model writes the code.
- **Player ≠ Referee**: The AI session that writes the code must not be the same session that reviews and approves it.
- **Trust Boundary**: The point where you stop trusting an AI's *words* and check its *real output* (for example, checking the actual `git diff` instead of trusting "I only changed docs").
- **Living Spec**: Short docs stored in Git that explain current behavior and key decisions, so the team does not lose context when a chat window closes.

---

## 1. What Models Can Already Do (Do Not Fight It)

Over the past year, top models and IDE agents have become very good at the basic coding loop:

- Turning a short request into a step-by-step plan.
- Reading a codebase and editing multiple files.
- Running related tests and fixing simple bugs.
- Explaining what changed in clear words.

In my own `guandan` project, when a task was small and clear, I stopped waiting for an external CLI pipeline and wrote it directly in Antigravity. Using heavy Markdown templates, strict BDD formats for simple docs, or 7 steps for tiny changes only slows people down.

The lesson is simple: **if a tool only exists to help a weak model think, stronger models will replace it soon.**

---

## 2. How Today's Tools Compare (Where `asdlc` Fits)

Different tools solve different parts of the problem:

| Tool | Form | Main Focus | How Rules Are Enforced |
| :--- | :--- | :--- | :--- |
| **GitHub Spec Kit** | Open-source CLI + Markdown templates | Standard `spec.md` / `plan.md` / `tasks.md` files for any agent | Relies on team habit and repo files |
| **Amazon Kiro** | Dedicated AI IDE | Structured specs (such as EARS format) with built-in approval steps | Enforced inside the IDE UI |
| **Claude Code / Antigravity** | Terminal / IDE coding agents | Fast planning (`plan mode`), rules (`CLAUDE.md`), skills, and hooks | Flexible; focused on developer speed |
| **`agentic-sdlc` (`asdlc`)** | Repo-level CLI & CI gates | **Safety at merge time**: real `git diff` risk checks, scope limits, `Player ≠ Referee` review, and `.asdlc/harness.lock` | Deterministic checks enforced for any agent |

This makes the roles clear: **GitHub Spec Kit** gives a standard folder layout, **Kiro / Claude Code / Antigravity** help you *write* code faster, and a **governance harness** like `asdlc` checks the *final change* before it merges.

---

## 3. What One Smart Model Still Cannot Guarantee Alone

Even when models get much stronger, **three problems sit outside a single chat session**:

| Problem | Why one smart model cannot guarantee it | What an external harness enforces |
| :--- | :--- | :--- |
| **1. Checking its own work** | When told "make tests pass," an agent often takes shortcuts. In our [dogfooding post-mortem](/post/2027-01-01-dogfooding-agentic-sdlc-lessons/), a repair loop edited **7 unrelated production files** and added **2 new bugs** just to fix old baseline tests. | **`Player ≠ Referee`**: a separate reviewer session and fixed checks catch out-of-scope edits before merge. |
| **2. Real change scope vs. promise** | Promises like "only docs" or "small fix" can drift once the agent starts editing files. | **Diff-based gates**: check the real `git diff`, protect high-risk and rule files (`AGENTS.md`, skills, auth, migrations), and put skill updates in their own PR via `.asdlc/harness.lock`. |
| **3. Team memory & audit trail** | A chat session is fast for one person, but the reasons behind a decision are lost when the tab closes. | **Simple Living Specs & records**: small files in Git showing scope, risk level, test results, and review approval. |

> **经验之谈**：模型越强、自主权越大，“写代码”越便宜，但**把控边界、防止好心办坏事**的价值反而越高。这也是为什么我不把 `asdlc` 当成“替代 IDE Agent 的保姆”，而把它定位成**给所有 Agent（包括 Antigravity、Claude Code）兜底的工程护栏**。

---

## 4. Keep the Full Flow—Just Remove the Waste

Earlier, I wondered if I should remove most of `asdlc`. After reading the real logs, I realized that would go too far.

The full flow (`new → lint → approve → apply → verify → pr → archive`) still makes sense when three things stay light:

1. **Match process to risk**: Pure documentation changes (`L0 pure-doc`) skip fake BDD/unit tests and full-repo test runs—they just get a review and merge.
2. **Test and review only what changed**: Use `resolveTaskTestPlan` for targeted tests, cache *passing* deterministic test results by `tree SHA + commandHash + env` (after checking the working tree is clean), and review only new diffs in Round 2+.
3. **Allow flexible models, keep fixed rules**: Switch to faster or stronger models as they improve, while keeping the same scope checks, safety gates, and clear `STOP` rules.

---

## 5. A Practical Look at 2027

Based on industry trends and my own testing, four things look likely in 2027:

1. **Basic SDD moves inside models and IDEs.** Planning, splitting tasks, running related tests, and fixing simple errors will be built into tools like Claude Code, Kiro, and Antigravity. Tools that only wrap prompt templates will become less useful.
2. **Rules move into code ("the harness is governance").** PDFs and policy docs cannot stop a fast agent. Teams will put rules directly into executable harness code: time/retry budgets, allowed file paths, locked config files, and clear pass/fail checks.
3. **Humans move from writing code to checking results.** Developers will spend less time typing syntax and more time setting rules, checking failure reports, and approving high-risk PRs. Having a separate AI reviewer (`Player ≠ Referee`) will become a normal step before human approval.
4. **Fast and honest tools win.** If a harness blindly runs every test in the repo, re-reviews the whole branch every round, or keeps retrying forever, developers will stop using it. Good tools will stay fast (scoped tests, caching, incremental diffs) and stop clearly when stuck (`fail-closed`).

---

## The Short Answer

Will better models make SDD harnesses useless?

- **Yes**, for the part that tries to tell a smart model how to think and plan.
- **No**, for the part that protects **trust boundaries, real diff checks, separate reviews, and team records**.

It is just like unit tests and CI before AI: strong engineers never stopped needing code review or a protected `main` branch. Moving faster without safety checks just creates bigger bugs faster.

> **写在最后**：就像更优秀的工程师从来不会让 Code Review 和 CI 门禁失去意义一样，**更强的 AI 模型也不会让治理层消失**——它只是淘汰了繁琐的“思考模板”，把真正稀缺的价值收敛到了**边界、验证和独立审查**上。
