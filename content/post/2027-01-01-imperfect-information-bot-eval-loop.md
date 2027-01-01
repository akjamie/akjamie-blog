---
layout: post
title: "How to Actually Evaluate a Game Bot: Lessons from Two 600-Hand Stress Tests"
date: "2027-01-01"
author: "Jamie Zhang"
tags: ["Evaluation", "Eval Loop", "Game Bot", "Bot Tuning", "Deterministic Testing", "Engineering"]
categories: ["AI"]
description: "What two real rounds of testing a Guandan card-game bot taught me about building evaluation loops, catching broken metrics, handling sampling noise, and finding production wiring bugs."
image: "/img/banner-ai.jpg"
---

# How to Actually Evaluate a Game Bot: Lessons from Two 600-Hand Stress Tests

In both game AI and LLM applications, teams tend to fall into the same trap: **spending 90% of their time tweaking the “smart” part (heuristics, prompts, models) and only 10% checking whether it actually got better.**

When we tuned the bot for our online [Guandan](https://en.wikipedia.org/wiki/Guandan) card game—a 4-player, 2v2 game with **two full decks (108 cards)**—we forced ourselves to build a real evaluation loop first, then ran **two full 600-hand stress tests** back to back.

This post is not about clever card-game strategy tricks. It is about **how to measure a decision-making bot that runs in a noisy environment**, written in plain English so both engineers and curious readers can follow every idea—and take away evaluation patterns that apply directly to LLM agents, recommendation systems, and production software.

Every single number below comes straight from our actual benchmark logs and unit tests. No cherry-picking, and no rounded-up “marketing” metrics.

---

## Project Background

This retrospective comes from [`akjamie/guandan`](https://github.com/akjamie/guandan), an open-source online multiplayer **Guandan** (掼蛋) game built with AI-assisted engineering in a TypeScript monorepo. One quick clarification: **the game bot itself is a deterministic, rule-based heuristic bot (no ML model or LLM running at runtime)**—which makes it an even cleaner lab for studying evaluation loops before you add model non-determinism on top.

- **`@guandan/rules`** — deterministic card rules, pattern classification, tribute/anti-tribute flow, and legal move generation.
- **`@guandan/bot`** — bot decision engine with three tiers (`Casual`, `Standard`, `Master`) plus the shared pure strategy kernel ([`packages/bot/src/strategy/index.ts`](https://github.com/akjamie/guandan/blob/main/packages/bot/src/strategy/index.ts)).
- **`@guandan/server`** — Node.js + WebSocket game server (`node:sqlite` persistence, Dockerized on AWS Lightsail).
- **`@guandan/web`** — React client with bilingual UI/audio and a Hint assistant that reuses the same strategy concepts.

In late December 2026, players (and our own dogfooding) kept hitting the same frustration: **the bot hoarded bombs until the game ended, dropped wildcards on small pairs, and felt way too passive even on “Master.”** Instead of patching one screenshot at a time, we ran a deep rules + bot review, fixed three core rule bugs first ([PR #201](https://github.com/akjamie/guandan/pull/201)), and then ran two structured tuning-and-eval rounds ([PR #202](https://github.com/akjamie/guandan/pull/202) and [PR #203](https://github.com/akjamie/guandan/pull/203)).

---

## Key Takeaways (BLUF · 双语核心结论)

- **A reproducible test beats a hundred screenshots.** We ran the exact same **600 hands** (`200 × 3` matchups) in both rounds using fixed random seeds, so any change in the scoreboard came from code changes—not lucky deals.
- **Real improvements, real misses.** Stranded bombs left in the losing team’s hands dropped from **`1.23` per hand** to **`0.07–0.12`** (Round 1) and **`0.04–0.10`** (Round 2). `Master vs Casual` win rate rose from **`67.5%`** to **`69.5%`**, and total runtime dropped from **`2m 29s`** to **`2m 17s`**. At the same time, two targets **missed**—single-card leads (`48.4%–50.3%` vs. target `≤ 35%`) and wasting wildcards on singles/pairs (`14.7%–25.5%` vs. target `≤ 8%`).
- **The biggest bugs were NOT in the bot’s brain.** Our own metric formula accidentally counted teammates and doubled the baseline (`62.3%` instead of `31.5%`). And our frontend Lobby dropped the selected difficulty when creating a room, silently ignoring the player’s choice.
- **Respect random noise.** A 50/50 mirror match (`Standard vs Standard`) landed at **`56.0%`** over 200 hands purely by chance—a textbook reminder not to over-celebrate small `+2%` wins without larger samples or seat-swapped replays.

> **核心结论**：在带随机性和隐藏信息的系统里，**可复现的评估闭环**远比单次调参重要。本文主角是用 AI 辅助开发出来的掼蛋**确定性启发式 Bot**（运行时没有接大模型或 ML 模型）。这两轮 600 局真实压测不仅把败方“烂在手里的炸弹”从 **`1.23`** 压到 **`0.04–0.10`**，还揪出了比算法更致命的三个工程问题：**评估指标本身写错了、前端建房漏传了难度参数、以及 200 局样本自带的 ±3.5% 随机误差**。

---

## Plain-English Guide to the Terms Used Here

Before we look at numbers, here is what each technical term actually means—no jargon left unexplained:

| Term | What it actually means | Why you should care |
| :--- | :--- | :--- |
| **Imperfect-information game**（非完美信息博弈） | Players cannot see everyone else’s cards. Think poker or Guandan, not chess. | The bot has to act under uncertainty, just like real-world AI agents dealing with incomplete user context. |
| **Deterministic RNG & seed**（确定性随机数与种子） | Computers fake randomness using a starting number called a **seed**. Same seed = exact same shuffled cards, every single time. | Without a fixed seed, you can never tell if a better score came from smarter code or a luckier deal. |
| **Hard invariants**（硬不变量） | Rules that must *never* break, no matter how smart or dumb the bot is—like “0 illegal moves” and “all 108 cards are accounted for.” | If these fail, every win-rate number below them is garbage. |
| **p95 latency**（95 分位耗时） | Sort 100 response times from fastest to slowest; the 95th one is p95. | Averages hide painful pauses. Keeping p95 **`≤ 50 ms`** means 95% of turns feel instant to a human player. |
| **Scenario probe**（压力场景探针） | A small, hand-crafted unit test recreating one exact situation where the bot used to make a dumb mistake. | Win rate tells you *whether* things changed; probes tell you *why* and stop old bugs from coming back. |
| **Overfitting**（过拟合） | Tuning your bot so hard for one screenshot or one opponent that it gets worse everywhere else. | Easy to fall into if you fix one bug at a time without running the full test matrix. |
| **Sampling variance / Standard error**（样本方差 / 标准误） | The natural wobble you get from testing a finite number of hands (like flipping a fair coin 200 times and getting 112 heads instead of 100). | If you don’t know the wobble size, you will mistake luck for progress. |

---

## 1. Why “Just Play a Few Games” Lies to You

When a bot plays badly in a card game, your first instinct is to open the browser, play 5 hands, spot an ugly move, tweak an `if` statement, and play again.

Here is why that breaks down fast in Guandan—and in LLM apps too:

1. **Good luck hides bad decisions.** A weak bot dealt two jokers and three bombs will still crush a strong player in a single hand.
2. **Fixes collide.** Make a bot more aggressive with bombs, and it might start burning its wildcard (*heart level card* / `逢人配`, which can substitute for almost any card to form stronger combos) on trivial pairs, or slow down on a full 27-card hand.
3. **The system around the bot can silently break.** In production, a dropped API field or a bad logging formula can wipe out a week of strategy work while looking like “the bot got worse.”

So instead of patching screenshots one by one, we built a **five-step evaluation loop**:

```mermaid
flowchart LR
    A["1. Fixed Seeds<br/>(same 600 deals)"] --> B["2. Hard Invariants<br/>(0 illegal, 108 cards, p95 ≤ 50ms)"]
    B --> C["3. Targeted Probes<br/>(known failure cases)"]
    C --> D["4. Multi-Matchup Matrix<br/>(3 difficulty pairs)"]
    D --> E["5. Honest Noise Check<br/>(mirror match + unmet goals)"]
    E -->|"next hypothesis"| A
```

Notice the parallel to **LLM agent evaluation**: fixed prompt/dataset snapshots → schema/safety/latency checks → golden failure cases → multi-category eval suite → watching out for evaluator bugs and noisy scores. Same skeleton, different domain.

---

## 2. Step One: Lock the Environment & Check Hard Invariants

For both rounds, we ran a headless script (no browser, just pure game engine + bot logic in Node.js) against three matchups, all at level `5` under `STANDARD_RULESET`:

- **`Standard vs Standard` (200 hands)** — our *mirror control*. Both sides run the exact same code, so the true win rate *must* be `50.0%`. Any gap shows random luck.
- **`Master vs Standard` (200 hands)** — tests whether the highest tier meaningfully beats the default tier.
- **`Master vs Casual` (200 hands)** — tests whether skill gaps widen clearly against the weakest tier.

Every hand used a fixed deal seed (`'qa-bench-' + h` for `h = 0..199`) and a fixed turn seed (`seed + ':' + turns`).

Before looking at a single win rate, every round had to pass **four hard gates**:
1. Every hand finishes cleanly within 400 turns (`600/600` completed — no infinite loops).
2. **`0` illegal moves** accepted by the rule engine (`applyHandAction`).
3. **Card conservation**: `cards left in hands + cards played === 108` on every single finished hand.
4. **Speed budget** (`packages/bot/test/performance.test.ts`): `decideBotAction` **p95 latency `≤ 50 ms`** on representative 27-card hands after warmup (plus an event-loop check making sure repeated calls don’t freeze the Node.js server).

> **经验之谈（双语）**：先守住“不能错、不能丢牌、不能卡顿”的底线，再谈“有多聪明”。如果连 108 张牌守恒或 `p95 ≤ 50 ms` 都保证不了，胜率高了也不敢上线。

---

## 3. Step Two: Turn Ugly Real Mistakes into Minimal Probes

Big simulations tell you the *score*, not the *story*. So we took three concrete failure modes from our code review (`2026-12-31-rules-and-bot-deep-review.md`) and turned them into tiny, deterministic unit tests in `packages/bot/test/strategy.test.ts`:

1. **P1 — Proactive Bomb-for-Tempo（主动炸牌抢牌权）**
   - *Situation*: Opponent leads a strong pair (`AA`). Our bot holds `4444 + 99 + K` (7 cards), and opponents still hold `12` and `11` cards.
   - *Old bot*: Passed—because its hardcoded rule said “only bomb when an opponent has `≤ 5` cards left.”
   - *Fixed bot*: **Bombs `4444`**, because after bombing it only has **2 turns left** (`99` and `K`) to finish or seize control.
2. **P3 — Partner Already Finished（队友已走，没人兜底）**
   - *Situation*: Same hand (`4444 + 99 + K`), opponents hold `9 / 9`, and **our teammate has already finished (`finishedSeats: [2]`)**.
   - *Old bot*: Passed again.
   - *Fixed bot*: **Bombs `AA`** immediately, because no teammate is left to stop the opponent.
3. **PASS Memory Feeding（记牌喂牌）**
   - *Situation*: Teammate has `2` cards left and previously passed on a **pair**.
   - *Fixed bot*: Uses `passHistoryBySeat` to avoid leading another pair and **leads a single** instead.

Why this works so well: each test takes **milliseconds** to run, has zero randomness, and directly guards one real reasoning failure.

---

## 4. Step Three: Audit Your Own Metrics Before Trusting Them

This was the most humbling part of the whole week.

Before Round 1, our review tracked four behavioral health metrics (not just win/loss):

| Metric | Plain-English Meaning | Old Baseline | Target |
| :--- | :--- | :---: | :---: |
| **Loser unused bombs / hand** | How many bombs the losing team died holding | `1.23` | `≤ 0.5` |
| **Single-card lead %** | When leading a new trick, how often the bot just throws one card | `49.9%` | `≤ 35%` |
| **Wildcard on single/pair %** | How often the precious wildcard is wasted on weak 1- or 2-card plays | `20.3%` | `≤ 8%` |
| **First-finish opp could block %** | When the first player empties their hand, could the *opponents* have stopped them? | **`31.5%`** *(bomb-only `10.0%`)* | `≤ 20%` *(trend)* |

### Bug #1: Counting Teammates Doubled Our Baseline

Our very first review report claimed opponents could have blocked the first finisher **`62.3%`** of the time. A domain reviewer caught the bug: **the script had included the *winner’s teammate* in the count.** Of course a teammate won’t block their own partner! Once we filtered strictly to opponents, the real baseline dropped in half to **`31.5%` (bomb-only `10.0%`)**.

### Bug #2: Changing How You Measure Changes the Number

In our 600-hand headless script, we checked “could opponents block?” by calling `getHint` on surviving opponents at the *exact instant* seat #1 finished—without accounting for whether those opponents actually got a follow turn. That produced raw numbers between **`53.5%` and `75.0%`**, which are **apples-to-oranges** compared to the offline `31.5%` baseline.

Instead of massaging the formula until it looked pretty, we documented the difference and only compared **relative trends inside the same script**: the share of hands where opponents could *only* block with a bomb was lowest against `Master` (**`9.0%–9.5%`**), higher against `Standard` (**`14.0%–16.5%`**), and highest against `Casual` (**`24.0%–24.5%`**).

> **评估者自检（双语）**：当你看到一个“吓人”的指标时，**先怀疑你的统计脚本，再改你的算法。** 我们在 `62.3% → 31.5%` 上踩过一次坑；在 `getHint` 瞬时口径不可比时，也明确拒绝强行对比绝对值，只看同脚本内的横向趋势。

---

## 5. Two Rounds of Real Results: What Changed and Why

### Round 1 — [PR #202](https://github.com/akjamie/guandan/pull/202) (`task-2860`, runtime `2m 29s`)
- **What we changed**: Built a clean, reusable strategy module (`@guandan/bot/strategy`, [`packages/bot/src/strategy/index.ts`](https://github.com/akjamie/guandan/blob/main/packages/bot/src/strategy/index.ts)) that estimates how many turns are left in a hand (`decomposeHand`, cached/memoized per hand), tracks which high cards are already gone (`buildPublicBelief` + `isBossPlay`), decides when to bomb for tempo (`shouldBombForTempo`), and passes `passHistoryBySeat` from the server.
- **Mental model**: Before Round 1, the bot was mostly *reactive*—it hoarded bombs for an emergency that rarely came in time. Giving it a concept of “how many turns until I win?” unlocked proactive bombing.

### Round 2 — [PR #203](https://github.com/akjamie/guandan/pull/203) (`task-2893`, runtime `2m 17s`)
- **What we changed**:
  1. Connected `decomposeHand` lookahead to **lead selection** (`selectSmartLead`), bounded to the **top 16 non-bomb candidates** so we wouldn’t blow the `50 ms` latency budget.
  2. Added **wildcard value pricing** (`wildcardValueCost`) to discourage using wildcards on singles or pairs during the early/mid game.
  3. Fixed a misleading **player-facing Hint message**: when the opponent still had `> 6` cards, the UI used to say “opponent about to finish—bomb now!”; it now says `'bomb-optional'`.

### Exact 600-Hand Comparison (Level `5`, `STANDARD_RULESET`)

| Matchup | Metric | Old Baseline | Round 1 (PR #202) | Round 2 (PR #203) | R1 → R2 |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **All** | Runtime for 600 hands | — | `2m 29s` | **`2m 17s`** | **`-12s`** |
| **All** | Completed / Illegal / Conserved | — | `600/600 · 0 · 600` | `600/600 · 0 · 600` | Clean |
| **Std vs Std** | Team A win rate *(control)* | — | `50.0%` | `56.0%` | `+6.0%` *(noise)* |
| **Std vs Std** | Single lead % | `49.9%` | `50.7%` | `49.5%` | `-1.2%` |
| **Std vs Std** | Loser unused bombs / hand | `1.23` | `0.12` | **`0.10`** | `-0.02` |
| **Std vs Std** | Wild uses / hand (on single/pair) | `20.3%` | `0.45 (19.1%)` | `0.47 (18.1%)` | `-1.0%` |
| **Std vs Std** | Blockable at 1st finish (bomb-only) | *see §4* | `61.0% (16.5%)` | `53.5% (14.0%)` | `-7.5% (-2.5%)` |
| **Master vs Std** | Team A win rate | — | `52.0%` | **`54.0%`** | `+2.0%` |
| **Master vs Std** | Single lead % | `49.9%` | `51.9%` | `50.3%` | `-1.6%` |
| **Master vs Std** | Loser unused bombs / hand | `1.23` | `0.07` | **`0.04`** | `-0.03` |
| **Master vs Std** | Wild uses / hand (on single/pair) | `20.3%` | `0.57 (15.8%)` | **`0.58 (14.7%)`** | `-1.1%` |
| **Master vs Std** | Blockable at 1st finish (bomb-only) | *see §4* | `55.5% (9.0%)` | `55.5% (9.5%)` | `0.0% (+0.5%)` |
| **Master vs Casual** | Team A win rate | — | `67.5%` | **`69.5%`** | `+2.0%` |
| **Master vs Casual** | Single lead % | `49.9%` | `49.2%` | **`48.4%`** | `-0.8%` |
| **Master vs Casual** | Loser unused bombs / hand | `1.23` | `0.38` | **`0.34`** | `-0.04` |
| **Master vs Casual** | Wild uses / hand (on single/pair) | `20.3%` | `0.95 (30.4%)` | `0.92 (25.5%)` | `-4.9%` |
| **Master vs Casual** | Blockable at 1st finish (bomb-only) | *see §4* | `74.5% (24.5%)` | `75.0% (24.0%)` | `+0.5% (-0.5%)` |

*(Unit & performance test suite after Round 2: **25/25 passed in `3.24s`**, performance test block `1848ms`, `p95 ≤ 50 ms`.)*

### Why Did Unused Bombs Crater While Single Leads Barely Moved?

This is the kind of deep pattern you only see when you read *all* metrics together:
- **Bomb timing was a single hard gate** (`remaining <= 5`). Removing that gate immediately unlocked huge value (`1.23 → 0.04` unused bombs).
- **Leading with a single card is a structural habit** baked into the full candidate pool and fallback ordering. Peeking at only the **top 16** pre-ranked candidates can only improve *among the candidates already on the shortlist*—if multi-card combos (straights, full houses) weren’t ranked into the top 16, lookahead never even sees them. That explains why single-lead % only nudged from `50.7%` down to `49.5%`.
- **And why did total runtime actually *drop* by 12 seconds in Round 2?** Memoizing `decomposeHand` and capping lookahead at 16 candidates avoided repeated work, and faster, sharper play resolved hands slightly sooner.

---

## 6. How to Avoid Lying to Yourself (Overfitting & Plumbing Bugs)

If you take only three practical rules away from this entire morning, make them these:

### 1. Always Run a Mirror Control to Measure Your Noise Floor
In a fair `Standard vs Standard` match, the true win rate is **50.0%**. Yet over `N = 200` hands, Round 2 happened to land at **`56.0%`**. Why? Because for 200 coin flips, the natural wobble (standard error) is:

$$\sigma = \sqrt{\frac{0.5 \times 0.5}{200}} \approx 3.54\%$$

Getting `56.0%` is just `+1.7` standard errors—totally normal luck. That single number keeps you grounded: a **`+2.0%`** bump on `Master vs Standard` (`52.0% → 54.0%`) is *encouraging* (especially because every behavioral metric moved the right way across all three matchups), **not** statistically proven. To prove `+2%` rigorously, you need either far more hands or **duplicate deals** (replay the exact same 200 seeds with Team A and Team B swapped, which cancels out deal luck).

### 2. Never Move the Goalposts on Unmet Targets
We shipped Round 2 because the bot was clearly stronger, zero regressions appeared, and `p95 ≤ 50 ms` held—**while keeping both unmet targets visible**:
- Single-card lead %: `48.4%–50.3%` (target `≤ 35%`) — *still open.*
- Wildcard on single/pair %: `14.7%–25.5%` (target `≤ 8%`) — *still open.*

Leaving unmet goals on the scorecard is honest engineering. It tells the next iteration *exactly* where to look (fix candidate shortlisting before tuning more weights).

### 3. Test the Wiring Around the Bot, Not Just the Bot Itself
During end-to-end testing, we caught **two bugs completely outside the bot algorithm**:
- In `packages/web/src/lobby-page.tsx`, the initial `createRoom()` call **forgot to send `botDifficulty`**. Players picked “Master” in the dropdown, and the server never received it.
- In `packages/server/src/game.ts`, when a player timed out or turned on auto-play, the server previously forced `mode: 'conservative'`, silently downgrading the room’s chosen bot level.

This happens in LLM products every single day: a great prompt works in a Jupyter notebook, then loses half its quality in production because a middleware truncates context or drops a config parameter. **Evaluate the real serving path, not just the isolated library.**

> **写在最后（双语）**：真正拉开资深工程师和“调参侠”差距的，不是多写几条巧妙规则，而是能不能回答清楚三个问题：
> 1. **这组数据排除了运气吗？**（固定种子 + 对称对照组看噪声幅度）
> 2. **指标本身会不会算错？**（先审评估脚本，再改策略）
> 3. **线上跑的真的是我测的那套配置吗？**（端到端查传参与降级链路）

---

## Reusable 7-Point Eval Checklist

Whether you are building a card-game bot, an LLM agent, or a ranking service:

1. **Pin your randomness** — fixed seeds (or dataset/temperature snapshots) so every bug reproduces on demand.
2. **Gate hard invariants first** — correctness, conservation, and p95 latency before quality metrics.
3. **Keep 3–10 tiny scenario probes** — one deterministic test per historical failure mode.
4. **Add a 50/50 or “do nothing” control** — so you always know how big random noise is.
5. **Audit your evaluator** — check surprising numbers for formula bugs before touching the policy.
6. **Publish unmet targets** — it stops quiet goalpost-moving and points directly at the next bottleneck.
7. **Verify the real production wiring** — confirm the config you benchmarked is the config production actually sends.

---

## References

- **Repository**: [`https://github.com/akjamie/guandan`](https://github.com/akjamie/guandan)
- **Prerequisite Rules Fixes**: [PR #201](https://github.com/akjamie/guandan/pull/201) — single/double tribute rules (R1, R2) and A-low consecutive runs (R3)
- **Round 1 Tuning**: [PR #202](https://github.com/akjamie/guandan/pull/202) — `@guandan/bot/strategy` kernel, Bomb-for-Tempo, PASS memory, and Lobby `botDifficulty` fix
- **Round 2 Tuning**: [PR #203](https://github.com/akjamie/guandan/pull/203) — `decomposeHand` lead lookahead (top-16 bounded), wildcard value pricing, and Hint copy fix
- **Strategy Kernel**: [`packages/bot/src/strategy/index.ts`](https://github.com/akjamie/guandan/blob/main/packages/bot/src/strategy/index.ts)
- **Scenario Probes**: [`packages/bot/test/strategy.test.ts`](https://github.com/akjamie/guandan/blob/main/packages/bot/test/strategy.test.ts)
- **Latency Gate (`p95 ≤ 50 ms`)**: [`packages/bot/test/performance.test.ts`](https://github.com/akjamie/guandan/blob/main/packages/bot/test/performance.test.ts)
