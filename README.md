# Facet

**SEO for your professional self in the age of AI search.**

Recruiters stopped searching with keywords and started searching with meaning. Sourcing engines convert every profile into an embedding and rank by similarity to a role. People stopped clicking blue links and started asking ChatGPT, Claude, and Perplexity "who are the best people working on X," and the model names a handful of names. You are in that paragraph or you are invisible.

Facet is Generative Engine Optimization (GEO) applied to a person instead of a web page. It simulates how recruiter AIs and LLMs perceive, rank, and describe you across your public footprint, scores your discoverability for the specific roles you target, tells you exactly what to change, and generates the fixes.

> This repo is a public overview. The application source is private. Live product and demo access on request.

## What it does

- **Discoverability score** per target role, from a deterministic scoring engine. Every score is explainable: measured vs modeled is always labeled, and the LLM polishes prose only, never numbers.
- **Recruiter-AI simulator**: ranks you against curated peer pools the way a modern sourcing engine would, with an eligibility audit.
- **LLM mention simulator**: checks whether ChatGPT, Claude, Perplexity, and Gemini would name you for a given query, and why.
- **Ingestion with provenance**: every fact carries its source and a confidence score. No fabricated credentials, no hidden text, no prompt-injection payloads.
- **Recommendations feed**: concrete fixes generated per role, each with a reason attached.

## Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript (strict) |
| Styling / motion | Tailwind v4 (CSS-first tokens), shadcn/ui, motion, GSAP + Lenis |
| Data | Drizzle ORM, Postgres / PGlite, pgvector |
| Embeddings | transformers.js (MiniLM) in-process |
| AI engines | Anthropic (Claude, `claude-opus-4-8`), OpenAI, Perplexity, Gemini |
| Scoring | Deterministic engine, evaluated with a dedicated eval harness |
| State / data fetching | TanStack Query, Zustand |
| Payments / analytics | Stripe, PostHog (consent-first, Consent Mode v2) |

## Design principles

Quality bar: Legora, Linear, Stripe, Vercel, Mercury, Apple. Motion is the product's personality: numbers count up with tabular figures, entrances spring, nothing hard-cuts, and everything honors `prefers-reduced-motion`.

## Ethics

Facet improves real signal. It never fabricates credentials, never produces hidden text or prompt-injection payloads, and never games detection. Simulated results are labeled modeled; captured answers are labeled measured.

## Links

- Author: [Emanuel Annvik](https://github.com/emanuelannvik)
- Contact: emanuel.annvik@gmail.com
