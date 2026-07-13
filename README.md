# Intellecta — Onboarding & Screening Funnel

Static frontend for the Intellecta AI-consultancy onboarding flow. Plain HTML/CSS/JS,
no build step — deployable to Vercel as-is (framework preset "Other", root directory `/`).

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Landing page. "Start Screening Call" links to the n8n-hosted intake form. |
| `call.html` | Embeds the ElevenLabs ConvAI widget, passes form data as dynamic variables, hands off to `results.html` when the call ends. |
| `results.html` | Polls the n8n results webhook until the transcript analysis + SOP are ready, then shows the ROI preview. |
| `booking.html` | Lists open slots from the n8n booking-availability webhook and confirms a booking via booking-confirm. |

`assets/styles.css` holds the shared design tokens (oklch palette, Zen Kaku Gothic New +
JetBrains Mono, Japanese-industrial motifs) used across all four pages.

## Backend

All dynamic behavior is powered by the n8n workflow **"Intellecta Screening & Assessment
Pipeline"** (not in this repo — lives on the n8n Cloud instance). See that workflow for:
intake form → Supabase writes, ElevenLabs post-call webhook → Claude Sonnet analysis + SOP
generation → Supabase writes, results webhook, and Google Calendar booking webhooks.

## `design-reference/`

The original Claude Artifact mockup used to derive the visual design (colors, type,
layout, copy). **Not deployable code** — it depends on a Claude.ai-only runtime
(`window.claude.complete`, custom `<x-dc>` elements) and is kept purely as a design
reference, not wired into the live site.

## Known follow-ups before go-live

- Confirm the ElevenLabs ConvAI widget's dynamic-variables attribute name and
  call-end event name against current ElevenLabs docs (see comments in `call.html`).
- Confirm Supabase and Google Calendar credentials are attached to the n8n workflow.
- Confirm the ElevenLabs agent's Data Collection fields and post-call webhook secret
  are configured to match what the n8n workflow expects.
