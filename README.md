# 🎓 AI Tutor Steroid

**Personal tutoring plans with spaced repetition maths.**

Built for learners and teachers using AI tutors: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Study plan** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![AI Tutor Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Reviews per day: Cards due = 240, Days = 7 → **34.29 reviews**
- Retention estimate: Remembered = 86, Tested = 100 → **86.00 %**
- Study hours to goal: Topics = 40, Hours per topic = 2.5 → **100.00 hours**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/ai-tutor-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Study plan board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Reviews per day** (reviews)
- **Retention estimate** (%)
- **Study hours to goal** (hours)
- **Weekly study load** (hours/week)
- **Mastery progress** (%)
- **Quiz score gain** (points)
- **Explanation cost** (€)
- **Streak repair value** (days)
- **Cards to create** (cards)
- **Forgetting half-life** (days)
- **Class time saved** (hours/month)
- **Cost per student** (€/month)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
