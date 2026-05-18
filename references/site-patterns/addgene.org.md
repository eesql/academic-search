---
domain: addgene.org
aliases: [Addgene]
updated: 2026-05-18
---

## Platform Characteristics

- Addgene is a plasmid repository, not a bibliographic database.
- Use it to enrich confirmed synthetic biology papers with plasmid IDs, vector names, depositor labs, availability, and associated publications.
- Do not treat plasmid availability as peer-reviewed evidence by itself.

## Effective Pattern

1. Search by plasmid ID, plasmid name, gene name, depositor, or paper title.
2. Capture plasmid ID, name, purpose, insert/gene, backbone/vector, depositor, associated publication, and availability status.
3. Link plasmids back to paper DOI/PMID when available.
4. Store plasmid IDs under `plasmid_ids` and use `data_availability` for availability notes.

## Useful URLs

```text
https://www.addgene.org/search/catalog/plasmids/?q={query}
https://www.addgene.org/{plasmid_id}/
```

## Known Traps

- Addgene pages are construct records, not paper records.
- Availability can vary by region, material transfer restrictions, or repository status.
- Do not provide operational build instructions; summarize repository metadata only.
