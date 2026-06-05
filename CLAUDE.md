# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Decision Recall** is a mobile-first app that surfaces relevant past decisions automatically when a user is making a new one. It is a personal reasoning memory — not a note app or journal. The core insight: users don't know a relevant past decision exists, so they can't search for it. The app removes that requirement via semantic search.

See `docs/spec.md` for the full product specification.

## Stack

| Layer    | Technology        |
| -------- | ----------------- |
| Mobile   | Flutter           |
| Backend  | Node.js + Express |
| Database | PostgreSQL        |
| AI       | Claude API        |

## Architecture Intent

The system has two main parts:

**Flutter mobile app** — captures structured decisions (title, options, chosen option, reasoning, rejections, optional revisit date) and triggers semantic recall as the user types. Also handles local notifications for revisit reminders.

**Node.js + Express backend** — stores decisions in PostgreSQL, generates and stores embeddings via the Claude API, and handles semantic search queries by comparing embeddings at query time.

The recall flow is: user types a new decision title → backend runs semantic similarity search against stored decision embeddings → returns ranked past decisions before the user finishes the form.

## MVP Scope

Phase 1 features only: decision capture, semantic recall, decision list/detail views, and revisit reminders via local notifications. Collaboration, calendar sync, AI summaries, and a web version are explicitly out of scope for v1 (see `docs/spec.md` Non-Goals).

## Code Structure

The project is in early development. As code is added, it will be organized under directories for the Flutter app and the Node.js backend. `docs/spec.md` is the authoritative product spec.
