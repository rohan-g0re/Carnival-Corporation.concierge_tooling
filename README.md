# Compass

<p align="center">
  <img src="docs/img/cover.jpg" alt="Compass cover" width="560">
</p>

**Meridian Line** is a premium cruise line demo. Compass is its booking experience: a conversational agent that renders real UI components inside the chat (cruise tiles with live sailing dates, fare pickers, itinerary views, comparison tables, checkout handoff) instead of directing guests through a multi-page filter funnel.

## Architecture

<p align="center">
  <img src="docs/img/architecture.png" alt="Compass architecture" width="820">
</p>

Next.js 14 frontend and FastAPI backend. A Gemini function-calling loop picks tools; search, near-miss alternatives and pricing are computed in the tools, not generated in model prose. Tool results become typed component descriptors that the frontend renders through a registry map. Session state is in-memory on the server, mirrored in `sessionStorage`.

## What it does

- **One conversation holds the planning session.** No back button and no lost draft.
- **Chat that renders UI.** Tiles, fare and stateroom steps, comparison tables and a checkout handoff card instead of prose.
- **Up to five parallel booking drafts.** Switch by naming them ("the Alaska one"); ambiguity produces a "which one?" card.
- **Date-aware search.** Exact matches first, then labelled near-miss alternatives, never an empty result.
- **Draft-held pricing.** The agent quotes the draft total, not the catalog base price.
- **Voice parity.** The same flow runs over an OpenAI Realtime relay, bridged through `/action`.

## Demo flows

Three rehearsed flows: "October in Alaska", "Back before Dec 28" and "The Alaska Juggler". See `docs/demo/demo-runbook.md` for how to run them.

Set `LLM_MODE=stub` to run without API keys. Photography credits are in `frontend/public/images/CREDITS.md`.
