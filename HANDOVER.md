# HANDOVER — CMS Open Data Guide (faithful)

## Status: verified migration complete for declared scope

- Pinned upstream: https://github.com/cernopendata/cms-opendata-guide @ `fe78ed7f63a664f8ca3a50af2d487eb81b09340a`.
- Nift: certified v4.24.0, binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`, no core modifications.
- Verification: Round 2: 0 issues against pinned MkDocs baseline on both variants; negative controls 10/10; Linode Lighthouse exposed and fixed an agent template CLS defect; responsive overflow audit 0/224 after CSS hardening.
- Performance (Linode Round 2 raw samples; no 95% CI): Round 2 Linode g6-dedicated-4 (4 vCPU/8 GB, raw samples, no 95% CI): cold 0.95 s vs MkDocs Material 1.60-1.66 s; settled no-change 0.075 s (0 rebuilt); doc edit 0.151 s (1 page); template edit 0.106 s (58 pages). Public 7.06 MB faithful / 6.70 MB agent; generated 1.53/1.19 MB; search 281 KB. Round 1 local exploratory cold 0.525 s retained in campaign archive.
- Evidence files: `verification/` (committed reports) and campaign `evidence/provenance.json`, `evidence/benchmarks_*.json`, `evidence/incremental_tests.json`.

## Entry points

- Preparation/publication scripts are under `scripts/` (see README reproduce commands).
- `mode.json` distinguishes faithful vs agent-optimised repository.
- `source/upstream.json` records pinned revision and scope.

## Current limitations / handover notes

- Round 2 timings are raw samples on one temporary Linode g6-dedicated-4 (no 95% confidence certification); Round 1 local measurements are retained in campaign evidence. The Linode was deleted and cleanup verified; see campaign PROGRESS/HANDOVER for exact cost. A future round can add ABBA repetitions and confidence intervals.
- Generated output and upstream source can be recreated from the pinned revision; large outputs are gitignored.
- See `investigation/KNOWN-DIVERGENCES.md` for explicit scope boundaries and divergences.
- Do not modify Nift core; report any core issue with a minimal reproduction separately.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.
