# Bujhe Shikhi

An AI tutor for SSC students that guides them to the answer instead of handing it over.

Built for **Aethermind 2026** (BUCC national student hackathon). Category: Education. SDG 4.1.

## The problem

Students paste homework problems into AI chatbots and copy the solution. They learn nothing, and the SSC exam has no AI. SSC failure rate this year: **37.75%**.

## What it does

For every problem a student sends, Bujhe Shikhi:

1. Asks a quick concept check: what do you need to know?
2. Gives hints and formulas one step at a time, never the full solution first.
3. Checks each step the student tries and explains mistakes.
4. Ends with a similar problem, new numbers, that the student must solve alone.

### Example (Class 10 physics)

> **Problem:** A car speeds up from 10 m/s to 30 m/s in 5 s. Find the distance.
>
> **Bujhe Shikhi:** Before we solve: what is acceleration?
> **Student:** Change in speed per unit time.
> **Bujhe Shikhi:** Right. Which formula gives it? Try finding a first.

## Why not just a chatbot

- **Teachers assign it.** Homework goes through the guided steps, so teachers see who understood.
- **Parents get a weekly report** of what their child learned.
- **Exam mode:** timed practice with no hints.
- **Made for Bangladesh:** NCTB Class 9-10 syllabus, SSC question patterns, Bangla and English.

## Who pays

Schools and coaching centres pay per student per month. Parents get a low-cost plan, with a free daily limit.

## Tech plan

- LLM with a strict tutor prompt (guide, never solve first)
- NCTB textbook chapters as the knowledge source
- Numeric solver to verify answers on physics and math problems
- Mastery tracker per student and a teacher dashboard
- Frontend: web app, mobile-first

## 10-day build plan

- **Days 1-3:** NCTB chapters loaded, guided flow working (Physics: motion, Math: trigonometry)
- **Days 4-7:** Mastery tracker, student dashboard, teacher view
- **Days 8-10:** Exam mode, test with real Class 10 students, demo polish

## Status

Round 1: pitch deck, mockup and landing page (`index.html`). Product build starts in the build phase.

## Team

Team Aarfee: Arnika Rahman Ema, Mehesam Rahman (United International University)
