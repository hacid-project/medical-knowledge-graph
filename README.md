# medical-knowledge-graph

Resources, data and tooling for the medical diagnostics knowledge graph of the
[HACID project](https://www.hacid-project.eu/) (Hybrid Human Artificial Collective Intelligence in Open-Ended
Domains).

## Overview

The HACID project develops hybrid human–AI collective intelligence systems for decision support in complex,
open-ended domains, such as **medical diagnostics**. A core component of this approach is the construction of
**case knowledge graphs (CKGs)** and **domain knowledge graphs (DKGs)**, which integrate heterogeneous data sources
into a structured, semantically rich representation. This repository holds the materials of the medical diagnostics
case: its ontology and its alignments to SNOMED CT, the extraction of medical concepts from Wikidata, and the
RDF generation.

> **Status (2026-11-30): prepared, not yet in use.** The medical ontology is still published from
> [`hacid-project/knowledge-graph`](https://github.com/hacid-project/knowledge-graph). The w3id.org rule of
> `https://w3id.org/hacid/onto/mdx` will point here once this repository is public and the pull request that moves it
> is merged.

## Contents

| Path | Content |
|:--|:--|
| [`ontologies/medical-dx/`](ontologies/medical-dx/) | The medical diagnostics ontology (`mdx.owl`, `https://w3id.org/hacid/onto/mdx`), its patterns and alignments, the full merged version, diagrams and OWLUnit test cases |
| [`ontologies/medical-ontology.owl`](ontologies/medical-ontology.owl), [`.graphml`](ontologies/medical-ontology.graphml) | The first draft of the medical ontology (2023, `https://w3id.org/hacid/medical/onto/`) and its diagram |
| [`Wikidata Extraction/`](Wikidata%20Extraction/) | Scripts and results of the extraction of medical concepts (diseases, findings, procedures, anatomical structures, substances) from Wikidata |
| [`code/`](code/) | An RML mapping (`rml_humandx.ttl`) and a notebook on the labels of the medical concepts (`HACID_MDX_Labels.ipynb`) |

The ontologies it builds on, the HACID top-level and core modules, are in
[`hacid-project/hacid-ontologies`](https://github.com/hacid-project/hacid-ontologies).

## History

This repository was split from [`hacid-project/knowledge-graph`](https://github.com/hacid-project/knowledge-graph)
with `git filter-repo`, keeping the history of these folders. Pull request numbers in the old commit messages refer
to that repository. The other parts of that repository moved to
[`hacid-project/hacid-ontologies`](https://github.com/hacid-project/hacid-ontologies) (top-level and core ontologies),
[`hacid-project/vds`](https://github.com/hacid-project/vds) (the data module, now VDS),
[`hacid-project/cliso`](https://github.com/hacid-project/cliso) (CCSO, now CliSO) and
[`hacid-project/dnswf`](https://github.com/hacid-project/dnswf) (the workflow pattern); the climate services
knowledge graph is [`hacid-project/climate-change-kg`](https://github.com/hacid-project/climate-change-kg).

## Licence

[CC BY 4.0](LICENSE).
