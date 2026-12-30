# CMS Open Data Guide — Nift migration (faithful)

**Operation Hadron Banana · unofficial Nift Labs experiment · certified Nift v4.24.0**  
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
- Verification: 0 issues: routes 58/58, headings/code/math/tables/text compared against the pinned MkDocs baseline; negative controls 10/10 detected.
- Performance (faithful, local workstation, **not Linode-certified**): Local workstation medians (n=3/5): cold full 0.525 s (prepare 0.473 s, Nift build 0.052 s), settled no-change 0.072 s (0 pages rebuilt), single doc edit 0.085 s (1 page), shared template edit 0.086 s (58 pages). Upstream MkDocs local baseline build: 0.92 s. Raw: campaign `evidence/benchmarks_cms_rootweb.json`.

## Reproduce

```sh
pip install -r requirements.txt   # Python-Markdown/pymdownx/PyYAML/bs4/lxml as needed
PYTHONPATH=<python-markdown-pymdownx> python3 scripts/publish.py --source-dir <pinned>/docs --all --force
PYTHONPATH=... python3 scripts/verify.py --site public --baseline <pinned-mkdocs-site> --out verification/verify-site.json
```

Generated contexts and output trees are gitignored. Upstream source is fetched at the pinned revision; see `investigation/BASELINE.md`.

## Known limitations

- Benchmarks were measured on a local Linux workstation, not a dedicated Linode; they are exploratory comparisons, not statistically certified Linode publication results. See campaign `evidence/provenance.json` and `HANDOVER.md`.
- This is an experimental migration of the stated scope, not a claim of complete upstream replacement (see `investigation/KNOWN-DIVERGENCES.md`).
- No official CERN endorsement or production deployment is implied.

## Licence

Experiment tooling/templates Apache-2.0. Upstream content and scientific data remain under upstream terms/notices.
