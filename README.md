# Lead Follow-Up Blueprint

A follow-up operating system that runs on your machine, drafts in your voice, and never sends anything without you.

Why does most AI output feel generic? Because the AI has no idea who you are. No idea what you sell. No idea how you sound. This repo fixes that: you give it your business knowledge, your lead data, and your real voice. It gives you follow-up drafts that answer what each lead actually asked.

You don't need to move your CRM. Maybe you don't even need a CRM. A Sheet, a CSV, an inbox export, or your existing CRM is enough.

## How it works: three layers

```
raw_data/            LAYER 1 — your knowledge (you fill this in)
  business/            who you are, what you sell: positioning, offer, showcases
  lead_sources/        where your leads live: CSV / Excel / exports
  voice/               how you sound: real emails, real conversations
config/              your CRM credentials (gitignored, never leaves your machine)

integrations/        LAYER 2 — code that pulls your leads into the data lake
  gohighlevel/         GoHighLevel pull (cron-friendly; more integrations plug in here)
data_lake/           the unified view: every lead, one profile, wherever it came from

app/                 LAYER 3 — dashboard + review deck (approve, edit, teach)
```

## Quickstart: four steps

1. **Open Claude Cowork** (or Claude Code) in this folder. `CLAUDE.md` tells the AI how to operate everything, so you don't need to touch the code.
2. **Start gathering your information.** Drop your business info, lead exports, and voice samples into `raw_data/`. Each folder has a README telling you what goes in. This is the step nobody can do for you.
3. **Run it and let AI draft for you.** Ask the AI: "pull my leads", then "draft follow-ups", then "start the dashboard". Review at http://localhost:8787/app/.
4. **Refine and make it actually yours.** Edit drafts in the review deck. Every edit teaches the system your voice, and it redrafts better next round.

## What it deliberately does NOT do

It stops before sending. That's not a limitation. That's the feature. Your name is on that email: you review, you edit, you send, from wherever you normally send. Once you trust the drafts, approving takes seconds.

## Requirements

Python 3. No packages, no cloud, no external services. Your leads, your voice, and your drafts stay on your machine.
