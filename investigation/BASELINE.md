# Baseline — CMS Open Data Guide (faithful)

- Upstream repository: https://github.com/cernopendata/cms-opendata-guide
- Pinned commit: `fe78ed7f63a664f8ca3a50af2d487eb81b09340a`
- Upstream technology: MkDocs + Material + pymdownx
- Licence/rights: No explicit upstream licence file was found. Upstream content is not redistributed in this repository; experiment tooling/templates are Apache-2.0. Add upstream content under its own terms only after clarification.
- Source model: Authored MkDocs Markdown sources converted directly to HTML route contexts (templates, assets, search).
- Corpus counts: 58 authored Markdown pages -> 58 routes
- Nift version: v4.24.0 (certified release; binary SHA-256 `43f8c7767b05923360f1ea9abf7c6754eb75179188ad608fa379af79aa637b92`)

## Reproduction boundary

Generation/verification commands are listed in the repository README. Upstream source is acquired at the pinned commit and never modified. Outputs, generated contexts and local toolchains are gitignored. Where upstream generators are retained (Doxygen XML for C++, MkDocs baseline for CMS comparison), their role and measured cost are documented in the campaign report.

## Verification evidence

0 issues: routes 58/58, headings/code/math/tables/text compared against the pinned MkDocs baseline; negative controls 10/10 detected.

## Benchmark evidence (local workstation; not Linode-certified)

Local workstation medians (n=3/5): cold full 0.525 s (prepare 0.473 s, Nift build 0.052 s), settled no-change 0.072 s (0 pages rebuilt), single doc edit 0.085 s (1 page), shared template edit 0.086 s (58 pages). Upstream MkDocs local baseline build: 0.92 s. Raw: campaign `evidence/benchmarks_cms_rootweb.json`.
