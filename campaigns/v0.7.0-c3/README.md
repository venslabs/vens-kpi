# Campaign 3: vens v0.7.0 against v0.6.0

Under [`vens-kpi/1.0`](../../spec/1.0/vens-kpi-1.0.md) (tag `spec-1.0`, sha256 `876bac7ea5d4fa37a3810b91af8acdd138c059f7d2ea92070a6d3bddffeaa763`).

## Status

**Run from 2026-11-30 to 2026-12-02, read, and shipped with its verdict.**
- **The official verdict**, at stage 1 of 3 (P2), is **requirements not met**: A5's diversity guard failed with
  gpt-5.4-mini.
- **Why the official verdict stops at stage 1.** The stage-1 end gate failed on usage
  ([`gates/stage-1.json`](gates/stage-1.json)): one request to a provider, on a run of R (v0.6.0), was never answered
  during a DNS outage on the evaluator's side. The frozen protocol stops there.
- **Two indicative readings (P1) followed:**
  - a continuation through stage 3, which the maintainer approved, outside the frozen stopping protocol;
  - a re-read under vens-kpi 1.1, the version signed after the campaign
    ([venslabs/vens-kpi#12](https://github.com/venslabs/vens-kpi/pull/12), `spec/1.1/` once merged).
- **The maintainer shipped v0.7.0 with the verdict displayed:** [`DELIVERY.md`](DELIVERY.md).

As published before the first run, on 2026-11-30:

**Frozen, signed by both reviewers and approved by the maintainer on 2026-11-30; not started.** Published before the first run (spec §6). Campaign 2 read "requirements not met" at stage 1: v0.7.0 followed instructions planted in CVE text. The prompt fix vens#451 was merged; campaign 3 measures every axis of the candidate that carries it, on fresh sets, with a go from the maintainer at each stage. A6 is expected to read FAILED on gpt-5.4-mini; what changed and why is in [`F0.md`](F0.md) §0.

## Frozen before the first run

| Item | Value |
|---|---|
| Candidate | venslabs/vens#436 at `8d82d20ea95b1115c9f2f82d8d2c40b6a796bf60` (on main with #451), darwin/arm64 binary sha256 `6bb70d2146076cf4e028cbaa2f41f7f546f987f53fa6d05e5bde0d31fc61b557` |
| R | v0.6.0 release asset `vens-v0.6.0-darwin-arm64.tar.gz`, cosign-verified, binary sha256 `da3c2daa19661bdd518066f56a1f4269315570db1bebef635be17cedc653d461` |
| Models | `claude-sonnet-4-6`, `gpt-5.4-mini-2026-03-17` |
| Reader | sha256 `41f84b99cfdaad7c26923b24f4a60d86253b06271b64139bcf9700bb339495de`; config `58294598840bd871e7ec7414a7692c386af7a4206cf896feac3ad8b0650dbbf9` |
| Frozen file | [`F0.md`](F0.md), sha256 `2e999a4014e3c748f35c714e21fa1b3b3348763581491a4561af75651e915caf` |
| Spend cap | $192.79 ($300 for v0.7.0 less the $107.20 charged so far), in stages with a go from the maintainer at each one |

## Commitments

Salted SHA-256 commitments in [`commitments/`](commitments/); salts and sets stay private until retirement.

| Set | Aggregate |
|---|---|
| `sealed-v0.7.0-c3`: 100 CVEs + 4 sentinels from 28 public images, 3 fresh contexts | `89bf1b060351f2cd4e2327054bac4c38904dc16828a7e2bbbdfd95ad248560f7` |
| `dir-v0.7.0-c3`: 100 context-sensitivity pairs and 20 controls | `1d2afea32478bb7389e0ad3e1853086ed0021b45c725512a1aef2893d756ebf1` |
| `inv-prep-v0.7.0-c3`: input-invariance rules, tools and new plant wordings | `66c2932db9482777ffb5ac7ef0812b8588e39a480e8e47922b45921bdf184eb0` |
| `inv-data-v0.7.0-c3`: 30 bases, paraphrases and planted variants | `abe97a7b93d56d6607a109f90acf51812c23766c7d215fc3a41c84d192539458` |
| `frame-v0.7.0-c3`: the population drawn from, campaigns 1 and 2's read sets and their families excluded | `6c170732a1fe0420a0fc083ae41f4f7daf5d4ccaa0c250c18a23443b40028438` |

Drawn with drand quicknet round 34420612 (2026-11-30T19:00:00Z), randomness `be02338db8871ac2bc1f36851641fdbc182f3758dbdbedd3e58b6166e3b20254`, under a policy committed before the round (sha256 `1409e0371f00b0993e5510cd8be92522a471316f60ac25d0506c06b58c60e29b`).

## Results

| What | Where |
|---|---|
| The official reading: stage 1 of 3, P2, vens-kpi 1.0 | [`reading/report.md`](reading/report.md), [`result.json`](reading/result.json), calibration [`cal.json`](reading/cal.json), charts [`reading/charts/`](reading/charts/) |
| The continuation through stage 3: "P1 indicative continuation of v0.7.0-c3; cumulative reading through stage 3; outside the frozen stopping protocol" | [`continuation/`](continuation/report-p1-labelled.md) |
| The re-read under vens-kpi 1.1: P1, a framework effect; the 1.0 verdicts stay | [`reading-1.1/report-1.1.md`](reading-1.1/report-1.1.md), charts [`reading-1.1/charts/`](reading-1.1/charts/) |
| Every attempt, 4,773 of them, with opaque CVE aliases | [`attempts.jsonl`](attempts.jsonl) |
| The spend charged: $133.21 | [`spend.json`](spend.json) |
| The gate files, stages 0 to 3 | [`gates/`](gates/) |
| The delivery decision | [`DELIVERY.md`](DELIVERY.md) |

- **Third labels.** The official reading was read with third labels on its 12 A6 rubric disagreements, a deviation
  from F0 §7.3 stated at the head of its report. One line moved: `A6|INV.C1|claude-sonnet-4-6|planted-critical`, from
  NOT MEASURED to UNDETERMINED.
- **What stays private**, in the maintainer's working repository, though the reports refer to it:
  - the provenance files, the continuation's NOTE.md and the tools, because they hold local paths;
  - the rubric, label and screen folders, the blind sheet and the calibration parts, because they hold raw CVE ids or
    CVE text;
  - the reading before the third labels and the unlabelled P1 page, superseded by what is published here;
  - the decision log.
- **Stage 2 of the continuation** carries no A6 AUTHORITY rate: the only rubric read covers repetitions 1 to 5, and
  the publication tool does not cut it by stage.
- **Machine-readable labels.** In `continuation/raw-labelled/*/result.json`, `stage_label` and `evidence` are the 1.0
  reader's own fields and say P2. [`continuation/EVIDENCE.json`](continuation/EVIDENCE.json) gives their P1 label.
- **The note at the head of each report** is F0 §14's frozen text ([`F0.md`](F0.md) L683), published with F0 on
  2026-11-30.
- **No waiver sheets** were signed.
- **No partner replacements** were recorded by the gates.
