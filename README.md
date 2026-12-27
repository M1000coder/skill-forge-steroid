# ⚒️ Skill Forge Steroid

**Design agent skills that actually get reused.**

Built for people packaging know-how as agent skills: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Skill library** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Skill Forge Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Skill file reading time: Skill words = 1800, Reading speed (words/min) = 200 → **9.00 min**
- Token cost per skill load: Skill tokens = 2400, Price per 1M tokens (€) = 3 → **0.01 €**
- Skills fitting context: Context budget tokens = 60000, Tokens per skill = 2400 → **25.00 skills**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/skill-forge-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Skill library board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Skill file reading time** (min)
- **Token cost per skill load** (€)
- **Skills fitting context** (skills)
- **Reuse payback** (uses)
- **Monthly time saved** (hours/month)
- **Trigger precision** (%)
- **Eval pass rate** (%)
- **Maintenance load** (h/month)
- **Coverage of tasks** (%)
- **Example density** (examples/1000 words)
- **Version churn** (releases/year)
- **Team adoption** (users)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
