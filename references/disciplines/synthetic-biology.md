# Synthetic Biology Discipline Profile

## Use When

Use for synthetic biology, metabolic engineering, genome engineering, gene circuits, cell-free systems, biosensors, pathway engineering, chassis organisms, standardized biological parts, plasmids, and DBTL-style engineering workflows.

## Platform Route

| Need | Preferred Sources |
|------|-------------------|
| Peer-reviewed life-science papers | PubMed, Europe PMC |
| Open full text | PubMed Central, Europe PMC, Unpaywall |
| Recent preprints | bioRxiv, medRxiv when biomedical relevance is explicit |
| Cross-disciplinary metadata | OpenAlex, Crossref |
| DOI / publisher metadata | Crossref |
| Open access status | Unpaywall, OpenAlex |
| Genes, sequences, omics datasets | NCBI Gene, Nucleotide, SRA, GEO |
| Protein function and accessions | UniProt |
| Plasmids and vectors | Addgene |
| Standard biological parts | iGEM Registry, SynBioHub |
| Experimental protocols | protocols.io, supplementary materials |
| Patents and translation signals | Lens.org, Google Patents |

Keep paper sources separate from engineering-object sources. Use Addgene, iGEM Registry, SynBioHub, UniProt, NCBI, and protocols.io to enrich confirmed papers rather than to rank papers as if they were bibliographic databases.

For OpenAlex, prefer `search=` keyword queries for synthetic biology topics. Use `concepts.id` only after validating the concept ID with `https://api.openalex.org/concepts?search=synthetic+biology`; broad concepts such as Biotechnology can mix synthetic biology with adjacent plant, agricultural, neuroscience, or general biotechnology papers. Read `references/site-patterns/openalex.org.md` before relying on OpenAlex concept filters.

## Query Expansion

- Expand common synonyms: `synthetic biology` / `synbio`, `metabolic engineering` / `pathway engineering`, `gene circuit` / `genetic circuit`, `cell-free system` / `TXTL`, `chassis` / `host organism`.
- Include organism, strain, or chassis names when known: `Escherichia coli`, `Saccharomyces cerevisiae`, `Bacillus subtilis`, mammalian cells, cell-free extracts.
- Include engineering goal terms when relevant: biosensor, production titer, yield, productivity, pathway optimization, genetic toggle switch, logic gate, kill switch, biocontainment.
- Use identifiers when present: PMID, PMCID, DOI, GenBank accession, SRA accession, GEO accession, UniProt accession, Addgene plasmid ID, iGEM part ID, SBOL URI.
- For OpenAlex, build 2-3 `search=` queries around engineering terms before adding concept filters: `synthetic biology gene circuit`, `metabolic engineering pathway optimization`, `cell-free TXTL biosensor`.
- Separate engineering-method papers from purely descriptive biology papers unless the user explicitly asks for pathway discovery, gene function, or natural mechanism background.
- Keep preprints separate from peer-reviewed papers when safety, clinical, or translational claims matter.

## Ranking

Read `references/rankings/synthetic-biology-ranking.md` before prioritizing synthetic biology papers, especially when the user asks for buildability, reproducibility, translation, or latest progress.

1. Exact match to the biological system, chassis, pathway, or engineering objective.
2. Peer-reviewed papers for established evidence; recent bioRxiv papers for latest-progress tasks.
3. Reproducibility signals: sequence accessions, plasmid IDs, part IDs, SBOL records, protocols, supplementary data, and clear strain/construct descriptions.
4. Journal/source quality and field relevance, such as Nature Biotechnology, ACS Synthetic Biology, Nucleic Acids Research, Metabolic Engineering, Biotechnology and Bioengineering, and Synthetic Biology.
5. Citation count only within comparable publication years; do not penalize very recent preprints or new engineering demonstrations solely for low citations.
6. Patent, Addgene availability, or iGEM reuse signals when the user asks about translation, adoption, or buildability.

## Output Fields

Include PMID, PMCID, DOI, publication type, peer-reviewed/preprint status, organism, strain, chassis, pathway, engineering goal, experimental system, gene symbols, protein accessions, sequence accessions, GEO/SRA accessions, plasmid IDs, iGEM part IDs, SBOL IDs, protocol URL, data availability, open_access_status, and full_text_status when available.

When using OpenAlex, also include `openalex_id`, `openalex_concepts`, OpenAlex citation count source notes, and the selected `search=` query or concept filter used for retrieval when relevant.

## Safety Boundary

Do not provide operational wet-lab instructions, optimization protocols, or design details that would enable harmful biological construction. For dual-use or biosafety-sensitive topics, summarize literature at a high level and prefer safety, governance, detection, or risk-assessment sources.
