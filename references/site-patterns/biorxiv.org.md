---
domain: biorxiv.org
aliases: [bioRxiv]
updated: 2026-05-18
---

## Platform Characteristics

- bioRxiv is a life-science preprint server.
- Synthetic biology, genome engineering, metabolic engineering, and cell-free system work can appear here before journal publication.
- Preprints are not peer reviewed; keep them separate from peer-reviewed evidence when reliability matters.

## Effective Pattern

1. For DOI-known records, query the bioRxiv API by DOI.
2. For topic discovery, prefer Europe PMC preprint search or WebSearch scoped to `site:biorxiv.org`.
3. Extract title, authors, date, DOI, category, abstract, and PDF link when visible.
4. Mark `publication_type="preprint"` and keep `source_platforms` as `["biorxiv"]`.
5. Cross-check DOI in Crossref, OpenAlex, and Unpaywall for journal version or OA status.

## Useful URLs

```text
https://api.biorxiv.org/details/biorxiv/{doi}/na/json
https://www.biorxiv.org/search/{query}
https://www.biorxiv.org/content/{doi}v{version}
https://www.biorxiv.org/content/{doi}v{version}.full.pdf
```

## Known Traps

- The same work may later appear as a peer-reviewed journal article with a different landing page.
- DOI version suffixes and article versions matter; preserve version when present.
- Do not mix bioRxiv preprints silently with peer-reviewed PubMed results.
