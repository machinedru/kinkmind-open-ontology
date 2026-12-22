---
license: cc-by-nc-4.0
language:
  - en
  - zh
task_categories:
  - text-classification
  - zero-shot-classification
tags:
  - psychology
  - ontology
  - knowledge-graph
  - taxonomy
  - multilingual
pretty_name: KinkMind Open Human Sexual Psychology Ontology (v2.1)
---

# KinkMind Open Human Sexual Psychology Ontology (v2.1)

An objective, non-explicit, peer-reviewed reference taxonomy and weighted semantic knowledge graph of adult human sexual psychology and intimacy dynamics.

- **Live Reference Atlas (EN / ZH-CN / ZH-TW)**: [https://kinkmind.com/en](https://kinkmind.com/en)
- **Scientific Methodology**: [https://kinkmind.com/en/methodology](https://kinkmind.com/en/methodology)
- **Non-Explicit Everyday Personality & Desire Quiz**: [https://kinkmind.com/en/assessment](https://kinkmind.com/en/assessment)
- **Concept DOI**: [10.5281/zenodo.24916314](https://doi.org/10.5281/zenodo.24916314)
- **Release Date**: 2026-12-21

## What's New in v2.1

- **100% Trilingual Monograph Coverage**: All **1,600** concepts now resolve to full-length English, Simplified Chinese, and Traditional Chinese reference articles.
- **9,158 Weighted Semantic Relations**: Covering `hierarchy` (dynamic-to-role decomposition), `complementary` (bilateral role pairs), `co_occurrence`, and `contrast`.
- **662 Verified Academic DOIs**: Normalized peer-reviewed psychology, neuroscience, and sociology citation index.

## Files Included

| File | Description | Records |
|---|---|---:|
| `kinkmind-taxonomy-v2.1.json` | Full structured taxonomy (regions + concepts + canonical URLs) | 1,600 |
| `kinkmind-taxonomy-v2.1.csv` | Flat tabular taxonomy for pandas / R / DuckDB | 1,600 |
| `kinkmind-edges-v2.1.csv` | Weighted 4-type semantic relation graph | 9,158 |
| `kinkmind-bibliography-dois-v2.1.csv` | Peer-reviewed DOI citation index | 662 |
| `datapackage.json` | Frictionless Data descriptor | — |
| `CITATION.cff` | Standard GitHub / Zenodo citation file | — |

## Scope & Ethics

All definitions adhere to a non-explicit, consensual-adult educational framework aligned with DSM-5-TR and ICD-11 normative distinctions. No personal user data or clinical diagnostic claims are included.

## License

Released under **CC BY-NC 4.0**. Please attribute **KinkMind (https://kinkmind.com)** and Concept DOI `10.5281/zenodo.24916314`.
