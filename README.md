# Angatu Guia — Design Engineering Case Study

**Photo of the box. Rules on the table.**

![Angatu Guia home — search and game collection](images/angatu-home.jpg)

![Angatu Guia — Catan quick guide, what is in the box](images/angatu-catan-guide.jpg)

Angatu Guia is a progressive web app for customers of Angatu, a board game
store and play space in Sorocaba, Brazil. A customer photographs a game box,
the app identifies the title in the store's collection, and returns a visual,
step-by-step guide generated from the game's official rulebook — saved so the
next table gets it instantly. If the game is not in the collection yet, the
scan adds it automatically.

**Live demo:** https://angatu-guia-v2.joao-cbc.workers.dev
**Author:** [João de Almeida](https://dealmeida.me) — Design Engineer
**Status:** Proof of concept in production use, V2 interface shipped December 2026

> This repository is a public case study. The production source code, client
> assets, internal planning documents, and credentials are intentionally not
> included.

## The problem

Board game cafés live on a simple friction: a table picks a game from hundreds
of titles, opens the box, and then someone has to teach the rules. Staff cannot
be at every table, and official rulebooks are written for completeness, not for
a group that wants to start playing in five minutes.

The opportunity: turn the box itself into the interface. Photograph it, get a
guide that reads like a visual assembly manual — what is in the box, how to set
up the table, how a turn works, how the game ends, and the mistakes first-time
players make.

## My role

Design Engineer — end to end: product concept, UX and visual design, frontend
implementation, server and AI pipeline, deployment, and iteration from real
usage. Built with AI-assisted development under my direction and review.

## What was built

- **Scan by photo, no QR code.** Camera, upload, or drag-and-drop; the image is
  compressed in the browser and identified by a vision model.
- **Disambiguation that respects editions.** Similar titles are different games
  ("Sushi Go!" is not "Sushi Go Party!"), and the same title can have many
  editions. The flow asks "which edition is yours?" with covers, year, player
  count, and duration instead of guessing.
- **Collaborative manual → guide → cache.** On first request, the system finds
  the official rulebook, converts it to markdown, generates a structured guide
  in Portuguese with an LLM, validates it against a schema, and caches it for
  everyone after.
- **A guide that looks like a deck of instruction cards.** Components as
  indexed cards, setup as numbered steps that name the pieces each step uses,
  turns and endgame as distinct panels, common mistakes, FAQ, and a chat that
  answers from the guide as context.
- **Dynamic collection.** New games scanned by customers join the catalog
  automatically, with metadata and official cover art from BoardGameGeek.
- **Installable PWA.** Manifest, icons, service worker, offline access to
  visited pages.

## Design

The V2 interface, "card table" (*mesa de cartas*), is built from the store's
real identity: the macaw blue table, card-stock surfaces, brand yellow/red/
green, Calistoga display type with Archivo for text and indexes, corner-indexed
cards, and the geometric macaw card-back. References came from player-aid
design and assembly manuals (IKEA/Dized): progressive disclosure, numbered
steps, "use this" chips per step.

Accessibility was verified, not assumed: axe-core with zero violations on home,
guide, and scan modal at desktop and mobile widths; full keyboard path with
visible focus; `prefers-reduced-motion` respected; text contrast at or above
4.5:1; no horizontal overflow from 320px to 1920px.

## Engineering

- **Frontend:** Astro with React islands, TypeScript, hand-written CSS design
  system (no UI framework).
- **Platform:** Cloudflare Workers + D1 (SQLite) + Workers AI, with an
  inference-provider fallback chain for vision and guide generation.
- **Pipeline:** rulebook discovery and validation (a fetched page must actually
  be that game's rules, not a catalog or 404 page), PDF/HTML to markdown
  conversion, structured generation with schema validation and normalization,
  adaptive retries with time budgets, and clean user-facing failure states.
- **Data:** games, guides, and cached manuals in D1; localized titles and
  aliases (the Brazilian "12 Rios" resolves to "12 Rivers") handled as data,
  not hacks.

See [ARCHITECTURE.md](./ARCHITECTURE.md) for the system flow and
[DESIGN-NOTES.md](./DESIGN-NOTES.md) for the design decisions.

## What this project demonstrates

Product design, frontend engineering, design systems, and applied AI in one
continuous process: framing a real business problem, designing the experience,
building the interface and the AI pipeline behind it, shipping to production,
and iterating from observed failures — truncated model responses, wrong
editions, localized titles, rulebook sources that were not rulebooks.

## Elsewhere

- Portfolio: https://dealmeida.me
- LinkedIn: https://www.linkedin.com/in/jojoao/
- GitHub: https://github.com/xiskg
