# Synthetic Biology Ranking

Use this reference when ranking synthetic biology and metabolic engineering papers. It is a relevance, reproducibility, and source-quality guide.

## Priority Signals

| Priority | Signal | Notes |
|----------|--------|-------|
| 1 | Exact system and goal match | Match chassis, pathway, genetic circuit, cell-free system, biosensor target, or engineering objective before venue or citation count |
| 2 | Peer-reviewed status | Prefer peer-reviewed papers for established claims; keep bioRxiv and other preprints clearly labeled |
| 3 | Reproducibility artifacts | Prefer papers with sequence accessions, plasmid IDs, iGEM part IDs, SBOL records, protocols, supplementary data, and strain/construct details |
| 4 | Field-relevant source | Strong signals include Nature Biotechnology, ACS Synthetic Biology, Nucleic Acids Research, Metabolic Engineering, Biotechnology and Bioengineering, Synthetic Biology, and related specialist venues |
| 5 | Adoption and buildability | Addgene availability, iGEM reuse, SBOL records, patent links, or follow-on citations can indicate practical reuse |
| 6 | OpenAlex concept fit | Use OpenAlex `concepts[]` and scores only as auxiliary relevance signals; broad concept IDs can over-include adjacent biology fields |
| 7 | Citation count | Compare only within similar publication years; do not penalize new papers or preprints solely for low citations |

## Fields to Extract

- `publication_type`
- peer-reviewed / preprint status
- `organism`
- `strain`
- `chassis`
- `pathway`
- `engineering_goal`
- `experimental_system`
- `gene_symbols`
- `protein_accessions`
- `sequence_accessions`
- `geo_accessions`
- `sra_accessions`
- `plasmid_ids`
- `igem_part_ids`
- `sbol_ids`
- `protocol_url`
- `data_availability`
- `open_access_status`
- `full_text_status`
- `openalex_id`
- `openalex_concepts`
- OpenAlex retrieval query or concept filter when OpenAlex was a primary source

## Ranking Rules

1. Rank by fit to the user's biological system and engineering objective before general popularity.
2. Use peer-reviewed papers for settled claims, reviews, and comparison tables.
3. Use recent bioRxiv papers for latest-progress scans, but label them as preprints.
4. Surface papers with reusable artifacts when the user asks about implementation, replication, construct design, or buildability.
5. Separate descriptive biology papers from engineering papers unless the user asks for pathway discovery or mechanism background.
6. For OpenAlex searches, prefer `search=` keyword relevance over concepts-only filtering; verify any `concepts.id` before using it as a filter.
7. For biosafety-sensitive topics, prefer review, governance, detection, containment, and risk-assessment sources over operational protocols.
