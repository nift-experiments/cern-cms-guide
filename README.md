# CMS Open Data Guide — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · primary Nift v4.25.0; v4.24.0 compatibility retained**  
_Nift binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`; no Nift core changes._  
Not affiliated with, authorised by, sponsored by or endorsed by CERN or the upstream project.

## Pinned inputs and licences

- Upstream: https://github.com/cernopendata/cms-opendata-guide @ `fe78ed7f63a664f8ca3a50af2d487eb81b09340a`
- Stack: MkDocs + Material + pymdownx
- Rights: No explicit upstream licence file was found. Upstream content is not redistributed in this repository; experiment tooling/templates are Apache-2.0. Add upstream content under its own terms only after clarification.
- See `ATTRIBUTION.md`, `source/upstream.json`, `investigation/BASELINE.md` and `LICENSE`.

## Architecture

Authored MkDocs Markdown sources converted directly to HTML route contexts (templates, assets, search).

- Routes/corpus: 58 authored Markdown pages -> 58 routes
- Verification: Round 2: 0 issues against pinned MkDocs baseline on both variants; negative controls 10/10; Linode Lighthouse exposed and fixed an agent template CLS defect; responsive overflow audit 0/224 after CSS hardening.
- Performance (faithful, Round 2 Linode raw samples; no 95% CI; local Round 1 archive in campaign evidence): Round 2 Linode g6-dedicated-4 (4 vCPU/8 GB, raw samples, no 95% CI): cold 0.95 s vs MkDocs Material 1.60-1.66 s; settled no-change 0.075 s (0 rebuilt); doc edit 0.151 s (1 page); template edit 0.106 s (58 pages). Public 7.06 MB faithful / 6.70 MB agent; generated 1.53/1.19 MB; search 281 KB. Round 1 local exploratory cold 0.525 s retained in campaign archive.

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
PYTHONPATH=<python-markdown-pymdownx> python3 scripts/publish.py --source-dir <pinned>/docs --all --force
PYTHONPATH=... python3 scripts/verify.py --site public --baseline <pinned-mkdocs-site> --out verification/verify-site.json
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Round 2 benchmarks were measured on a temporary Linode g6-dedicated-4 as raw samples without 95% CI; Round 1 local measurements are archived. See campaign `evidence/round2/` and `HANDOVER.md`. Expanded ROOT Reference has one known TOC anchor; Open Data batch maintenance differs on 2-3 of 31,671 routes for batches >=10. No generated output is committed.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.

## Round 3
See `ROUND3.md` and `verification/` for Round 3 exact-reconciliation, zero-defect verification and Linode raw-sample results. Live report: https://lab.nift.dev/sites/cern/.


## Round 5

See [ROUND5.md](ROUND5.md) for Round 5 performance, exact 1–25,000 operation certification, task runner and browser results.

## Round 5.1

See [ROUND5.1.md](ROUND5.1.md) for the Round 5.1 performance, task-graph and verification changes.

## Round 6

See [ROUND6.md](ROUND6.md) for the Round 6 optimisation, adaptive maintenance and certification work.
