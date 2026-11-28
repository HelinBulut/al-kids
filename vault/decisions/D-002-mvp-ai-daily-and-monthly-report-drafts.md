---
schema_version: 1
kintsugi_version: 0.40.9
id: D-002
type: decision
slug: mvp-ai-daily-and-monthly-report-drafts
title: "MVP AI scope: daily report draft and monthly development report draft"
status: active
owner: owner
related:
  decisions: [D-001]
scope:
  scope_in: ["AI daily parent report draft from short or voice teacher notes, teacher approves before sharing", "AI monthly development report draft from recorded observations, source-linked, insufficient-data flags"]
  scope_out: ["AI announcement drafts", "parent-facing AI guidance (deferred to V2)", "admin AI Q&A"]
tags: [product, ai, mvp]
created_at: 2026-11-28T00:00:00Z
---

# D-002 — MVP AI scope: daily report draft and monthly development report draft

**Status:** Active
**Date:** 2026-11-28
**Decided by:** Helin (owner), via AskUserQuestion in session a45cf3ae
**Supersedes:** docs/decisions.md entry "2026-11-26 — AI: tek özellik, aylık rapor taslağı (`ai-report-draft`); günlük rapor ve duyuru AI'ı kaldırıldı" — only its removal of the daily report AI. Its guardrails (server-side only, name masking, no content logging, per-paragraph source references, human approval) stay binding.
**GitHub:** #3, #4

## Decision
The MVP contains two AI features:
1. Daily parent report draft from the teacher's short or voice notes. The teacher reviews and edits before anything reaches parents.
2. Monthly development report draft from recorded observations, with source references and explicit insufficient-data flags.

## Evidence
- Discovery scoring (#3, 2026-11-28): daily report AI scored 13/15, monthly draft 12/15 (product judgement, to be validated in pilot).
- Competitor AI is mostly text polishing (Famly Sidekick, Educa, Ovivio); no independent measured time-saving study was found (research-1 §A3.5, accessed 2026-11-28).

## Conditions (from legal consult, internal, not a lawyer's opinion — legal-review.md, 2026-11-28)
- No real child data to any foreign LLM/STT provider without a signed KVKK standard contract with that recipient and notification to the Authority within 5 business days.
- Enterprise/API terms with training disabled and written retention; child name replaced with a placeholder before the call.
- Health data (medication, allergies) never sent to AI.
- Teacher approval before parent delivery; "AI-assisted" label visible to parents.
- Voice: push-to-talk dictation only; audio deleted after transcription.

## Rejected alternatives
- **Monthly report draft only (keep 2026-11-26 decision)** — rejected by owner: teacher daily workload unchanged.
- **Decide daily AI after pilot** — rejected by owner.

## Consequences
- AI processing surface and cost grow; the conditions above become MVP acceptance criteria.
- MVP scope is still not finalised; stack re-evaluation is pending (owner, 2026-11-28).
