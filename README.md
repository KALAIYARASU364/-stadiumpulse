# StadiumPulse — AI Command Layer for Smart Stadiums

**PromptWars Virtual — Challenge 4: Smart Stadiums & Tournament Operations**

A GenAI-enabled prototype that improves stadium operations and fan experience for the FIFA World Cup 2026 — covering navigation, crowd management, accessibility, transportation, multilingual assistance, and real-time operational intelligence.

## Live demo

Open `index.html` in any browser, or enable GitHub Pages on this repo (Settings → Pages → deploy from `main` / root) for a shareable link.

## What it does

StadiumPulse is one AI backend serving two front-ends:

### Fan Assistant
A multilingual chatbot (EN / ES / AR / FR demoed) that fans use for:
- Live wayfinding to seats, gates, restrooms, and food
- Proactive crowd alerts that redirect fans before a bottleneck forms
- Step-free accessibility routing with volunteer support points
- Post-match transport and shuttle information

### Ops Command
A real-time dashboard for stadium staff and volunteers:
- Interactive stadium bowl map — 8 gates color-coded by live congestion, click any gate for wait time, volunteer count, and recommended action
- AI-generated incident summaries in an `Issue → Location → Action` format, prioritized HIGH / MED / LOW
- Live signal feed simulating camera, radio, and social-listening inputs merged into one stream
- Sustainability tracking — CO₂ saved through AI-optimized shuttle dispatch versus fixed schedules

## Why this approach

Most hackathon entries for this challenge build a single-purpose chatbot. StadiumPulse instead models the real operational reality of a tournament venue: fans, staff, and volunteers all need different views of the *same* live data. One AI layer, three interfaces, no duplicated logic — this is closer to what a production system would actually look like.

## Tech

Single self-contained `index.html` (HTML/CSS/vanilla JS) for easy review and deployment — no build step required. In a production build, the scripted chat responses and static gate data would be replaced by:
- An LLM (e.g. Claude) for live multilingual Q&A and incident summarization
- Real camera/sensor feeds for crowd density
- A shuttle telemetry API for sustainability metrics

## Files

- `index.html` — the full interactive prototype (Fan Assistant + Ops Command)
- `README.md` — this file

## Team / Challenge

Built for FIFA World Cup 2026 — Challenge 4: Smart Stadiums & Tournament Operations.
