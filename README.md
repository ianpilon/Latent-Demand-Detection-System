# Latent Demand Detection System

A model-agnostic multi-agent architecture for sensing invisible market pressure.

## Overview

This system uses a layered pipeline of specialized AI agents to detect **latent demand** — unmet needs that people express through frustration, workarounds, complaints, and behavioral shifts, but that no product currently addresses well.

The intelligence lives in the prompts, data flow, and orchestration logic — not in any specific model. Every agent calls a generic `llm_call()` function that can route to Claude, GPT, a local Llama/Mistral instance via Ollama, or anything with a text-in/text-out interface.

## Architecture

| Layer | Name | Purpose |
|-------|------|---------|
| **0** | Data Sources | Raw inputs from Reddit, Twitter/X, Hacker News, app reviews, patent filings, job postings, Google Trends, etc. No LLM needed — just scrapers, APIs, and RSS. |
| **1** | Collector Agents | Specialized agents that extract structured signals from raw data. Each answers: *"Is there friction, frustration, a workaround, or a complaint here?"* |
| **2** | Signal Store | A database (SQLite, Postgres, or JSON files) where all signals are timestamped, tagged by domain, and scored by intensity. |
| **3** | Analyst Agent | The brain. Runs periodically and looks for **convergence** — multiple independent signals pointing at the same unmet need. |
| **4** | Synthesizer Agent | Translates analysis into actionable weekly briefs with confidence scores and suggested next steps. |
| **5** | You | Read the brief, decide what to investigate, talk to real humans, and feed learnings back into the system. |

### Collector Agents (Layer 1)

- **Frustration Scanner** — Classifies social posts and reviews as complaint / workaround / wish / neutral
- **Failure Tracker** — Identifies products that failed despite addressing a real need
- **Environment Shift Monitor** — Detects when constraints are being removed (regulatory changes, cost shifts, new infrastructure)
- **Trend Spotter** — Detects rising interest through search volume, job postings, and behavioral data

## Key Design Principles

- **LLM as a swappable engine** — Collector agents can run on smaller/cheaper/local models. The analyst benefits from stronger reasoning. Mix and match.
- **Convergence over volume** — A single complaint is noise. Three different signal types pointing at the same domain is pressure.
- **Human-in-the-loop** — The system doesn't replace your judgment. It aims your empathy and points you toward the right conversations.
- **Start simple** — Minimum viable version: 1 collector, SQLite signal store, the analyst agent, and a brief sent to your email.

## Documentation

This repo provides two versions of the architecture documentation — same content, different audiences:

| File | Audience | Description |
|------|----------|-------------|
| [`agent-architecture.html`](agent-architecture.html) | Humans | Visual, styled page with color-coded layers, card layouts, and typographic hierarchy. Designed to be read in a browser. |
| [`agent-architecture-llm.html`](agent-architecture-llm.html) | AI Agents | Structured, monospace page using YAML-style key-value blocks. Embeds the full architecture as JSON-LD in `<script type="application/ld+json">`. Designed for LLM agents to fetch, parse, and reason over. Humans can still read it. |

The human page includes a `<link rel="alternate">` pointing to the agent version, so agents discovering one can find the other.

## License

MIT
