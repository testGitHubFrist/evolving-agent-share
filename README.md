# evolving-agent

## Conversations die. Files don't.

**English** | [中文版](README.zh-CN.md)

![opening slide](images/p1.png)

Your AI coding assistant keeps making the **same mistake**. You corrected it last week — it apologized, fixed it, even thanked you. New session, same mistake again.

It's not a model problem. It's a **carrier problem**: your corrections live in the conversation, and conversations die.

This is a methodology for turning every correction into a file-backed rule that **intercepts the next occurrence** — so the assistant goes from "a new hire every session" to "sharper with every correction."

## The Three Pillars

| Pillar | What it means |
|---|---|
| **Rules with carriers** | Every correction lands in one of three carriers: a **pattern archive** (read before writing), **guardrails** (hooks + lint, enforced after writing), or **standing directives** (auto-injected every session, hard-capped at 8) |
| **Dual engines** | *Passive:* you push back → the rule gets filed → the guardrail blocks the next one. *Active:* it reviews itself daily, self-studies one topic a day, and alarms when its own routines silently die (dead man's switch, >25h) |
| **Everything verifiable** | "Written" means read-back verified. Every task leaves a paper trail: decision tables, progress stamps with window locks, four ledgers |

## Four Layers

![architecture overview](images/p2.png)

L1 personal (personality + mechanisms) · L2 workspace (evidence + ledgers) · L3 autopilot (grows while nobody watches) · L4 assets (pure files, copy-to-migrate). The deck walks through each layer, one slide per layer.

## The Loop

![the loop](images/p7.png)

Request → deliver → pushback → rule filed → guardrail intercepts the next one → sharper delivery. **Every turn around the loop, one less correction from you.**

## What makes it different

- **Closed-loop metrics nobody else tracks** — the industry measures AI *output*; this measures whether your *corrections stick*: rule-reflow rate (corrections → rules), pattern-hit rate, teaching decay
- **Runs while you sleep** — daily retro, morning self-study briefing, and a heartbeat watchdog that catches routines dying silently
- **Anti-Goodhart by design** — metrics observe, never target; no numbers to game
- **Channel-agnostic** — context lives in files, not sessions: ping it from chat, work in the IDE, switch tools without losing anything

## What's in this repo

| File | |
|---|---|
| `keynote.html` | 11-slide deck — open in a browser, `⌘⇧F` for fullscreen, arrow keys to navigate |
| `poster.html` | one-page architecture poster |

> GitHub doesn't render raw HTML — download and open locally. Slides are in Chinese; the diagrams are language-agnostic. An English deck is on the roadmap.

## Status

v0.1 — share edition. The full toolkit (installer, templates, lint rules, autopilot configs — clone and go) is being prepared for release.

## License

© 2026 · CC BY 4.0 — share and adapt with attribution.
