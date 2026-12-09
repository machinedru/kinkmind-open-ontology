# KinkMind Human Sexual Psychology Ontology (v1.0.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24916314.svg)](https://doi.org/10.5281/zenodo.24916314)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Homepage](https://img.shields.io/badge/Atlas-kinkmind.com-e8a688)](https://kinkmind.com)

An open, non-pathologizing, machine-readable ontology and weighted semantic knowledge graph of human sexual psychology, intimacy dynamics, and subcultural terminology — curated by the [KinkMind Editorial Board](https://kinkmind.com/about) in alignment with DSM-5-TR and ICD-11 consensual reference frameworks.

- **Interactive Thermal Topography Atlas**: https://kinkmind.com (Simplified Chinese) · https://kinkmind.com/zh-tw (Localized Traditional Chinese)
- **Taxonomy & Weighting Methodology**: https://kinkmind.com/methodology
- **Editorial & Neutrality Policy**: https://kinkmind.com/editorial-policy
- **Full Directory & Glossary**: https://kinkmind.com/directory · https://kinkmind.com/glossary
- **CERN Zenodo Concept DOI**: https://doi.org/10.5281/zenodo.24916314

## Dataset Summary

| Dimension | Count | Description |
|---|---:|---|
| **Psychological Primitive Regions** | 11 | Top-level affective & motivational domains (Attachment, Power, Taboo, Sensory, Gaze, etc.) |
| **Sub-Theme Clusters** | 115 | Mid-level thematic clusters bridging primitives and individual entries |
| **Standardized Concepts (Nodes)** | 1600 | Triadic-decoupled concepts (`dynamic`, `role`, `stimulus`) with multilingual titles, aliases & 5-axis compass weights |
| **Weighted Semantic Edges** | 9156 | Typed & weighted (`0.10–1.00`) relations: `co_occurrence`, `complementary`, `opposite`, `hierarchy` |
| **Wikidata / Wikipedia `sameAs` Alignments** | 224 | Cross-linked external knowledge graph entity URIs |

## Included Files

1. **`kinkmind-ontology-v1.json`** — Complete structured ontology with 11 regions, 115 sub-themes, 1,600 concept metadata nodes (canonical URLs, aliases, academic descriptors, Wikidata `sameAs`, 5-axis primitive weights), and 9,156 weighted semantic edges.
2. **`kinkmind-ontology-v1.graphml`** — Standard GraphML network ready for **Gephi**, **NetworkX**, **igraph**, and **Cytoscape**.
3. **`CITATION.cff`** — Machine-readable academic citation metadata.
4. **`LICENSE`** — CC BY-NC 4.0 license covering metadata and graph structure.

## Quick Start (Python / NetworkX)

```python
import networkx as nx

G = nx.read_graphml("kinkmind-ontology-v1.graphml")
print(f"Nodes: {G.number_of_nodes()}, Edges: {G.number_of_edges()}")

# Inspect strongest complementary partner-role bridges
bridges = [
    (u, v, d["weight"])
    for u, v, d in G.edges(data=True)
    if d.get("edgeType") == "complementary"
]
for u, v, w in sorted(bridges, key=lambda x: -x[2])[:10]:
    print(f"{G.nodes[u]['titleEn']} <-> {G.nodes[v]['titleEn']} ({w})")
```

## Licensing & Scope

- **Dataset (JSON & GraphML metadata + graph topology)**: Licensed under **CC BY-NC 4.0** (attribution required; non-commercial research, education, NLP, and visualization permitted).
- **Full-text Monographs**: The 5.82M-character encyclopedic monographs and empirical reference analyses hosted at https://kinkmind.com remain All Rights Reserved.

## How to Cite

> KinkMind Editorial Board (2026). *KinkMind Human Sexual Psychology Ontology (v1.0.0)* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.24916314 · https://kinkmind.com/methodology
