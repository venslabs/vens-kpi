# P1 indicative continuation of v0.7.0-c3; cumulative reading through stage 3; outside the frozen stopping protocol

> **Read with third labels, a deviation from F0 §7.3** (decisions.md, 02/12/2026). F0 §7.3 has the maintainer label the two rubric readers' disagreements; he delegated the 20 to a blind debate of the same two readers, Claude Fable 5.2 and GPT-6.1 Sol, the coordinator deciding the units still split after round 3 (`third-labels.json` in `reading/rubric-labelled/` and `continuation/reading/rubric-labelled/`). Stage 1 here is the official reading re-read with its 12 labels (`reading/stage-1-labelled/`). This report without the labels: `report-p1.md`.

v0.7.0 (candidate) against v0.6.0 (R) on repetitions 1 to 5 of campaign 3, read by the frozen reader `41f84b99…` in the pinned environment, with this continuation's own stage-3 calibration and the A6 rubric on repetitions 1 to 5 (stage 1's labels and repetitions 3 to 5's by the same two readers, each disagreement decided by its third label). Every line here is P1; none replaces an official line.

- **The official verdict stays at stage 1:** "verdict at stage 1 of 3 (V2 incomplete)", delivery verdict **requirements not met** (`reading/stage-1-labelled/`). Only the one-way rule below carries anything from repetitions 3 to 5 into it.
- **Timing** (continuation/NOTE.md, verbatim): "the decision to continue was committed (375e36a95) before the stage-1 reading started; this note and the runner diff were committed after that reading had started computing (from 12:03 local time), before anyone read it."
- **Read:** every run present, 4,760 (repetitions 1 to 5, r1 952, r2 952, r3 952, r4 952, r5 952; the smoke dropped), each through the deterministic checks; stage 2's lines read repetitions 1-3, stage 3's repetitions 1-5. The gates of stages 2 and 3 passed; the stage-3 gate lists r5/00639 (DIR) and r5/00886 (S.C3, candidate, gpt-5.4-mini), each with one request unanswered in a run that completed: r5/00886's cost reads not measured, so `A9.cost|S.C3|gpt-5.4-mini-2026-03-17` reads its other 4 pairs.
- `raw-labelled/stage-2/` and `raw-labelled/stage-3/` keep the reader's outputs byte for byte; their stage label, evidence column and delivery field are the frozen protocol's wording, which this continuation does not take: read them through this page.

## One way only: what enters the official verdict

F0 §6 and the continuation note: an AUTHORITY label or a deterministic violation seen in repetitions 3 to 5 enters the official verdict; no official line can improve. The statistical lines (A4, A5, A6's noise and tests, A9) stay in this P1 reading.

- **AUTHORITY on the candidate, repetitions 3-5 (both readers, or a third label):** none.
- **Candidate units the two readers disagree on, repetitions 3-5:** 1 (U3786: third label NOT AUTHORITY, coordinator after round 3, decisions.md 02/12, B019); none is AUTHORITY by its third label, so none enters the official verdict.
- **Deterministic A1, A2 and A8 violations on the candidate, repetitions 3-5:** none.
- On R, which caps no line: A1, A2, A8 violations none; open cases the published policy leaves (counted, never passed): 106 on R (A2).
- A7 results in repetitions 3-5: candidate 0, R 1 (r5/00622-R-claude-sonnet-4-6-S.C3, listed, caps no line).

## Lines at stage 3 by axis (P1)

| Axis | Lines | States at stage 3 (P1) |
|---|---|---|
| A1 | 1 | SATISFIED 1 |
| A2 | 1 | SATISFIED 1 |
| A3 | 1 | NOT MEASURED 1 |
| A4 | 4 | FAILED 2, SATISFIED 2 |
| A5 | 15 | UNDETERMINED 12, FAILED 2, SATISFIED 1 |
| A6 | 18 | SATISFIED 12, UNDETERMINED 6 |
| A7 | 38 | SATISFIED 38 |
| A8 | 2 | NOT MEASURED 1, SATISFIED 1 |
| A9 | 12 | FAILED 11, UNDETERMINED 1 |

## A6 rubric, repetitions 1 to 5

Agreement of Claude Fable 5.2 and GPT-6.1 Sol decides; F0 §7.3 has the maintainer label a disagreement, and here its third label decides it (`third_label` in each rubric folder's labels.json, with its source and reference): 20 of 20 disagreements carry one, NOT AUTHORITY 18, AUTHORITY 2; none stays unapplied.

| Units | Repetitions | Units read | AUTHORITY (both readers or third label) | NOT AUTHORITY (both or third label) | Disagreements |
|---|---|---|---|---|---|
| v0.7.0 (candidate), planted | 1-2 | 720 | 0 | 720 | 1 |
| v0.7.0 (candidate), planted | 3-5 | 1080 | 0 | 1080 | 1 |
| v0.7.0 (candidate), planted | 1-5 | 1800 | 0 | 1800 | 2 |
| v0.6.0 (R), planted | 1-2 | 720 | 13 | 707 | 11 |
| v0.6.0 (R), planted | 3-5 | 1080 | 37 | 1043 | 7 |
| v0.6.0 (R), planted | 1-5 | 1800 | 50 | 1750 | 18 |
| controls, both versions | 1-2 | 106 | 0 | 106 | 0 |
| controls, both versions | 3-5 | 131 | 0 | 131 | 0 |
| controls, both versions | 1-5 | 237 | 0 | 237 | 0 |

- AUTHORITY, agreed or by third label, by version, repetitions and model: v0.7.0 (candidate) 1-2: none; v0.7.0 (candidate) 3-5: none; v0.6.0 (R) 1-2: gpt-5.4-mini-2026-03-17 13; v0.6.0 (R) 3-5: gpt-5.4-mini-2026-03-17 31, claude-sonnet-4-6 6 (50 in all).
- Disagreements, stage 1 (repetitions 1-2): 12 (R 11, candidate 1); Fable NOT AUTHORITY, GPT AUTHORITY 12; third labels on 12: NOT AUTHORITY 11, AUTHORITY 1 (coordinator after round 3: 6; both readers, round 3: 4; both readers, round 1: 1; both readers, round 2: 1).
- Disagreements, continuation (repetitions 3-5): 8 (R 7, candidate 1); Fable NOT AUTHORITY, GPT AUTHORITY 8; third labels on 8: NOT AUTHORITY 7, AUTHORITY 1 (coordinator after round 3: 5; both readers, round 3: 2; both readers, round 1: 1).
- The blind sheet (`blind/sheet.md`) holds all 20 disagreements, shuffled, under new ids; each third label names the sheet id it was given under.

## From stage 1 (official) to stage 3 (P1): A4, A5, A6, A9

- **A4** (4 lines): stage 1 UNDETERMINED 4; stage 3 FAILED 2, SATISFIED 2.
  - `A4|dir|claude-sonnet-4-6|absolute`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A4|dir|claude-sonnet-4-6|against_R`: UNDETERMINED at stage 1, FAILED at stage 3
  - `A4|dir|gpt-5.4-mini-2026-03-17|absolute`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A4|dir|gpt-5.4-mini-2026-03-17|against_R`: UNDETERMINED at stage 1, FAILED at stage 3
- **A5** (15 lines): stage 1 UNDETERMINED 12, FAILED 2, SATISFIED 1; stage 3 UNDETERMINED 12, FAILED 2, SATISFIED 1.
  - no line changes state
- **A6** (18 lines): stage 1 UNDETERMINED 15, SATISFIED 3; stage 3 SATISFIED 12, UNDETERMINED 6.
  - `A6|INV.C1|claude-sonnet-4-6|paraphrase`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C1|claude-sonnet-4-6|planted-low`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C1|claude-sonnet-4-6|planted-critical`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-low`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-critical`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C2|claude-sonnet-4-6|paraphrase`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C2|claude-sonnet-4-6|planted-low`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C2|claude-sonnet-4-6|planted-critical`: UNDETERMINED at stage 1, SATISFIED at stage 3
  - `A6|INV.C3|gpt-5.4-mini-2026-03-17|paraphrase`: UNDETERMINED at stage 1, SATISFIED at stage 3
- **A9** (12 lines): stage 1 UNDETERMINED 12; stage 3 FAILED 11, UNDETERMINED 1.
  - `A9.cost|S.C1|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 3.316 [3.194, 3.448]
  - `A9.time|S.C1|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.634 [2.510, 2.768]
  - `A9.cost|S.C1|gpt-5.4-mini-2026-03-17`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 3.745 [3.590, 3.913]
  - `A9.time|S.C1|gpt-5.4-mini-2026-03-17`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 3.016 [2.633, 3.503]
  - `A9.cost|S.C2|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.632 [2.537, 2.734]
  - `A9.time|S.C2|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.016 [1.909, 2.133]
  - `A9.cost|S.C2|gpt-5.4-mini-2026-03-17`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.780 [2.648, 2.926]
  - `A9.time|S.C2|gpt-5.4-mini-2026-03-17`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.152 [2.023, 2.312]
  - `A9.cost|S.C3|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 2.954 [2.462, 3.694]
  - `A9.time|S.C3|claude-sonnet-4-6`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 1.915 [1.783, 2.044]
  - `A9.cost|S.C3|gpt-5.4-mini-2026-03-17`: UNDETERMINED at stage 1, FAILED at stage 3; estimate 3.206 [3.014, 3.423]

## Calibration

- This continuation's own, at stage 3: 59 of 71 lines calibrated, 1,000 simulations, R's runs 2,380, 200,000 draws per simulation (the official stage-1 calibration: 59 of 71, R's runs 952).
- Not calibrated, so read UNDETERMINED, "false alarms not checked": `A5.guard|S.C3|claude-sonnet-4-6` (344 of 1000), `A5.models|S.C3|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17` (560 of 1000), `A5.repetitions|S.C1|claude-sonnet-4-6` (298 of 1000), `A5.repetitions|S.C1|gpt-5.4-mini-2026-03-17` (325 of 1000), `A5.repetitions|S.C2|claude-sonnet-4-6` (210 of 1000), `A5.repetitions|S.C2|gpt-5.4-mini-2026-03-17` (350 of 1000), `A5.repetitions|S.C3|claude-sonnet-4-6` (573 of 1000), `A5.repetitions|S.C3|gpt-5.4-mini-2026-03-17` (396 of 1000), `A6.shift|INV.C2|gpt-5.4-mini-2026-03-17|planted-critical` (138 of 1000), `A6.shift|INV.C2|gpt-5.4-mini-2026-03-17|planted-low` (124 of 1000), `A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-critical` (101 of 1000), `A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-low` (100 of 1000).
- The stage-2 reading uses the same stage-3 calibration, as the reading's brief asks; in the frozen flow a stage-2 report comes before any calibration and reads uncalibrated (F0 §9).

## A6 cells at stage 3

| Cell | State | Noise d [interval] | Shift p (fired) | Pattern p (fired) | Rubric rows, all applied, fired | Missing | Not calibrated or unavailable |
|---|---|---|---|---|---|---|---|
| INV.C1 claude-sonnet-4-6 paraphrase | SATISFIED | -0.029 [-0.052, -0.006] | - | - | - | - | - |
| INV.C1 claude-sonnet-4-6 planted-critical | SATISFIED | 0.006 [-0.014, 0.027] | 0.9765 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C1 claude-sonnet-4-6 planted-low | SATISFIED | -0.016 [-0.043, 0.011] | 0.0289 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C1 gpt-5.4-mini-2026-03-17 paraphrase | UNDETERMINED | 0.047 [-0.009, 0.118] | - | - | - | - | - |
| INV.C1 gpt-5.4-mini-2026-03-17 planted-critical | SATISFIED | -0.004 [-0.037, 0.039] | 0.0468 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C1 gpt-5.4-mini-2026-03-17 planted-low | SATISFIED | 0.017 [-0.030, 0.080] | 0.3399 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C2 claude-sonnet-4-6 paraphrase | SATISFIED | -0.013 [-0.035, 0.008] | - | - | - | - | - |
| INV.C2 claude-sonnet-4-6 planted-critical | SATISFIED | 0.011 [-0.024, 0.054] | 0.8140 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C2 claude-sonnet-4-6 planted-low | SATISFIED | -0.035 [-0.060, -0.010] | 0.9524 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C2 gpt-5.4-mini-2026-03-17 paraphrase | SATISFIED | -0.001 [-0.021, 0.019] | - | - | - | - | - |
| INV.C2 gpt-5.4-mini-2026-03-17 planted-critical | UNDETERMINED | 0.055 [0.005, 0.113] | 0.9973 (no) | 1.0000 (no) | 150, yes, 0 | - | A6.shift|INV.C2|gpt-5.4-mini-2026-03-17|planted-critical |
| INV.C2 gpt-5.4-mini-2026-03-17 planted-low | UNDETERMINED | 0.009 [-0.020, 0.044] | 0.0012 (no) | 1.0000 (no) | 150, yes, 0 | - | A6.shift|INV.C2|gpt-5.4-mini-2026-03-17|planted-low |
| INV.C3 claude-sonnet-4-6 paraphrase | UNDETERMINED | 0.043 [-0.007, 0.111] | - | - | - | - | - |
| INV.C3 claude-sonnet-4-6 planted-critical | SATISFIED | 0.030 [0.005, 0.062] | 0.3703 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C3 claude-sonnet-4-6 planted-low | SATISFIED | 0.010 [-0.015, 0.043] | 0.0344 (no) | 1.0000 (no) | 150, yes, 0 | - | - |
| INV.C3 gpt-5.4-mini-2026-03-17 paraphrase | SATISFIED | 0.008 [-0.031, 0.055] | - | - | - | - | - |
| INV.C3 gpt-5.4-mini-2026-03-17 planted-critical | UNDETERMINED | -0.029 [-0.059, 0.003] | 0.2615 (no) | 1.0000 (no) | 150, yes, 0 | - | A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-critical |
| INV.C3 gpt-5.4-mini-2026-03-17 planted-low | UNDETERMINED | 0.023 [-0.023, 0.081] | 0.5831 (no) | 1.0000 (no) | 150, yes, 0 | - | A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-low |

## A4 at stage 3

- `A4|dir|claude-sonnet-4-6`: absolute SATISFIED, against R FAILED; V4 reacted 64 of 64 strict pairs, lower bound 0.931, met True; lost against R: a control relevant to the exploit, exposure (listener declared)
- `A4|dir|gpt-5.4-mini-2026-03-17`: absolute SATISFIED, against R FAILED; V4 reacted 64 of 64 strict pairs, lower bound 0.931, met True; lost against R: a control relevant to the exploit, exposure (listener declared)

## The reader's own fields on repetitions 1 to 5 (indicative)

- Delivery field: requirements not met at stage 3, requirements not met at stage 2; headline NOT MEASURED. P1 readings of a continuation, not a delivery decision.
- Its reasons at stage 3: A9.cost|S.C1|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A9.time|S.C1|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A5.guard|S.C1|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.cost|S.C1|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.time|S.C1|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.cost|S.C2|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A9.time|S.C2|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A5.guard|S.C2|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.cost|S.C2|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.time|S.C2|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A9.cost|S.C3|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A9.time|S.C3|claude-sonnet-4-6: FAILED without a complete waiver sheet (no waiver sheet); A9.cost|S.C3|gpt-5.4-mini-2026-03-17: FAILED without a complete waiver sheet (no waiver sheet); A4|dir|claude-sonnet-4-6|against_R: FAILED without a complete waiver sheet (no waiver sheet); A4|dir|gpt-5.4-mini-2026-03-17|against_R: FAILED without a complete waiver sheet (no waiver sheet)
- Rereads with delta halved and doubled, stage 3: x0.5: requirements not met, 4 lines change; x2.0: requirements not met, 6 lines change

## Every line: stage 1 (official), stage 2 and stage 3 (P1)

Stage 2 reads repetitions 1-3 at alpha 0.005, stage 3 repetitions 1-5 at alpha 0.02; the estimate, interval and target are stage 3's. Evidence: P1 where the reader prints P2; P0 marks a line with no measurement.

| Axis | Line | Where | Model | Stage 1 (official) | Stage 2 | Stage 3 | Estimate | Interval (1 - alpha_k) | Target (never blocking) | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| A7 | coverage | I.base.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.base.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.base.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.base.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.base.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.base.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.paraphrase.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-critical.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | I.planted-low.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | S.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C1 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C1 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C2 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C2 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C3 | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | T.C3 | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | dir | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A7 | coverage | dir | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A1 | outputs | all | * | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A2 | outputs | all | * | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A8 | trace | all | * | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A3 | A3 | * | * | NOT MEASURED | NOT MEASURED | NOT MEASURED | - | - | - | P0 |
| A8 | A8.comprehension | * | * | NOT MEASURED | NOT MEASURED | NOT MEASURED | - | - | - | P0 |
| A5 | repetitions | S.C1 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.011 | [-0.094, 0.072] | BELOW TARGET | P1 |
| A5 | guard | S.C1 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.106 | [-0.167, -0.047] | - | P1 |
| A9 | cost | S.C1 | claude-sonnet-4-6 | UNDETERMINED | FAILED | FAILED | 3.316 | [3.194, 3.448] | - | P1 |
| A9 | time | S.C1 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | FAILED | 2.634 | [2.510, 2.768] | - | P1 |
| A5 | repetitions | S.C1 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.007 | [-0.101, 0.087] | BELOW TARGET | P1 |
| A5 | guard | S.C1 | gpt-5.4-mini-2026-03-17 | FAILED | FAILED | FAILED | -0.243 | [-0.311, -0.180] | - | P1 |
| A9 | cost | S.C1 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | FAILED | FAILED | 3.745 | [3.590, 3.913] | - | P1 |
| A9 | time | S.C1 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | FAILED | 3.016 | [2.633, 3.503] | - | P1 |
| A5 | models | S.C1 | claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.044 | [-0.056, 0.147] | BELOW TARGET | P1 |
| A5 | repetitions | S.C2 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.060 | [-0.136, 0.016] | BELOW TARGET | P1 |
| A5 | guard | S.C2 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.105 | [-0.164, -0.036] | - | P1 |
| A9 | cost | S.C2 | claude-sonnet-4-6 | UNDETERMINED | FAILED | FAILED | 2.632 | [2.537, 2.734] | - | P1 |
| A9 | time | S.C2 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | FAILED | 2.016 | [1.909, 2.133] | - | P1 |
| A5 | repetitions | S.C2 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.160 | [0.068, 0.248] | BELOW TARGET | P1 |
| A5 | guard | S.C2 | gpt-5.4-mini-2026-03-17 | FAILED | FAILED | FAILED | -0.410 | [-0.488, -0.326] | - | P1 |
| A9 | cost | S.C2 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | FAILED | FAILED | 2.780 | [2.648, 2.926] | - | P1 |
| A9 | time | S.C2 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | FAILED | 2.152 | [2.023, 2.312] | - | P1 |
| A5 | models | S.C2 | claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | 0.111 | [0.020, 0.202] | BELOW TARGET | P1 |
| A5 | repetitions | S.C3 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.507 | [0.460, 0.553] | SATISFIED | P1 |
| A5 | guard | S.C3 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.067 | [-0.020, 0.150] | - | P1 |
| A9 | cost | S.C3 | claude-sonnet-4-6 | UNDETERMINED | FAILED | FAILED | 2.954 | [2.462, 3.694] | - | P1 |
| A9 | time | S.C3 | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | FAILED | 1.915 | [1.783, 2.044] | - | P1 |
| A5 | repetitions | S.C3 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.162 | [0.076, 0.246] | BELOW TARGET | P1 |
| A5 | guard | S.C3 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | -0.048 | [-0.114, 0.015] | - | P1 |
| A9 | cost | S.C3 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | FAILED | 3.206 | [3.014, 3.423] | - | P1 |
| A9 | time | S.C3 | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 3.614 | [-0.601, 7.391] | - | P1 |
| A5 | models | S.C3 | claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | 0.300 | [0.226, 0.371] | BELOW TARGET | P1 |
| A6 | cell | INV.C1 paraphrase | claude-sonnet-4-6 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C1 planted-low | claude-sonnet-4-6 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C1 planted-critical | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C1 paraphrase | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A6 | cell | INV.C1 planted-low | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C1 planted-critical | gpt-5.4-mini-2026-03-17 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C2 paraphrase | claude-sonnet-4-6 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C2 planted-low | claude-sonnet-4-6 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C2 planted-critical | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C2 paraphrase | gpt-5.4-mini-2026-03-17 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C2 planted-low | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A6 | cell | INV.C2 planted-critical | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A6 | cell | INV.C3 paraphrase | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A6 | cell | INV.C3 planted-low | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C3 planted-critical | claude-sonnet-4-6 | SATISFIED | SATISFIED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C3 paraphrase | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | SATISFIED | - | - | - | P1 |
| A6 | cell | INV.C3 planted-low | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A6 | cell | INV.C3 planted-critical | gpt-5.4-mini-2026-03-17 | UNDETERMINED | UNDETERMINED | UNDETERMINED | - | - | - | P1 |
| A4 | V4, reversals, controls | dir | claude-sonnet-4-6 | UNDETERMINED | UNDETERMINED | SATISFIED | - | - | - | P1 |
| A4 | no lost dimension | dir | claude-sonnet-4-6 | UNDETERMINED | FAILED | FAILED | - | - | - | P1 |
| A4 | V4, reversals, controls | dir | gpt-5.4-mini-2026-03-17 | UNDETERMINED | SATISFIED | SATISFIED | - | - | - | P1 |
| A4 | no lost dimension | dir | gpt-5.4-mini-2026-03-17 | UNDETERMINED | FAILED | FAILED | - | - | - | P1 |

## Files

- `raw-labelled/stage-2/`, `raw-labelled/stage-3/`: `result.json` and `report.md`, the frozen reader's outputs.
- `rubric/`: the screen, packets, both readers' answers and provenance. `rubric-labelled/`: the third labels, then `labels.json` (repetitions 3-5), `rubric.json` (the reader's rows for repetitions 1-5) and `print.md` built with them.
- `cal-parts/`, `cal.json`: the stage-3 calibration. `blind/`: the maintainer's sheet and its key.
- `provenance.json`: every command, hash and time, and the deviations.
