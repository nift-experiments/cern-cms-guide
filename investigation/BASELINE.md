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

Round 2: 0 issues against pinned MkDocs baseline on both variants; negative controls 10/10; Linode Lighthouse exposed and fixed an agent template CLS defect; responsive overflow audit 0/224 after CSS hardening.

## Benchmark evidence (temporary Linode Round 2 raw samples; R1 local in archive)

Round 2 Linode g6-dedicated-4 (4 vCPU/8 GB, raw samples, no 95% CI): cold 0.95 s vs MkDocs Material 1.60-1.66 s; settled no-change 0.075 s (0 rebuilt); doc edit 0.151 s (1 page); template edit 0.106 s (58 pages). Public 7.06 MB faithful / 6.70 MB agent; generated 1.53/1.19 MB; search 281 KB. Round 1 local exploratory cold 0.525 s retained in campaign archive.
