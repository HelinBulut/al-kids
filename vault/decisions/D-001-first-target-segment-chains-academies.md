---
schema_version: 1
kintsugi_version: 0.40.9
id: D-001
type: decision
slug: first-target-segment-chains-academies
title: "First target segment: multi-branch preschool chains and academies"
status: active
owner: owner
scope:
  scope_in: ["multi-branch preschool chains with a central academy", "academy plan delivery to branches", "monthly report review loop"]
  scope_out: ["single independent schools as the primary design target for the first release"]
tags: [product, segment, mvp, discovery]
created_at: 2026-11-28T00:00:00Z
---

# D-001 — First target segment: multi-branch preschool chains and academies

**Status:** Active
**Date:** 2026-11-28
**Decided by:** Helin (owner), via AskUserQuestion in session a45cf3ae
**GitHub:** #3, #4

## Decision
The first target customer of AL KIDS is multi-branch preschool chains with a central academy. Academy features (plan delivery to branches/classes, monthly development report review and revision loop) are candidates for the first release, not deferred.

## Evidence
- No Turkish competitor found offers academy-authored plans pushed to branches plus a report review/approval loop (research-1 §B1.5, accessed 2026-11-28). Minnak has a cross-branch owner summary; Minik İz has a super admin excluded from its public overview.
- Basic features are commoditised and cheap in Turkey: Minnak ₺399/student/year, Minimini 20 TL/user/month, Kreş Cepte ₺1.999,99/month (research-1 §A1, accessed 2026-11-28).

## Rejected alternatives
- **Single independent schools first** — rejected: smaller MVP, but direct price competition with commoditised Turkish apps and no use of the academy differentiator.
- **Decide by pilot institution type** — rejected: the owner chose the segment explicitly.

## Consequences
- MVP scope (#4) keeps academy plan delivery and report review as competitive-advantage candidates.
- Single schools remain supported (existing PO decision 8 in docs/decisions.md, 2026-11-26: academy module is optional; approval can be assigned to an authorised school-management user).
- MVP scope is NOT finalised by this decision; legal review (data residency) and the owner's approval are pending.
