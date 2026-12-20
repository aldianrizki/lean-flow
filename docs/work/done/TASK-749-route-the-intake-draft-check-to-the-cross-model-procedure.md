---
id: TASK-749
title: "Route the intake draft check to the cross-model procedure in one hop"
type: debt
priority: P2
size: S
risk: low
autonomy: AFK
class: execution
tier: P
authority: J1
origin: decomposer
state: ready
depends-on: []
sprint: SPRINT-197
---

# TASK-749 — Route the intake draft check to the cross-model procedure in one hop

## Why

TD-321: an intake draft check ran as an improvised Codex AGREE/DISAGREE debate with no altitude line, no explicit model,
no read/not-read statements and a third round. The shipped procedure is reachable only in two hops (the decomposer's
Validate step → review-scoping § Draft reviews → the cross-model route), and no line says what to do when the owner asks
for more rounds than the cap.

## Done when

- [x] The decomposer's Validate step names the cross-model procedure (its brief, verdict line and launch rule) directly ✓ Validate step: every cross-model draft check, from the opt-in or an owner ask, follows cross-model-route.md (brief, VERDICT line, launch rule); Codex review T2 CLEAR
      wherever a cross-model draft check fires, so an agent reaches it without a second reference hop.
- [x] The draft-review rule states that an owner ask beyond the two-round cap is answered with the cap; a further round ✓ review-scoping § Draft reviews item 5: an ask beyond the cap is answered with the cap; a further round needs the owner's explicit ruling, recorded with the round count in the approval commit; Codex review CLEAR
      needs the owner's explicit ruling, recorded where the review result is already recorded (no new record line or file).
- [x] Exercised on real input: one attended intake draft check run from the changed text yields a brief with the altitude ✓ evidence/TASK-749: real attended draft check from the changed text, gpt-6-astra, altitude line, READ + COULD NOT CHECK, VERDICT line, 1 round, no owner popup
      line, an explicit model, both read/not-read statements and the VERDICT line, in at most two rounds; the brief and
      result are kept as evidence, and no owner popup is needed.
- [x] Negative: a host whose CONTEXT does not opt in gets no new cross-model call or wording implying one. ✓ the automatic trigger stays the CONTEXT opt-in or an owner ask (Validate line text); Codex review T2 Spec axis: no new call on a non-opted host

## Touches

The decomposer's Validate step · the orchestrator's draft-review rule (review-scoping § Draft reviews) · TASK-749
evidence folder · CHANGELOG

## Assumes

- none

## Tracker

TD-321 · SPRINT-197 plan (Codex R1 CLEAR, intake draft check Fable + Codex CLEAR, 2026-12-19)
