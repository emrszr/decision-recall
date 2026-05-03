# Decision Recall — Product Spec

## Summary

**Decision Recall** is a mobile-first app that surfaces relevant past decisions automatically at the moment a user is making a new one.

It is not a journal and not a note app. It is a personal reasoning memory.

---

## Problem

People make recurring decisions and forget the reasoning behind them.

The core problem is not just forgetting. It is this:

> When a similar situation appears again, the user does not know a relevant past decision exists — so they rethink everything from scratch.

Current tools like Notion, Obsidian, or Apple Notes can store notes, but they require the user to already know what to search for. Decision Recall removes that requirement.

---

## Target User

People who make recurring professional or personal decisions:

- Developers choosing libraries, tools, or architecture
- People comparing products before buying
- Freelancers deciding between clients or offers
- Individuals tracking life, career, or financial decisions

---

## Core Value Proposition

**Surface relevant past decisions before you have to ask.**

When a user starts a new decision, the app automatically shows past decisions on the same topic, alternatives they already evaluated, tradeoffs they accepted, and any conditions they set for revisiting.

---

## Core User Flow

### 1. Capture

User taps **New Decision** and answers a short structured form:

1. What are you deciding?
2. What options are you comparing?
3. Which option did you choose?
4. Why did you choose it?
5. What did you reject and why?
6. When should this be revisited? _(optional)_

Capture should take under 30 seconds for a simple decision.

### 2. Recall

As the user types a new decision title, the app searches past decisions semantically and surfaces the most relevant ones — before they finish filling in the form.

Example:

> User types: **"monitor"**
>
> App surfaces:
>
> - 6 months ago: _Didn't buy 32" — desk depth too small_
> - 2 months ago: _Chose USB-C hub over HDMI switch — laptop switching_
> - 1 year ago: _Rejected ultrawide — text clarity mattered more than screen size_

The user sees prior context immediately and can reuse, update, or override past reasoning.

### 3. Revisit

If the user set a revisit date, the app surfaces the old decision when that date arrives. The user reads the original reasoning and decides whether it still holds.

---

## MVP Features

**Decision capture** — structured form with title, options, chosen option, reasoning, optional risks and revisit date.

**Recall** — automatic semantic search triggered while typing a new decision. Also available as a standalone search.

**Decision list** — all saved decisions, most recent first, filterable by tag.

**Decision detail** — full view of a single decision including all options and rejection reasons.

**Revisit reminders** — local notification on the revisit date that opens the decision directly.

---

## Non-Goals (Version 1)

- Collaboration or sharing
- Calendar sync
- AI-generated summaries or recommendations
- Analytics or dashboards
- Web version

---

## Success Criteria

- User can capture a decision in under **30 seconds**
- At least one relevant past decision surfaces **without the user searching manually**
- User can read past reasoning and decide if it still applies in under **10 seconds**

---

## Phased Roadmap

| Phase          | Focus                                         |
| -------------- | --------------------------------------------- |
| 1 — MVP        | Capture + semantic recall + revisit reminders |
| 2 — Enrichment | Tags, related decisions, topic clusters       |
| 3 — Proactive  | "Similar decision detected" alerts            |
| 4 — AI Layer   | Summarization, auto-extraction from free text |
| 5 — Context    | Smart resurfacing by pattern and context      |
