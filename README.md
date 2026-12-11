<div align="center">

<a href="https://bennylabs.org/prizes/tiny-brain/"><img src="tiny-brain.jpg" width="100%" alt="Tiny Brain Challenge: big intelligence, tiny size"></a>

# Tiny Brain Challenge

**Build the smallest AI that can still pass school, offline, on an ordinary computer.**

An open AI Achievement by the [Benny Labs Foundation](https://bennylabs.org), a New York nonprofit AI lab.

[![Official page](https://img.shields.io/badge/Official_page-bennylabs.org-0f766e?style=for-the-badge)](https://bennylabs.org/prizes/tiny-brain/)
[![Entries open](https://img.shields.io/badge/Entries-open-ca8a04?style=for-the-badge)](https://bennylabs.org/prizes/tiny-brain/)
[![Discussion](https://img.shields.io/badge/Questions_&_scores-Discussions-134e4a?style=for-the-badge)](../../discussions)

</div>

---

## The challenge in one sentence

Send the smallest package (model, code and everything it needs) that runs on an ordinary computer with **no internet** and passes **every section** of the Tiny Brain Test. **The score is the size of your entry in bytes. Smaller wins.**

## Current record (Level 1: Grade School)

| # | Who | Reading (pass 75) | Facts (pass 69) | Math (pass 54) | Puzzles (pass 40) | Size |
|---|---|---|---|---|---|---|
| 1 | **Your name here** | 75+ | 69+ | 54+ | 40+ | **1,148,615,686 bytes or less** |
| 2 | Benny Labs (Benny Goldstein), Dec 9, 2026 | 79.9 | 75.3 | 61.6 | 45.2 | 1,209,069,144 bytes |

The record entry is an open model (Qwen2.5-1.5B-Instruct, Apache 2.0) squeezed to 6 bits per number, with several scales tried for every group of 32 numbers. It runs with only Python and NumPy, about 25 seconds per answer on 8 processor cores. At 5 bits it was 15% smaller but failed puzzles.

**To set a new record:** be at least 5% smaller than the current record and pass every section on a fresh hidden test. Today that means **1,148,615,686 bytes or less**.

## Three levels, three leaderboards

| Level | What the brain must do | Status |
|---|---|---|
| 1. Grade School | Read a short everyday story and answer about it, know common facts, do sums and simple word problems, spot number and letter patterns. | Open, record set |
| 2. High School | Longer stories, multi-step word problems, harder facts and logic puzzles. | Entries welcome now |
| 3. College | Science, harder math, chains of reasoning and simple computer code. | Entries welcome now |

## The Grade School test

| Section | What it asks | Questions |
|---|---|---|
| Reading | Short everyday stories: where did someone go last, who has the ball now. | 250 |
| Facts | Common knowledge about the world, asked plainly. | 100 |
| Math | Sums and simple word problems. | 250 |
| Puzzles | Number patterns, letters, short logic. | 250 |

- **Every question is asked twice, in two different wordings.** It counts only if both answers are right, so lucky guesses and memorized patterns don't survive.
- **A fresh hidden test for every official run**, drawn from a secret recipe. It never repeats a practice question.
- Pass marks are what a well-known small open model (Qwen2.5-1.5B-Instruct) scores on average across five fresh tests, minus how much its own score swings between tests.

## How your entry is measured

| What | Rule |
|---|---|
| Score | Total size in bytes of your entry (model, code, tokenizer, every file it reads), packed by our scoring program with one fixed tar + xz compressor. |
| Must pass | At least the pass mark in every section, on a fresh hidden test. |
| Computer | 8 ordinary processor cores, no graphics card, 16 GB memory, no internet. |
| Start-up | Up to 10 minutes once at the start (for example, to unpack). |
| Time limit | Each answer within 60 seconds of its question. |
| Same every time | Run twice with the questions in two orders; both runs must give the same answers. |
| Judging receipt | Every entry gets a receipt printed by the scoring program: rules date, record to beat, size, scores and result. |

## How to enter

1. **Download the free starter kit** (13 KB, CC0) from the [official page](https://bennylabs.org/prizes/tiny-brain/): 85 practice questions in both wordings, the exact scoring program we use, and the runner of our own record entry.
2. Build your tiny brain. Almost anything goes: train your own model or shrink an open model you're allowed to use, use fewer bits, share parts, prune, distill, or invent a new kind of brain. It must run offline and only read files inside your entry.
3. Check your size and scores with the scoring program.
4. Send your entry through the [official page](https://bennylabs.org/prizes/tiny-brain/), or write to the address listed there.

**Your method can stay private.** Benny Labs can sign a non-disclosure agreement, test your entry on our own machine and keep the method to itself. The leaderboard then shows your name, score and a "Private method" badge.

**No entry fee and no cash prize: the reward is the record**, with your name at the top of the board for everyone to see.

## Why it matters

Today's best AI models need giant data centers, lots of electricity and an internet connection. A tiny AI could live inside a phone, a hearing aid, a car or a toy, work offline, keep your data private and cost almost nothing to run. Size is a fair score that lasts: a byte is a byte on any computer, so a record set today can be fairly beaten years from now.

## Rules can grow

This challenge is new. As we learn from entries and tests, rules can change to close a gap, make a test fairer or add a level. Changes are announced on the official page with their date, and each entry is judged under the rules posted on the day it arrived. **Suggestions are welcome** in this repo's [Discussions](../../discussions).

---

<div align="center">

**More AI Achievements:** [Growing Brain](https://bennylabs.org/prizes/growing-brain/) · [Fastest Brain](https://bennylabs.org/prizes/fastest-brain/) · [Short Road](https://bennylabs.org/prizes/short-road/) · [Never Forget](https://bennylabs.org/prizes/memory-in-the-weights/) · [Brain Splitting](https://bennylabs.org/prizes/brain-splitting/) · [Self-Teacher](https://bennylabs.org/prizes/self-teacher/) · [all challenges](https://bennylabs.org/prizes/)

[bennylabs.org](https://bennylabs.org) · [Research papers](https://bennylabs.org/research/) · [Hugging Face](https://huggingface.co/bennylabs)

</div>
