---
domain: europepmc.org
aliases: [Europe PMC, Europe PubMed Central]
updated: 2026-05-18
---

## Platform Characteristics

- Europe PMC indexes biomedical literature, PubMed records, PubMed Central full text, grants, citations, and preprints.
- It is useful for life-science open full text, PMCID lookup, bioRxiv/medRxiv discovery, and citation-context enrichment.
- Prefer the REST API before page scraping.

## Effective Pattern

1. Search with the REST API and request JSON.
2. Use DOI, PMID, or PMCID for exact lookup when available.
3. Use `SRC:PPR` or preprint-related filters when searching preprints.
4. Extract `pmid`, `pmcid`, `doi`, `journalTitle`, `pubYear`, `isOpenAccess`, `inEPMC`, and `hasPDF`.
5. When `hasPDF=true` or `inEPMC=true`, verify the full-text or PDF URL before marking `full_text_status="open_pdf"`.

## Useful URLs

```text
https://www.ebi.ac.uk/europepmc/webservices/rest/search?query={query}&format=json&pageSize=10
https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI:%22{doi}%22&format=json
https://www.ebi.ac.uk/europepmc/webservices/rest/{source}/{id}/fullTextXML
https://europepmc.org/article/{source}/{id}
```

## Known Traps

- `isOpenAccess=true` does not always mean a direct PDF URL is present.
- `hasPDF` and `inEPMC` need URL validation before download.
- Europe PMC may contain both preprint and journal versions; merge by DOI, PMID, PMCID, title, and year.
