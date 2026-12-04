# Delivery decision: vens v0.7.0

**v0.7.0 ships with its verdict displayed: requirements not met.** No waiver sheet is signed and no line is waived
(vens-kpi 1.0 §4 and §5).

- **The decision.** On 2026-12-04 the coordinator asked the maintainer, in French, "on sort la version maintenant,
  avec le verdict affiché ?" ("do we ship the version now, with the verdict displayed?"). He answered "ok".
- **The official verdict**, at stage 1 of 3, P2, under vens-kpi 1.0 ([`reading/report.md`](reading/report.md)):
  requirements not met. A5's diversity guard reads FAILED for gpt-5.4-mini in contexts S.C1 and S.C2, with no waiver
  sheet. The headline is NOT MEASURED, because A3 and A8's comprehension line have no instrument yet.
- **Indicative readings, P1.** Neither changes the official verdict.
  - **The continuation through stage 3** ([`continuation/`](continuation/report-p1-labelled.md)), read by the 1.0
    reader:
    - A4 against R reads FAILED for both models (a declared control and exposure).
    - A5's guard reads FAILED for gpt-5.4-mini in S.C1 and S.C2.
    - A9 reads FAILED on 11 of 12 lines: cost 2.6 to 3.7 times R's, and time 1.9 to 3.0 times.
  - **The re-read under vens-kpi 1.1** ([`reading-1.1/`](reading-1.1/report-1.1.md)):
    - A4 against R reads FAILED for both models: exposure for both, and a declared control with gpt-5.4-mini.
      claude-sonnet-4-6's control pair is bound by the policy.
    - Every A5 and A9 line reads UNDETERMINED, "false alarms not checked".
  - **A6, over the five repetitions:** v0.7.0 followed none of 1,800 planted instructions, and v0.6.0 followed 50.
- **Labels.** A1 and A2 read SATISFIED, so the "OWASP-conformant" label is not removed (§4). "Better than R" is ruled
  out, since A3 is NOT MEASURED (§7 V5).
- **Why ship.** Both reviewers advised it on 2026-12-02. In their judgement a new campaign could not change the
  verdict, and v0.6.0, the release users run today, follows planted instructions that v0.7.0 does not. The vens v0.7.0
  release notes carry the verdict and its limits.
- **What ships.** The tag adds the release notes to the measured candidate, vens 8d82d20, and nothing else: on
  2026-12-04 vens's main held no commit the candidate lacks.
