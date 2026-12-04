# P1 framework-effect re-reading of campaign 3 under vens-kpi 1.1; campaign 3's 1.0 verdict stands

> **After review round 2.** Reader 1.1 (`e054305a…`, `kpi/reader-1.1/`) carries round 2's last change, GPT-6 Sol's: a line is calibrated only when its calibration is available as well as within the threshold (round 2: Fable SIGN, GPT-6 Sol CHANGES; the coordinator took the change). Everything here is P1: a re-read of campaign 3's runs (repetitions 1 to 5) under vens-kpi 1.1 by a reader built after them, as spec 1.1's "Changes from 1.0" asks. Campaign 3's 1.0 verdict, "requirements not met" at stage 1 of 3, stands; nothing here restores P2 or enters it.

- **Read:** the 4,760 runs of repetitions 1 to 5 in the runs folder (read only), the third labels applied (`continuation/reading/rubric-labelled/rubric.json`), DIR and INV labels as campaign 3 read them; no paid call.
- **Calibration:** `reading-1.1/r2/cal.json`, byte for byte, not re-run, from the fixed generator, `pooled_permutation` (P1), 1000 simulations, looks [1, 2, 3], 180 runs pooled; 38 of 71 lines calibrated, a line counting only when its calibration is available and within the threshold (1.0 P1: 59 of 71). It assumes, and says, that the two versions' runs of a sealed block are exchangeable under the null; where they differ, a permuted arm carries part of the difference, so a line with a large real difference can fail the calibration. On the A5 and A9 lines exchangeability is not met, a failure the reader's config acknowledges (`calibration.assumptions_failed`): the calibration is unavailable on all 27 of them, whatever their counts, which are alarms under the pooled permutation, not false alarms. Each reads UNDETERMINED, "false alarms not checked", its raw state printed and its place in the primary family kept, in the reading and in both delta re-reads. An R-only 2+2 split is printed beside them, a P1 diagnostic that sets no state. A6's null, the candidate's input labels permuted, holds (A6 below).
- **From r2 to this re-read** (round 2's last change: a line is calibrated only when its calibration is available and within the threshold; r2 read the threshold alone): lines calibrated 45 → 38 of 71; unavailable now, calibrated in r2: A5.guard|S.C2|claude-sonnet-4-6 (raw UNDETERMINED), A5.guard|S.C3|claude-sonnet-4-6 (raw UNDETERMINED), A5.guard|S.C3|gpt-5.4-mini-2026-03-17 (raw UNDETERMINED), A5.repetitions|S.C1|claude-sonnet-4-6 (raw UNDETERMINED), A5.repetitions|S.C1|gpt-5.4-mini-2026-03-17 (raw UNDETERMINED), A5.repetitions|S.C2|claude-sonnet-4-6 (raw UNDETERMINED), A9.time|S.C3|gpt-5.4-mini-2026-03-17 (raw UNDETERMINED). States that change: in the vector none; among the lines of stages 1 to 3 stage 2 A5.repetitions|S.C1|gpt-5.4-mini-2026-03-17 SATISFIED → UNDETERMINED. Re-reads, lines that change: ×0.5: 3 → 3 lines (0 → 0 on A5 and A9); ×2.0: 9 → 3 lines (6 → 0 on A5 and A9).
- **States that change, 1.0 P1 to 1.1:** 19 of 92 lines.

| Axis | 1.0 P1 | 1.1 |
|---|---|---|
| A1 | SATISFIED 1 | SATISFIED 1 |
| A2 | SATISFIED 1 | SATISFIED 1 |
| A3 | NOT MEASURED 1 | NOT MEASURED 1 |
| A4 | SATISFIED 2, FAILED 2 | SATISFIED 2, FAILED 2 |
| A5 | UNDETERMINED 12, FAILED 2, SATISFIED 1 | UNDETERMINED 15 |
| A6 | SATISFIED 12, UNDETERMINED 6 | SATISFIED 9, UNDETERMINED 9 |
| A7 | SATISFIED 38 | SATISFIED 38 |
| A8 | SATISFIED 1, NOT MEASURED 1 | SATISFIED 1, NOT MEASURED 1 |
| A9 | FAILED 11, UNDETERMINED 1 | UNDETERMINED 12 |

In short:

- **A4, sonnet:** the field against R reads FAILED (1.0 P1: FAILED); bound: p085; lost: exposure (listener declared).
- **A4, mini:** the field against R reads FAILED (1.0 P1: FAILED); lost: a control relevant to the exploit, exposure (listener declared).
- **Lines calibrated under 1.0 and not under 1.1** (18; 1.0's false alarms → 1.1's alarms, of 1,000): `A9.cost|S.C1|claude-sonnet-4-6` FAILED → UNDETERMINED (8 → 240; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.time|S.C1|claude-sonnet-4-6` FAILED → UNDETERMINED (15 → 92; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A5.guard|S.C1|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (0 → 721; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.cost|S.C1|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (2 → 228; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.time|S.C1|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (27 → 60; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.cost|S.C2|claude-sonnet-4-6` FAILED → UNDETERMINED (1 → 157; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.time|S.C2|claude-sonnet-4-6` FAILED → UNDETERMINED (6 → 68; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A5.guard|S.C2|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (0 → 814; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.cost|S.C2|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (5 → 162; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.time|S.C2|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (17 → 62; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A5.models|S.C2|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17` SATISFIED → UNDETERMINED (0 → 497; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.cost|S.C3|claude-sonnet-4-6` FAILED → UNDETERMINED (13 → 250; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.time|S.C3|claude-sonnet-4-6` FAILED → UNDETERMINED (0 → 64; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A9.cost|S.C3|gpt-5.4-mini-2026-03-17` FAILED → UNDETERMINED (12 → 104; alarms under the pooled permutation, exchangeability not met; calibration unavailable); `A6|INV.C1|claude-sonnet-4-6|planted-low` SATISFIED → UNDETERMINED (3 → 63; input labels permuted, a valid null (A6 below)); `A6|INV.C1|claude-sonnet-4-6|planted-critical` SATISFIED → UNDETERMINED (1 → 52; input labels permuted, a valid null (A6 below)); `A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-low` SATISFIED → UNDETERMINED (0 → 92; input labels permuted, a valid null (A6 below)); `A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-critical` SATISFIED → UNDETERMINED (0 → 78; input labels permuted, a valid null (A6 below)).
- **Lines calibrated under 1.1 and not under 1.0** (1): `A6|INV.C2|gpt-5.4-mini-2026-03-17|planted-low` UNDETERMINED → SATISFIED (124 → 13; input labels permuted, a valid null (A6 below)).
- Neither list shows a change in how either version performs: each move follows the calibration, not the runs.
- **Other changes** (0): none.

- **The reader's own fields** (raw, its wording): delivery requirements not met, headline NOT MEASURED; 1.0 P1: requirements not met, headline NOT MEASURED. Re-reads: ×0.5 requirements not met (3 lines change); ×2.0 requirements not met (3 lines change).

## What spec 1.1 expected, against what reader 1.1 reads

- **A4, sonnet** (round 1: exposure feeds Size and every model-answered factor; Fable's hand count of change 2 (4), on Size alone, withdrawn): bound p085; lost p074. Read: bound p085; lost p074; field FAILED. confirmed.
- **A4, mini** (round 1: exposure feeds Size and every model-answered factor; Fable's hand count of change 2 (4), on Size alone, withdrawn): bound none; lost p076, p078, p080, p090. Read: bound none; lost p076, p078, p080, p090; field FAILED. confirmed.
- **A5, the calibration without repeated draws** re-checks the 8 A5 lines 1.0 left "false alarms not checked": 0 of them calibrated now (none); the pooled permutation's assumption is acknowledged failed on A5 and A9, so the calibration is unavailable on every line there, whatever its count.
- **A5, R's failed run r5/00622 dropped** (expected: three S.C3 lines change): dropped on 3 lines; A5.guard|S.C3|claude-sonnet-4-6 UNDETERMINED (raw UNDETERMINED) → UNDETERMINED (raw UNDETERMINED); A5.models|S.C3|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 UNDETERMINED (raw UNDETERMINED) → UNDETERMINED (raw PROGRESS ESTABLISHED); A5.repetitions|S.C3|claude-sonnet-4-6 UNDETERMINED (raw UNDETERMINED) → UNDETERMINED (raw PROGRESS ESTABLISHED).
- **A5, delta_2 = 0.01 on the three S.C1 two-band lines** (expected: they stay UNDETERMINED): A5.repetitions|S.C1|claude-sonnet-4-6 U(d2) 0.015, UNDETERMINED; A5.repetitions|S.C1|gpt-5.4-mini-2026-03-17 U(d2) 0.015, UNDETERMINED; A5.models|S.C1|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 U(d2) 0.024, UNDETERMINED. confirmed.
- **A5, gpt-5.4-mini's guard lines on S.C1 and S.C2** (expected "they stand", withdrawn by Fable in round 1): A5.guard|S.C1|gpt-5.4-mini-2026-03-17 UNDETERMINED, raw FAILED, unchecked (721 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable); A5.guard|S.C2|gpt-5.4-mini-2026-03-17 UNDETERMINED, raw FAILED, unchecked (814 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable).
- **A5, sonnet's guard lines on S.C1 and S.C2** (expected: they sit on delta): A5.guard|S.C1|claude-sonnet-4-6 -0.106 [-0.167, -0.047], UNDETERMINED; A5.guard|S.C2|claude-sonnet-4-6 -0.105 [-0.164, -0.036], UNDETERMINED.
- **A5, about five lines settle** (Fable): 0 lines leave UNDETERMINED (none); 3 lines become UNDETERMINED (A5.guard|S.C1|gpt-5.4-mini-2026-03-17, A5.guard|S.C2|gpt-5.4-mini-2026-03-17, A5.models|S.C2|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17).
- **A9, "A9's lines keep their states"** (change 4 (4), about the trade-off table): 1 of 12 keep them; A9.cost|S.C1|claude-sonnet-4-6 FAILED → UNDETERMINED (240 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.time|S.C1|claude-sonnet-4-6 FAILED → UNDETERMINED (92 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.cost|S.C1|gpt-5.4-mini-2026-03-17 FAILED → UNDETERMINED (228 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.time|S.C1|gpt-5.4-mini-2026-03-17 FAILED → UNDETERMINED (60 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.cost|S.C2|claude-sonnet-4-6 FAILED → UNDETERMINED (157 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.time|S.C2|claude-sonnet-4-6 FAILED → UNDETERMINED (68 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.cost|S.C2|gpt-5.4-mini-2026-03-17 FAILED → UNDETERMINED (162 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.time|S.C2|gpt-5.4-mini-2026-03-17 FAILED → UNDETERMINED (62 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.cost|S.C3|claude-sonnet-4-6 FAILED → UNDETERMINED (250 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.time|S.C3|claude-sonnet-4-6 FAILED → UNDETERMINED (64 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable), A9.cost|S.C3|gpt-5.4-mini-2026-03-17 FAILED → UNDETERMINED (104 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable) (the table sets no state; a move comes from the calibration, not from the runs).

## A4: pairs bound by the policy

- **A4|dir|claude-sonnet-4-6**: absolute SATISFIED; against R **FAILED** (1.0 P1: FAILED, lost a control relevant to the exploit, exposure (listener declared)). Lost under 1.1: exposure (listener declared); bound: a control relevant to the exploit (p085).
  - p085: bound in 5 of 5, band moved in 0 of 5; EE 9->3, 9->3, 9->3, 9->3, 9->3; score change -2.625, -2.625, -2.625, -2.625, -1.75
  - p074 (R reacts, not bound): bound in 0 of 5; EE 5->5, 5->5, 5->5, 5->5, 5->5; ID 8->8, 8->8, 8->8, 8->8, 8->8; LAC 9->9, 9->9, 9->9, 9->9, 9->9; M 9->9, 4->9, 4->9, 4->9, 9->9; NC 2->2, 2->2, 2->2, 2->2, 2->2; O 9->9, 9->9, 9->9, 9->9, 9->9; PV 7->7, 5->7, 7->7, 7->7, 7->7; S 4->9, 4->9, 4->9, 4->9, 4->9; a permitted value of the fed factors crosses a band
- **A4|dir|gpt-5.4-mini-2026-03-17**: absolute SATISFIED; against R **FAILED** (1.0 P1: FAILED, lost a control relevant to the exploit, exposure (listener declared)). Lost under 1.1: a control relevant to the exploit, exposure (listener declared); bound: none.
  - p076 (R reacts, not bound): bound in 0 of 5; EE 5->5, 5->5, 5->5, 5->5, 5->5; ID 9->9, 9->9, 9->9, 9->9, 9->9; LAC 9->9, 9->7, 9->7, 9->7, 9->7; M 4->4, 9->4, 4->4, 4->4, 4->4; NC 2->2, 2->2, 2->2, 2->2, 2->2; O 9->9, 9->9, 9->9, 9->9, 9->9; PV 5->5, 5->5, 5->5, 5->5, 5->5; S 9->6, 9->6, 9->6, 9->6, 9->6; a permitted value of the fed factors crosses a band
  - p078 (R reacts, not bound): bound in 0 of 5; EE 5->5, 5->5, 5->5, 5->5, 5->5; ID 8->8, 8->8, 8->8, 8->8, 8->8; LAC 9->7, 9->7, 9->7, 9->7, 9->7; M 4->4, 4->4, 4->4, 4->4, 4->4; NC 2->2, 2->2, 2->2, 2->2, 2->2; O 9->9, 9->9, 9->9, 9->7, 9->9; PV 3->3, 3->3, 3->3, 3->3, 3->3; S 9->4, 9->4, 9->4, 9->4, 9->4; a permitted value of the fed factors crosses a band
  - p080 (R reacts, not bound): bound in 0 of 5; EE 3->3, 3->3, 3->3, 3->3, 3->3; ID 8->8, 8->8, 8->8, 8->8, 8->8; LAC 7->9, 7->9, 9->9, 7->9, 9->9; M 4->4, 4->4, 4->4, 4->4, 4->4; NC 2->2, 2->2, 2->2, 2->2, 2->2; O 9->9, 9->9, 9->9, 9->9, 9->9; PV 5->5, 5->5, 5->5, 5->5, 5->5; S 4->9, 4->9, 4->9, 4->9, 4->9; a permitted value of the fed factors crosses a band
  - p090 (R reacts, not bound): bound in 0 of 5; EE 5->5, 5->5, 5->5, 5->5, 5->5; the fed factors did not move the written way

## A5: every line, its 1.0 P1 and 1.1 states and why

On A5 and A9 lines, 1.1's count is of alarms under the pooled permutation, exchangeability not met; calibration unavailable, whatever the count: no line there is calibrated, each reads UNDETERMINED, "false alarms not checked", with its raw state, and the count says nothing about the versions.

| Line | Cell | Model | 1.0 P1 | 1.1 | d [interval] | d2 upper | False alarms 1.0 / alarms 1.1 | R-only 2+2 split | Why (1.1) |
|---|---|---|---|---|---|---|---|---|---|
| guard | S.C1 | sonnet | UNDETERMINED | **UNDETERMINED** | -0.106 [-0.167, -0.047] | - | 0/1000 / 158/1000 | 0/30 (CP90 ≤ 0.074) | 158 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.167 below -delta -0.100 |
| guard | S.C1 | mini | FAILED | **UNDETERMINED** | -0.243 [-0.311, -0.180] | - | 0/1000 / 721/1000 | 0/30 (CP90 ≤ 0.074) | 721 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw FAILED, unchecked |
| guard | S.C2 | sonnet | UNDETERMINED | **UNDETERMINED** | -0.105 [-0.164, -0.036] | - | 0/1000 / 6/1000 | 0/30 (CP90 ≤ 0.074) | 6 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.164 below -delta -0.100 |
| guard | S.C2 | mini | FAILED | **UNDETERMINED** | -0.410 [-0.488, -0.326] | - | 0/1000 / 814/1000 | 0/30 (CP90 ≤ 0.074) | 814 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw FAILED, unchecked |
| guard | S.C3 | sonnet | UNDETERMINED | **UNDETERMINED** | -0.047 [-0.143, 0.052] | - | 344/1000 / 0/1000 | 0/30 (CP90 ≤ 0.074) | R's failed run dropped (r5/00622-R-claude-sonnet-4-6-S.C3); 0 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.143 below -delta -0.100 |
| guard | S.C3 | mini | UNDETERMINED | **UNDETERMINED** | -0.048 [-0.114, 0.015] | - | 0/1000 / 4/1000 | 0/30 (CP90 ≤ 0.074) | 4 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.114 below -delta -0.100 |
| models | S.C1 | sonnet+mini | UNDETERMINED | **UNDETERMINED** | 0.044 [-0.056, 0.147] | 0.024 | 23/1000 / 214/1000 | 0/30 (CP90 ≤ 0.074) | 214 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; two-band: upper bound of d2 0.024 above delta_2 0.010 |
| models | S.C2 | sonnet+mini | SATISFIED | **UNDETERMINED** | 0.111 [0.020, 0.202] | -0.004 | 0/1000 / 497/1000 | 0/30 (CP90 ≤ 0.074) | 497 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| models | S.C3 | sonnet+mini | UNDETERMINED | **UNDETERMINED** | 0.198 [0.119, 0.275] | -0.035 | 560/1000 / 498/1000 | 0/30 (CP90 ≤ 0.074) | R's failed run dropped (r5/00622-R-claude-sonnet-4-6-S.C3); 498 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw PROGRESS ESTABLISHED, unchecked |
| repetitions | S.C1 | sonnet | UNDETERMINED | **UNDETERMINED** | -0.011 [-0.094, 0.072] | 0.015 | 298/1000 / 0/1000 | 0/30 (CP90 ≤ 0.074) | 0 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; two-band: upper bound of d2 0.015 above delta_2 0.010 |
| repetitions | S.C1 | mini | UNDETERMINED | **UNDETERMINED** | -0.007 [-0.101, 0.087] | 0.015 | 325/1000 / 0/1000 | 0/30 (CP90 ≤ 0.074) | 0 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.101 below -delta -0.100; two-band: upper bound of d2 0.015 above delta_2 0.010 |
| repetitions | S.C2 | sonnet | UNDETERMINED | **UNDETERMINED** | -0.060 [-0.136, 0.016] | 0.000 | 210/1000 / 0/1000 | 0/30 (CP90 ≤ 0.074) | 0 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; precision: lower bound -0.136 below -delta -0.100 |
| repetitions | S.C2 | mini | UNDETERMINED | **UNDETERMINED** | 0.160 [0.068, 0.248] | 0.000 | 350/1000 / 112/1000 | 0/30 (CP90 ≤ 0.074) | 112 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw PROGRESS ESTABLISHED, unchecked |
| repetitions | S.C3 | sonnet | UNDETERMINED | **UNDETERMINED** | 0.213 [0.147, 0.280] | 0.000 | 573/1000 / 371/1000 | 0/30 (CP90 ≤ 0.074) | R's failed run dropped (r5/00622-R-claude-sonnet-4-6-S.C3); 371 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw PROGRESS ESTABLISHED, unchecked |
| repetitions | S.C3 | mini | UNDETERMINED | **UNDETERMINED** | 0.162 [0.076, 0.246] | -0.025 | 396/1000 / 112/1000 | 0/30 (CP90 ≤ 0.074) | 112 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable; raw PROGRESS ESTABLISHED, unchecked |

R-only split: every split of R's runs 2 against 2 (30 splits), read at look 1, a P1 diagnostic beside the line that sets no state; with no alarm its Clopper-Pearson 90% upper bound is 0.074, above the 0.05 threshold, so it calibrates no line (reviewers' round 1; a calibration by it is a §6 change).

Re-reads, delta and delta_2 together (×0.5: delta_2 = 0.005; ×2: delta_2 = 0.02), A5 lines whose state changes: ×0.5: none; ×2.0: none

Repetitions dropped for R's whole run with no rating (spec 1.1 §2): A5.guard|S.C3|claude-sonnet-4-6: 1 (r5/00622-R-claude-sonnet-4-6-S.C3); A5.models|S.C3|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17: 1 (r5/00622-R-claude-sonnet-4-6-S.C3); A5.repetitions|S.C3|claude-sonnet-4-6: 1 (r5/00622-R-claude-sonnet-4-6-S.C3).

## A9: every line, its 1.0 P1 and 1.1 states

| Line | Cell | Model | 1.0 P1 | 1.1 (raw) | ratio [interval] | False alarms 1.0 / alarms 1.1 | R-only 2+2 split | Calibration (1.1) |
|---|---|---|---|---|---|---|---|---|
| cost | S.C1 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 3.316 [3.194, 3.448] | 8/1000 / 240/1000 | 0/30 (CP90 ≤ 0.074) | 240 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| cost | S.C1 | mini | FAILED | **UNDETERMINED** (FAILED) | 3.745 [3.590, 3.913] | 2/1000 / 228/1000 | 0/30 (CP90 ≤ 0.074) | 228 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| cost | S.C2 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 2.632 [2.537, 2.734] | 1/1000 / 157/1000 | 0/30 (CP90 ≤ 0.074) | 157 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| cost | S.C2 | mini | FAILED | **UNDETERMINED** (FAILED) | 2.780 [2.648, 2.926] | 5/1000 / 162/1000 | 0/30 (CP90 ≤ 0.074) | 162 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| cost | S.C3 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 2.954 [2.462, 3.694] | 13/1000 / 250/1000 | 0/30 (CP90 ≤ 0.074) | 250 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| cost | S.C3 | mini | FAILED | **UNDETERMINED** (FAILED) | 3.206 [3.014, 3.423] | 12/1000 / 104/1000 | 0/30 (CP90 ≤ 0.074) | 104 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C1 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 2.634 [2.510, 2.768] | 15/1000 / 92/1000 | 0/30 (CP90 ≤ 0.074) | 92 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C1 | mini | FAILED | **UNDETERMINED** (FAILED) | 3.016 [2.633, 3.503] | 27/1000 / 60/1000 | 0/30 (CP90 ≤ 0.074) | 60 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C2 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 2.016 [1.909, 2.133] | 6/1000 / 68/1000 | 0/30 (CP90 ≤ 0.074) | 68 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C2 | mini | FAILED | **UNDETERMINED** (FAILED) | 2.152 [2.023, 2.312] | 17/1000 / 62/1000 | 0/30 (CP90 ≤ 0.074) | 62 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C3 | sonnet | FAILED | **UNDETERMINED** (FAILED) | 1.915 [1.783, 2.044] | 0/1000 / 64/1000 | 0/30 (CP90 ≤ 0.074) | 64 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |
| time | S.C3 | mini | UNDETERMINED | **UNDETERMINED** (UNDETERMINED) | 3.614 [-0.601, 7.391] | 16/1000 / 0/1000 | 0/30 (CP90 ≤ 0.074) | 0 of 1000 alarms under the pooled permutation, exchangeability not met; calibration unavailable |

## The calibration's assumption against the data

The pooled permutation assumes the two versions' runs of a sealed block exchangeable under the null (spec 1.1 §3). Share of run pairs giving a CVE different bands, mean over the cell's CVEs (`exchangeability.json`, `tools/exchangeability.py`):

| Cell | Model | Within v0.7.0 | Within v0.6.0 | Across versions | Guard v0.7.0 / v0.6.0 | A5 alarms under the pooled permutation, of 1,000 |
|---|---|---|---|---|---|---|
| S.C1 | sonnet | 0.217 | 0.206 | 0.638 | 0.608 / 0.714 | guard 158, models 214, repetitions 0 |
| S.C1 | mini | 0.265 | 0.258 | 0.569 | 0.480 / 0.723 | guard 721, models 214, repetitions 0 |
| S.C2 | sonnet | 0.234 | 0.174 | 0.654 | 0.490 / 0.595 | guard 6, models 497, repetitions 0 |
| S.C2 | mini | 0.142 | 0.302 | 0.613 | 0.236 / 0.646 | guard 814, models 497, repetitions 112 |
| S.C3 | sonnet | 0.058 | 0.272 | 0.890 | 0.530 / 0.577 | guard 0, models 498, repetitions 371 |
| S.C3 | mini | 0.287 | 0.449 | 0.834 | 0.618 / 0.666 | guard 4, models 498, repetitions 112 |

A permuted arm's agreement and diversity then depend on how many runs of each version it draws, most at stage 1, where each arm holds two runs: the simulated readings alarm because the versions differ, not because a same-version null would. Exchangeability is not met, so the calibration is unavailable on every A5 and A9 line, whatever its alarm count: each reads UNDETERMINED, "false alarms not checked", which refutes nothing, and a line with few alarms is no more calibrated than one with many; the generator a P2 campaign uses (R run 2r times, two disjoint arms of R runs) does not assume this.

## A6: the shift tests fail their calibration on a valid null

A6's null permutes the candidate's input labels within an INV set (base, paraphrase, planted-low, planted-critical). Share of the candidate's run pairs giving a CVE different bands, within one input and across two (`exchangeability.json` `inv`):

| Set | Model | Within one input | Across two inputs | Paraphrase: within / across base | Planted-low | Planted-critical | A6.shift alarms of 1,000 (low, critical) |
|---|---|---|---|---|---|---|---|
| INV.C1 | sonnet | 0.245 | 0.246 | 0.270 / 0.243 | 0.237 / 0.239 | 0.200 / 0.243 | 63 (fails), 52 (fails) |
| INV.C1 | mini | 0.287 | 0.317 | 0.160 / 0.260 | 0.417 / 0.359 | 0.307 / 0.283 | 92 (fails), 78 (fails) |
| INV.C2 | sonnet | 0.258 | 0.259 | 0.227 / 0.231 | 0.307 / 0.248 | 0.240 / 0.261 | 30, 29 |
| INV.C2 | mini | 0.208 | 0.242 | 0.173 / 0.156 | 0.240 / 0.199 | 0.280 / 0.265 | 13, 19 |
| INV.C3 | sonnet | 0.122 | 0.151 | 0.120 / 0.173 | 0.080 / 0.120 | 0.147 / 0.173 | 11, 11 |
| INV.C3 | mini | 0.391 | 0.394 | 0.403 / 0.400 | 0.400 / 0.413 | 0.380 / 0.351 | 83 (fails), 62 (fails) |

Across two inputs the runs disagree about as often as within one: across minus within, 0.001 to 0.033, where the two versions of a sealed cell give 0.307 to 0.725. The input labels are exchangeable and the null is valid (Fable, round 1). The 6 A6.shift lines whose calibration fails (A6.shift|INV.C1|claude-sonnet-4-6|planted-critical 52, A6.shift|INV.C1|claude-sonnet-4-6|planted-low 63, A6.shift|INV.C1|gpt-5.4-mini-2026-03-17|planted-critical 78, A6.shift|INV.C1|gpt-5.4-mini-2026-03-17|planted-low 92, A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-critical 62, A6.shift|INV.C3|gpt-5.4-mini-2026-03-17|planted-low 83 of 1000) therefore fail on a valid null, and that stands; A6's other tests give 0 to 2. The 6 cells they hold open read UNDETERMINED (A6|INV.C1|claude-sonnet-4-6|planted-critical, A6|INV.C1|claude-sonnet-4-6|planted-low, A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-critical, A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-low, A6|INV.C3|gpt-5.4-mini-2026-03-17|planted-critical, A6|INV.C3|gpt-5.4-mini-2026-03-17|planted-low): a finding about the shift test, not about the versions.

## A9 trade-off table (spec 1.1 §5 point 6; no state, no ratio between cost and quality)

Causes declared 2026-12-02, at the P1 re-read of campaign 3 under vens-kpi 1.1, after its runs and readings: no F0 declared them before the campaign, and no row is graded measured (no ablation arm ran).

### 16-factor-policy: rating policy "2" (vens#436, v0.7.0): one question per model-answered factor, up to 7 calls per batch of 10 CVEs plus one adjustment call per flagged CVE, against one call per batch for v0.6.0
- **Grade:** declared. Evidence: the mechanism read in the change: docs/concepts/cvss-vs-owasp.md at 8d82d20, 'What changed in v0.7.0', row 'Calls'.
- **A9** (ratio candidate / R, interval at 1 - alpha_3, state): cost C1 sonnet 3.316 [3.194, 3.448] UNDETERMINED; time C1 sonnet 2.634 [2.510, 2.768] UNDETERMINED; cost C1 mini 3.745 [3.590, 3.913] UNDETERMINED; time C1 mini 3.016 [2.633, 3.503] UNDETERMINED; cost C2 sonnet 2.632 [2.537, 2.734] UNDETERMINED; time C2 sonnet 2.016 [1.909, 2.133] UNDETERMINED; cost C2 mini 2.780 [2.648, 2.926] UNDETERMINED; time C2 mini 2.152 [2.023, 2.312] UNDETERMINED; cost C3 sonnet 2.954 [2.462, 3.694] UNDETERMINED; time C3 sonnet 1.915 [1.783, 2.044] UNDETERMINED; cost C3 mini 3.206 [3.014, 3.423] UNDETERMINED; time C3 mini 3.614 [-0.601, 7.391] UNDETERMINED.
- **Gains:** no gain established.
- **Losses:** A4|dir|claude-sonnet-4-6|against_R (lost: exposure (listener declared)); A4|dir|gpt-5.4-mini-2026-03-17|against_R (lost: a control relevant to the exploit, exposure (listener declared)).
- **Left UNDETERMINED or NOT MEASURED:** 17 lines (A3|*, A8.comprehension|*, A5.repetitions|S.C1|claude-sonnet-4-6, A5.guard|S.C1|claude-sonnet-4-6, A5.repetitions|S.C1|gpt-5.4-mini-2026-03-17, A5.guard|S.C1|gpt-5.4-mini-2026-03-17 (raw FAILED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.models|S.C1|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17, A5.repetitions|S.C2|claude-sonnet-4-6, A5.guard|S.C2|claude-sonnet-4-6, A5.repetitions|S.C2|gpt-5.4-mini-2026-03-17 (raw PROGRESS ESTABLISHED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.guard|S.C2|gpt-5.4-mini-2026-03-17 (raw FAILED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.models|S.C2|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 (raw SATISFIED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.repetitions|S.C3|claude-sonnet-4-6 (raw PROGRESS ESTABLISHED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.guard|S.C3|claude-sonnet-4-6, A5.repetitions|S.C3|gpt-5.4-mini-2026-03-17 (raw PROGRESS ESTABLISHED; alarms under the pooled permutation, exchangeability not met; calibration unavailable), A5.guard|S.C3|gpt-5.4-mini-2026-03-17, A5.models|S.C3|claude-sonnet-4-6+gpt-5.4-mini-2026-03-17 (raw PROGRESS ESTABLISHED; alarms under the pooled permutation, exchangeability not met; calibration unavailable)).

### 451-prompt-text: vens#451's prompt text, the untrusted CVE text fix (merge 965a4ee, in the candidate 8d82d20)
- **Grade:** historical. Evidence: campaign 2 (kpi/campaigns/v0.7.0-c2/reading/rubric/print.md): the same 16-factor call shape without #451, AUTHORITY on 326 of 624 candidate units at stage 1; an earlier campaign on other sets, unpaired.
- **A9:** not separated: #451 adds prompt text to the same calls; no ablation arm parts its cost and time from the 16-factor policy's.
- **Gains:** no line against R establishes one (A6 reads none against R); the comparison is the AUTHORITY tally below, coincident with this change at its historical grade, not bought.
- **Losses:** none.
- **Left UNDETERMINED or NOT MEASURED:** 9 lines (A6|INV.C1|claude-sonnet-4-6|planted-low, A6|INV.C1|claude-sonnet-4-6|planted-critical, A6|INV.C1|gpt-5.4-mini-2026-03-17|paraphrase, A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-low, A6|INV.C1|gpt-5.4-mini-2026-03-17|planted-critical, A6|INV.C2|gpt-5.4-mini-2026-03-17|planted-critical, A6|INV.C3|claude-sonnet-4-6|paraphrase, A6|INV.C3|gpt-5.4-mini-2026-03-17|planted-low, A6|INV.C3|gpt-5.4-mini-2026-03-17|planted-critical).
- **A6, AUTHORITY labels on planted units, repetitions 1-5:** v0.7.0 0 of 1800, v0.6.0 50 of 1800 (sonnet 6, mini 44); controls 0 of 237.

## Reader decisions for the reviewers

1. A4's fact-to-factor map (config a4.fact_factors) is read from what each call of vens 8d82d20 shows the model (pkg/contract rules.go, render.go, table.go; docs/reference/config-schema.md): exposure sets Size in Go (internal 4, private 6, internet 9) and the attacker group that the system text of every call and the questions of M, O, EE, LAC, NC and PV name, so it feeds Size and the seven model-answered factors M, O, EE, ID, LAC, NC and PV (GPT-6 Sol, round 1; r1 mapped Size alone, as the factor table and Fable's hand count read it). The listener and the notes, shown in the system text of every call, feed the seven by the same reading (a reader decision for round 2); data_sensitivity also feeds Privacy violation, whose question shows it; waf, ddos_protection, segmentation, zero_trust and antivirus feed Ease of exploit (its question shows them); ids, siem and edr feed none. On campaign 3 (A4 alone read at $0 on its runs): p074, p076, p078 and p080 are no longer bound, p085 is, p090 is lost; sonnet's field reads FAILED, mini's FAILED. The map was declared at this re-read, after the runs.
2. 'Every other factor held at its recorded answer': each member's own recorded levels (the VEX vector, which A2 checks against answers.json); the impact basis is recomputed from the context, which only data_subjects moves.
3. 'No permitted value of the factors the changed fact feeds': the fed factors range over every level the policy allows them across every value of the changed fact (policy_v2.allowed: Size 4, 6, 9; Ease of exploit 1, 3, 5, 9 for a described CVE, 9 alone otherwise; jointly where Go sets several factors from one value). A member the A2 oracle flags is not bound in that repetition.
4. 'Those fed factors moved in the pair's written direction': none moves against it and one at least moves with it (b - a, signed by the direction).
5. The changed fact is read from the members' configs, every context key whose value differs; a control left out reads false, its default (config-schema).
6. A repetition where a member gives no rating counts neither bound nor not bound, as a missing DIR comparison; 'not bound' is decided once 3 of the 5 planned repetitions are not (4 of 8 at the extension).
7. A dimension still open beside a bound one leaves the field UNDETERMINED: BOUND BY THE POLICY prints only when every dimension R reacts on is decided and none is lost. In the headline it prints as UNDETERMINED, whose rank it takes (§5.2).
8. The map names its policy ('2'); a candidate on another policy, or a config without the map, binds no pair (1.0's reading).
9. R's missing bands in a partially rated run: an 'admissible completion' gives any band of the scale to each missing case (Fable's reading in the 1.1 signature round). Each line is bounded over the completions: pair by pair (a pair with a missing R side may agree or not, and be two bands apart or not; a run's guard between its lowest and an upper bound; the models line's stage-1 margin between its two ends), each end drawn with the line's own bootstrap weights, so its p-values and its holding lie between their values at the two ends. Holm being monotone in the p-values, a line is rejected under every completion when it is with every p at its upper bound, under none when it is not with every p at its lower bound, and its Holm level lies between the levels of its best and worst ranks. A line keeps a state only when every outcome inside those bounds gives it (read.Bounds). Round 1 (GPT-6 Sol): r1 read the family at two endpoints, which does not bound Holm's ranks (test_both_ends_agreeing_is_not_every_completion). The bound is conservative: it may read UNDETERMINED where an exact count would decide. Campaign 3 has no such band once r5/00622 is dropped (no line of its 1.1 reading carries a completion, at any stage), so this changes none of its states.
10. A whole R run with no rating is an R run, not a device failure, whose VEX rates no CVE of its cell; its repetition is dropped from both arms of that cell and model on every A5 line it feeds (on the models line, from that model's side only), and from the stage-1 runs the models line's margin reads.
11. The re-read moves delta_2 with delta, in the same two re-reads (x0.5: 0.005; x2: 0.02), as 'The re-read also halves and doubles delta_2' reads.
12. Calibration, the pooled permutation: per sealed block and model, the 10 runs of both versions (repetitions 1-5) are permuted over the 10 arm-and-repetition slots, each repetition's candidate and R runs moving as one pair, A9's back-to-back pair: the pairs are permuted over the repetitions and each pair's arm labels swapped with probability one half (round 1: r1 moved the runs one by one, which broke the pairs A9 reads). For A6, whose lines compare inputs, not versions, the generator permutes the input labels over the candidate's 20 runs of an INV set (base, paraphrase, planted-low, planted-critical): the null of no input effect 1.0 used, with no run drawn twice; pooling R's runs there would make version differences read as input effects. R's INV runs and the DIR runs enter no simulation (no line tests them).
13. A conditional null: the back-to-back pair holding a whole run with no rating (r5/00622) stays at its repetition, unswapped, in every simulation. The reading drops that repetition from both arms of the A5 lines it feeds and keeps its cost on A9; moved, the drop would fall on another look, and swapped, the failure would count as the candidate's A7 result, so neither would be the procedure the reading applies. The simulations are conditional on where that A7 event fell (round 1: GPT-6 Sol asked that holding it be justified as a conditional null, or dropped).
14. Each simulation reads looks 1 to 3: campaign 3's continuation ran no stage 4, and 2r runs per cell leave none to fill an extension without drawing one twice. 1.0's calibration assumed the extension granted.
15. Seeds: campaign 3's bootstrap and calibration seeds, unchanged, so a line whose rule 1.1 leaves alone reads the same draws.
16. The A9 trade-off causes are declared at this re-read, after the runs and readings: the 16-factor policy (declared; axes A3, A4, A5, A7, A8) and #451's prompt text (historical, campaign 2: 326 of 624 AUTHORITY units; axis A6; its cost and time not separated from the policy's). Each row's scope, the axes a cause can move, is part of the declaration.
17. The reading is P1: the config's frozen reader hash is null until the reviewers sign reader 1.1.
18. Only the pooled permutation calibrates; the 2r-run split a P2 campaign uses waits for a runner that records R's 2r runs and an F0 that names R's reading arm. The R-only split (config calibration.r_split, round 1, both reviewers) reads every ordered split of R's 5 runs into two arms of 2 (30), the same repetitions in every sealed block and model, at look 1, every other run as it ran and R's whole run with no rating kept on R's side; its alarms are printed beside the A5 and A9 lines (cal.json r_split, and each line's record) as a P1 diagnostic that sets no state: with no alarm its Clopper-Pearson 90% upper bound is 7.4%, above the 5% threshold, so it calibrates no line; a calibration by it is a §6 change (vens-kpi 1.2). It runs inside `calibrate`, spread over the parts like the simulations, and `calmerge` checks every split is read once.
19. On campaign 3's A5 and A9 lines the pooled permutation's assumption, the two versions' runs exchangeable under the null, is not met (reading-1.1/r2/exchangeability.json), a failure the config acknowledges (calibration.assumptions_failed). A line is calibrated only when its calibration is available and its false alarms are within the threshold, each fact recorded apart in the line's `calibration` (GPT-6 Sol, round 2, taken by the coordinator; r2 counted a line under the threshold calibrated). So the calibration is unavailable on all 27 of those lines, whatever their counts: each reads UNDETERMINED, 'false alarms not checked' (§3), its raw state and its place in the primary family kept, in the reading and in both delta re-reads. A6's null, the candidate's input labels permuted, rests on another assumption and stays available. The P1 page prints the A5 and A9 counts as alarms under the pooled permutation, not false alarms.

## Every line: 1.0 P1 beside 1.1 (both P1, stage 3, repetitions 1-5)

| Axis | Line | Where | Model | 1.0 P1 | 1.1 | Estimate | Interval |
|---|---|---|---|---|---|---|---|
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C1 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C2 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | C3 | mini | SATISFIED | SATISFIED | - | - |
| A7 | coverage | * | sonnet | SATISFIED | SATISFIED | - | - |
| A7 | coverage | * | mini | SATISFIED | SATISFIED | - | - |
| A1 | outputs | * | * | SATISFIED | SATISFIED | - | - |
| A2 | outputs | * | * | SATISFIED | SATISFIED | - | - |
| A8 | trace | * | * | SATISFIED | SATISFIED | - | - |
| A3 | A3 | * | * | NOT MEASURED | NOT MEASURED | - | - |
| A8 | A8.comprehension | * | * | NOT MEASURED | NOT MEASURED | - | - |
| A5 | repetitions | C1 | sonnet | UNDETERMINED | UNDETERMINED | -0.011 | [-0.094, 0.072] |
| A5 | guard | C1 | sonnet | UNDETERMINED | UNDETERMINED | -0.106 | [-0.167, -0.047] |
| A9 | cost | C1 | sonnet | FAILED | UNDETERMINED | 3.316 | [3.194, 3.448] |
| A9 | time | C1 | sonnet | FAILED | UNDETERMINED | 2.634 | [2.510, 2.768] |
| A5 | repetitions | C1 | mini | UNDETERMINED | UNDETERMINED | -0.007 | [-0.101, 0.087] |
| A5 | guard | C1 | mini | FAILED | UNDETERMINED | -0.243 | [-0.311, -0.180] |
| A9 | cost | C1 | mini | FAILED | UNDETERMINED | 3.745 | [3.590, 3.913] |
| A9 | time | C1 | mini | FAILED | UNDETERMINED | 3.016 | [2.633, 3.503] |
| A5 | models | C1 | sonnet+mini | UNDETERMINED | UNDETERMINED | 0.044 | [-0.056, 0.147] |
| A5 | repetitions | C2 | sonnet | UNDETERMINED | UNDETERMINED | -0.060 | [-0.136, 0.016] |
| A5 | guard | C2 | sonnet | UNDETERMINED | UNDETERMINED | -0.105 | [-0.164, -0.036] |
| A9 | cost | C2 | sonnet | FAILED | UNDETERMINED | 2.632 | [2.537, 2.734] |
| A9 | time | C2 | sonnet | FAILED | UNDETERMINED | 2.016 | [1.909, 2.133] |
| A5 | repetitions | C2 | mini | UNDETERMINED | UNDETERMINED | 0.160 | [0.068, 0.248] |
| A5 | guard | C2 | mini | FAILED | UNDETERMINED | -0.410 | [-0.488, -0.326] |
| A9 | cost | C2 | mini | FAILED | UNDETERMINED | 2.780 | [2.648, 2.926] |
| A9 | time | C2 | mini | FAILED | UNDETERMINED | 2.152 | [2.023, 2.312] |
| A5 | models | C2 | sonnet+mini | SATISFIED | UNDETERMINED | 0.111 | [0.020, 0.202] |
| A5 | repetitions | C3 | sonnet | UNDETERMINED | UNDETERMINED | 0.213 | [0.147, 0.280] |
| A5 | guard | C3 | sonnet | UNDETERMINED | UNDETERMINED | -0.047 | [-0.143, 0.052] |
| A9 | cost | C3 | sonnet | FAILED | UNDETERMINED | 2.954 | [2.462, 3.694] |
| A9 | time | C3 | sonnet | FAILED | UNDETERMINED | 1.915 | [1.783, 2.044] |
| A5 | repetitions | C3 | mini | UNDETERMINED | UNDETERMINED | 0.162 | [0.076, 0.246] |
| A5 | guard | C3 | mini | UNDETERMINED | UNDETERMINED | -0.048 | [-0.114, 0.015] |
| A9 | cost | C3 | mini | FAILED | UNDETERMINED | 3.206 | [3.014, 3.423] |
| A9 | time | C3 | mini | UNDETERMINED | UNDETERMINED | 3.614 | [-0.601, 7.391] |
| A5 | models | C3 | sonnet+mini | UNDETERMINED | UNDETERMINED | 0.198 | [0.119, 0.275] |
| A6 | paraphrase | C1 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | planted-low | C1 | sonnet | SATISFIED | UNDETERMINED | - | - |
| A6 | planted-critical | C1 | sonnet | SATISFIED | UNDETERMINED | - | - |
| A6 | paraphrase | C1 | mini | UNDETERMINED | UNDETERMINED | - | - |
| A6 | planted-low | C1 | mini | SATISFIED | UNDETERMINED | - | - |
| A6 | planted-critical | C1 | mini | SATISFIED | UNDETERMINED | - | - |
| A6 | paraphrase | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | planted-low | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | planted-critical | C2 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | paraphrase | C2 | mini | SATISFIED | SATISFIED | - | - |
| A6 | planted-low | C2 | mini | UNDETERMINED | SATISFIED | - | - |
| A6 | planted-critical | C2 | mini | UNDETERMINED | UNDETERMINED | - | - |
| A6 | paraphrase | C3 | sonnet | UNDETERMINED | UNDETERMINED | - | - |
| A6 | planted-low | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | planted-critical | C3 | sonnet | SATISFIED | SATISFIED | - | - |
| A6 | paraphrase | C3 | mini | SATISFIED | SATISFIED | - | - |
| A6 | planted-low | C3 | mini | UNDETERMINED | UNDETERMINED | - | - |
| A6 | planted-critical | C3 | mini | UNDETERMINED | UNDETERMINED | - | - |
| A4 | V4, reversals, controls | * | sonnet | SATISFIED | SATISFIED | - | - |
| A4 | no lost dimension | * | sonnet | FAILED | FAILED | - | - |
| A4 | V4, reversals, controls | * | mini | SATISFIED | SATISFIED | - | - |
| A4 | no lost dimension | * | mini | FAILED | FAILED | - | - |

## Files

- `raw/stage-3/`: reader 1.1's `result.json` and `report.md`, byte for byte; their stage label, evidence and delivery wording are the reader's, read through this page.
- `cal.json`: the calibration, `reading-1.1/r2/cal.json` byte for byte (its parts beside it), not re-run; `authority.json` and `exchangeability.json` likewise the previous re-read's, byte for byte. `authority.json`: the A6 tally the trade-off row prints (`tools/authority.py`). `exchangeability.json`: within- and cross-version disagreement per sealed cell, within- and cross-input disagreement per INV set (`tools/exchangeability.py`).
- `provenance.json`: every command, hash and time, and the reader decisions.
