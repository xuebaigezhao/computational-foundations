# AMR Governance Network Mapping

**Status:** Research-design pilot (v0.1; corpus and coding framework to be validated)  
**Parent repository:** [computational-foundations](https://github.com/xuebaigezhao/computational-foundations)

## 1. Purpose

This project develops a small, transparent computational pilot to examine how global antimicrobial resistance (AMR) governance is represented across selected international policy instruments and institutional documents.

It is designed to extend the existing policy-text analysis work in this repository from document-level comparison towards explicit, evidence-traceable actor–document–sector relationships. It is an exploratory methods project, not a claim to map the complete global AMR governance system.

## 2. Research questions

1. How do selected global AMR governance documents distribute attention across four One Health domains: human health, animal health, food systems/agriculture, and the environment?
2. Which organisations are formally connected through joint instruments, named coordination arrangements, or explicitly assigned roles?
3. Which actor–document–sector connections appear central or weakly represented within this deliberately selected corpus?

The pilot will distinguish explicit textual evidence from researcher interpretation. Co-mention alone will not be treated as proof of collaboration, influence, or institutional coordination.

## 3. Candidate corpus

The initial document inventory contains official materials from the WHO, FAO, WOAH, UNEP, and United Nations. Candidate documents include:

- WHO, *Global Action Plan on Antimicrobial Resistance* (2015).
- FAO, *The FAO Action Plan on Antimicrobial Resistance 2021–2025*.
- WOAH, *Strategy on Antimicrobial Resistance and the Prudent Use of Antimicrobials* (2016).
- Quadripartite organisations, *One Health Joint Plan of Action 2022–2026* (subsequently extended through 2029).
- UNEP, *Bracing for Superbugs: Strengthening Environmental Action in the One Health Response to Antimicrobial Resistance* (2023).
- UN General Assembly, *Political Declaration of the High-Level Meeting on Antimicrobial Resistance* (A/RES/79/2, 2024).
- WHO, FAO, UNEP and WOAH, *Implementing the Global Action Plan on Antimicrobial Resistance: Second Quadripartite Biennial Report* (2026).

These are candidate sources, not yet a validated final corpus. The inventory records official source URLs and will be updated after checking document versions, scope, language, availability, and licensing conditions.

## 4. Proposed analytical design

### 4.1 Corpus and metadata

Create a document inventory with stable document IDs, issuing organisations, year, document type, official source URL, language, version, and inclusion rationale. Preserve source and page/section references for every coded passage.

### 4.2 Computational text analysis

Use Python and pandas to:
- validate document metadata and extracted text;
- inspect document length and missing or duplicated records;
- identify candidate passages using transparent keyword dictionaries for AMR, governance, coordination, surveillance, stewardship, finance, and the four One Health domains;
- extract sentence-level contexts for manual review.

Keyword counts will be treated as retrieval aids, not direct measures of policy priority or implementation.

### 4.3 Evidence-based manual coding

Manually code relevant passages for:
- One Health sector(s);
- governance function or policy theme;
- named organisations and their stated roles;
- relationship type;
- whether the passage describes a commitment, coordination arrangement, implementation responsibility, monitoring mechanism, or contextual reference.

Each coded relationship must have an evidence excerpt and a document/page/section reference. Ambiguous cases will be recorded rather than silently forced into a category.

### 4.4 Network construction

The initial design considers three linked views:

1. **Actor–document network:** organisations linked to documents through explicit authorship, issuance, endorsement, coordination, or implementation roles. Relationship types remain distinct.
2. **Document–sector network:** documents linked to One Health domains where the text explicitly addresses them.
3. **Actor–actor coordination network:** an edge is created only where a source explicitly documents a joint mandate, formal partnership, or coordination arrangement. Mere co-mention is insufficient.

Python's NetworkX may be used for basic descriptive measures and visualisation once the coding framework and network assumptions have been reviewed.

## 5. Validation and interpretation rules

- Keep the corpus small enough for manual audit.
- Separate document authorship, endorsement, coordination, and implementation roles.
- Do not infer collaboration from co-occurrence alone.
- Do not equate frequency of terms with policy importance, implementation, or effectiveness.
- Do not infer causal influence or governance effectiveness from this document sample.
- Audit automated retrieval against original passages and manual coding.
- Report missing data, ambiguous passages, selection choices, and network-construction assumptions.
- Treat centrality measures as descriptive properties of this selected corpus, not as rankings of real-world institutional power.

## 6. Planned outputs

1. A source-verified document inventory.
2. A transparent coding framework and evidence audit table.
3. Reproducible text-processing and network-construction scripts.
4. Descriptive tables and network visualisations.
5. A short methods note explaining limitations and what the pilot can—and cannot—support.

## 7. Planned project structure

```
amr-governance-network-mapping/
├── README.md
├── data/
│   ├── document_inventory.csv
│   └── README.md
├── docs/
│   ├── coding_framework.md
│   └── research_decisions.md
├── src/
│   ├── validate_corpus.py
│   ├── extract_passages.py
│   ├── codebook_checks.py
│   ├── build_networks.py
│   └── analyse_networks.py
├── results/
└── tests/
```

The structure is a plan; files and results will be added only as the corresponding steps are completed and checked.

## 8. Reproducibility and source use

Original documents will be cited and versioned in the inventory. Full source PDFs or extracted text will not be redistributed in the repository unless their licences permit it. The public repository will prioritise metadata, source links, original code, coding decisions, and appropriately limited evidence excerpts.

## 9. Learning approach

The work will proceed as a research problem rather than a sequence of isolated coding exercises. Each stage will begin with a methodological question, identify a realistic data or interpretation problem, and document the decision and its limitations before implementation.
