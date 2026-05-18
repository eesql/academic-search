---
domain: openalex.org
aliases: [OpenAlex, OpenAlex API]
updated: 2026-05-18
---

## Platform Characteristics

- OpenAlex is a free cross-disciplinary metadata graph covering works, authors, institutions, sources, publishers, funders, and concepts.
- No API key is required, but requests should include `mailto=` or a `User-Agent` with contact email for polite pool behavior.
- JSON responses are stable and can be made smaller with `select=`.
- Use OpenAlex for broad recall, DOI/venue/author/institution enrichment, concept tags, and citation counts. Do not treat OpenAlex citation counts as Google Scholar counts.

## Effective Pattern

1. Prefer `search=` for topic retrieval.
2. Add conservative filters such as `publication_year:2024-2026`, `type:journal-article`, `is_oa:true`, or `doi:{doi}`.
3. Use `select=` to fetch only needed fields.
4. For DOI-known records, use DOI exact lookup before keyword search.
5. Use `concepts[]` and `concepts.score` as auxiliary relevance signals, not as the only topical filter.
6. Merge results by DOI, PMID, arXiv ID, then title/year/author fuzzy matching.

## Common Filters

| Filter | Purpose | Example |
|--------|---------|---------|
| `publication_year:2024-2026` | Year range | `filter=publication_year:2024-2026` |
| `type:journal-article` | Publication type | `filter=type:journal-article` |
| `concepts.id:{id}` | Concept filter | `filter=concepts.id:C150903083` |
| `is_oa:true` | Open access only | `filter=is_oa:true` |
| `authorships.author.id:{id}` | Author works | `filter=authorships.author.id:A1969205032` |
| `doi:{doi}` | DOI exact match | `filter=doi:10.1038/s41586-023-06518-8` |

## Known Traps

### Trap 1: `concepts.id` OR syntax

Do not use pipe-style OR expressions such as:

```text
concepts.id:C169760540|or.concepts.id:C121457385
```

Prefer separate queries, validated concept filters, or broader `search=` keywords. If using OpenAlex filter syntax for multiple values, verify the exact syntax against the current API docs before relying on it in an automated workflow.

### Trap 2: broad concept IDs

Concepts such as Biotechnology can include synthetic biology, agriculture, plant science, neuroscience, or adjacent biotechnology papers. For synthetic biology tasks, use:

```text
search=synthetic+biology+gene+circuit&filter=concepts.id:C150903083
```

instead of:

```text
filter=concepts.id:C150903083
```

### Trap 3: OA metadata is not a verified PDF

`open_access` and `primary_location.pdf_url` are useful candidates, but `full_text_status="open_pdf"` should still be based on actual URL validation or Unpaywall confirmation.

### Trap 4: rate limits and large responses

Use `select=` and `per-page` limits for first-pass scans. Add a short delay for batch workflows and fall back to PubMed, Crossref, Semantic Scholar, or Unpaywall when OpenAlex is slow or rate-limited.

## Useful URLs

```text
https://api.openalex.org/works?search={query}
https://api.openalex.org/works?filter=doi:{doi}
https://api.openalex.org/concepts?search={query}
https://api.openalex.org/authors?search={author}
https://api.openalex.org/institutions?search={institution}
```

## Field Mapping

| OpenAlex Field | Standard Field |
|----------------|----------------|
| `id` | `openalex_id` |
| `title` | `title` |
| `authorships[].author.display_name` | `authors[]` |
| `authorships[].author.orcid` | `orcid[]` |
| `publication_year` | `year` |
| `publication_date` | `publication_date` |
| `primary_location.source.display_name` | `venue` |
| `doi` | `doi` |
| `type` | `publication_type` |
| `cited_by_count` | `citation_count` |
| `open_access.oa_status` | `open_access_status` |
| `primary_location.pdf_url` | `pdf_url` candidate |
| `concepts[]` | `openalex_concepts[]` |

## Platform Split

| Scenario | Preferred Platform |
|----------|--------------------|
| High-recall cross-disciplinary search | OpenAlex `search=` |
| Biomedical precision and MeSH | PubMed / Europe PMC |
| Citation graph and author papers | Semantic Scholar, OpenAlex |
| OA status and legal PDF | Unpaywall first, OpenAlex as supplement |
| Publisher DOI metadata | Crossref |
