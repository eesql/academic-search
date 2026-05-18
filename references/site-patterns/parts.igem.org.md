---
domain: parts.igem.org
aliases: [iGEM Registry, Registry of Standard Biological Parts]
updated: 2026-05-18
---

## Platform Characteristics

- The iGEM Registry catalogs standard biological parts and team-submitted documentation.
- It is useful for part IDs, part type, sequence availability, usage notes, and reuse signals in synthetic biology.
- Quality and documentation depth vary; treat records as engineering artifacts rather than peer-reviewed literature.

## Effective Pattern

1. Search by part ID such as `BBa_...`, gene name, function, or team/project keyword.
2. Extract part ID, part name, type, short description, sequence availability, documentation notes, and related references.
3. Store part IDs under `igem_part_ids`.
4. Cross-check paper claims through PubMed, Europe PMC, Crossref, or OpenAlex before ranking.

## Useful URLs

```text
https://parts.igem.org/Main_Page
https://parts.igem.org/Part:{part_id}
https://parts.igem.org/Special:Search?search={query}
```

## Known Traps

- Registry pages often mix student project notes, part metadata, and informal documentation.
- Sequence and performance claims may not be independently validated.
- Preserve part IDs exactly, including `BBa_` prefixes.
