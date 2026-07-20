# Case Study — The Recruiting Trainer Suite
### A product-thinking write-up (not a README). For how I approach product, see below; for how to run the tool, see [README](./README.md).

A three-part suite of interactive trainers that turn the opaque, high-stakes skills MBAs recruit on — investment-banking technicals, consulting cases, and PE/operator judgment — into something you can *practice to fluency*, not just read about.

**The suite:**
- **[IB Technicals Trainer](https://github.com/bakulbadwal/ibtrainer)** — M&A / valuation / accounting fluency (this repo)
- **[Consulting Case Trainer](https://github.com/bakulbadwal/consultingtrainer)** — MBB hypothesis-driven case practice
- **[The P&L Room](https://github.com/bakulbadwal/p-lroom)** — run a sponsor-backed portco under leverage; the operator/GM muscle

---

## The problem I was solving

Recruiting prep for MBAs is a large, high-anxiety, badly-served market. The existing options split into two bad choices:

1. **Passive content** (guides, videos, question banks) — you read it, feel productive, and retain almost none of it under interview pressure. Reading about accretion/dilution is not the same as being able to *call it* in 20 seconds when an interviewer changes the financing mix.
2. **Expensive human coaching / paid courses** ($$$, scheduling friction, not always available at 11pm the night before a superday).

The gap: **there was no free, self-serve tool that drilled the *specific motions* interviews test — under time pressure, with active recall, scheduling your weak spots back — the way a spaced-repetition app drills vocabulary.** The skills are learnable; the format was missing.

## Who it's for

Primary user: an MBA (or undergrad finalist) recruiting for IB, consulting, or PE, 4–12 weeks out from interviews, prepping in stolen 20-minute blocks. Secondary: anyone building fluency in these domains who learns by *doing reps*, not reading.

I am my own first user — I built the IB trainer while running my own technicals prep, which kept the drills honest to what interviews actually test.

## The core product insight

**Optimize for the motion, not the material.** Interviews don't test whether you've *seen* a concept; they test whether you can *execute* it live and defend it under follow-up. So every module is built around three principles:

1. **Active recall over passive review** — you produce answers, you don't just read them.
2. **Generative, randomized drills** — the accretion/dilution numbers, the case's broken business, the portco's event magnitudes are all randomized each run, so you learn the *method*, not a memorized answer key.
3. **Spaced repetition (Leitner system)** — every drill and every interviewer-follow-up node is tracked; your weak spots resurface sooner. Prep time is scarce; the tool spends it on what you're worst at.

## Key product decisions & the tradeoffs I made

| Decision | Why | Tradeoff I accepted |
|---|---|---|
| **Single self-contained HTML file, no login, no backend** | Zero friction — "download and open," works offline, private by default, nothing to sign up for. Friction is the #1 killer of prep-tool usage. | No cross-device sync; progress is per-browser (`localStorage`). Accepted because a user typically preps in one browser, and the friction saved > the sync lost. |
| **Generative drills over a static question bank** | You can't memorize your way past randomized numbers — forces true fluency. | Much harder to build (had to encode the underlying math/logic, not just answers). Worth it — it's the core differentiator. |
| **Three separate trainers, one design system** | Each recruiting track (IB / consulting / PE-operator) tests a genuinely different muscle; forcing them into one tool would blur them. Shared design language keeps them a coherent *suite*. | More surface to maintain. But it lets each go deep where its users are shallow, and reads as a product line, not a toy. |
| **Deliberately narrow scope per tool** (e.g., IB trainer covers A/D, PPA, 3-statement, DCF — *not* LBO, which lives in The P&L Room) | Go deep where candidates are weakest rather than shallow-and-wide. Clear boundaries per tool. | Doesn't try to be an everything-app. Correct call — depth is the value. |
| **Interviewer "chain trees"** (real follow-up sequences, not isolated Q&A) | Interviews are cross-examinations, not flashcards. Practicing the *follow-up chain* is what builds composure. | More content to author. It's the feature that most closely simulates the real thing. |

## How I'd measure success

The honest version — what I'd instrument if this were a funded product, and what I can/can't see today:

**North-star:** *weak-spot retention* — does a user's accuracy on their worst drill category improve across sessions? That's the actual job (get better at what you're bad at), and the spaced-repetition queue is built to move it.

**Supporting metrics I'd track:**
- **Activation:** % of first-time users who complete ≥1 full drill (not just open it).
- **Retention:** return rate D1/D7; streak length (the tool already tracks streaks locally as the leading indicator).
- **Engagement depth:** drills completed per session; % of the Leitner queue cleared.
- **Outcome proxy:** self-reported interview-readiness before/after (survey), and ultimately offer rate — the true north but hardest to attribute.

**What I *don't* measure today, honestly:** because it's local-first/no-backend, I have no telemetry — I can't see aggregate usage. That was a deliberate privacy/friction tradeoff for v1. **The v2 decision** would be whether the retention-analytics value is worth adding accounts + a backend (and the friction/privacy cost that brings). I'd want qualitative signal (do people come back?) before paying that price — which is exactly the build-vs-cost judgment I'd bring to any product.

## What's next (roadmap)

1. **Remove the last friction:** one-click hosted URLs (the tools are download-to-run today) so the tap-through cost drops to zero — the single highest-leverage growth lever.
2. **Prove retention before adding weight:** lightweight opt-in analytics to validate the north-star, *then* decide on accounts/sync.
3. **An AI tutor layer:** a generative agent that explains *why* a drill answer was wrong and generates targeted follow-ups on your weakest node — turning the static chain trees into an adaptive interviewer. (This is where the suite meets applied AI: the retention engine is the product, the model is the tutor on top.)
4. **A shared progress/leaderboard layer** for cohorts (Darden sections prepping together) — social accountability as a retention mechanic.

## Honest limitations

This is a v1 built by one person around real prep, not a production SaaS. No backend, no aggregate analytics, single-author content (scoped to where I have depth). The value is the *product model* — active recall + generative drills + spaced repetition applied to recruiting fluency — proven in working software with real users, not a pitch deck.

## Why this write-up exists

I build products, and I care about the *why* behind them as much as the *what*. This document is the product-thinking layer the README doesn't cover: the problem, the user, the decisions and their tradeoffs, how I'd measure it, and where I'd take it next. If you're reading this as a hiring signal — that's the point.

---

*Tech: single-file vanilla JS, no dependencies, `localStorage` persistence. Part of a broader portfolio at [github.com/bakulbadwal](https://github.com/bakulbadwal).*
