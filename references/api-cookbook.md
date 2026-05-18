# Academic Platform API Cookbook

各学术平台 API 调用速查。所有示例均可直接复制执行。

---

## arXiv

**根 URL**：`https://export.arxiv.org/api/query`  
**鉴权**：无需  
**格式**：Atom XML  
**速率**：建议 3 秒/请求（非官方限制）

### 搜索

```bash
# 按标题关键词搜索（最近 10 条）
curl -s "https://export.arxiv.org/api/query?search_query=ti:attention+mechanism&max_results=10&sortBy=submittedDate&sortOrder=descending"

# 按作者搜索
curl -s "https://export.arxiv.org/api/query?search_query=au:Vaswani_A&max_results=20"

# 复合查询：标题 AND 分类
curl -s "https://export.arxiv.org/api/query?search_query=ti:transformer+AND+cat:cs.LG&max_results=10"

# 分页（第 11-20 条）
curl -s "https://export.arxiv.org/api/query?search_query=ti:diffusion+model&start=10&max_results=10"
```

**search_query 字段前缀**：

| 前缀 | 说明 |
|------|------|
| `ti:` | 标题 |
| `au:` | 作者（格式：`LastName_FirstInitial`） |
| `abs:` | 摘要 |
| `cat:` | 分类（如 `cs.AI`、`cs.LG`、`stat.ML`） |
| `all:` | 全字段搜索 |

**响应字段映射**（Atom XML `<entry>` 节点）：

| XML 路径 | 标准字段 |
|---------|---------|
| `<title>` | title |
| `<author><name>` | authors[] |
| `<summary>` | abstract |
| `<published>` | year（取前 4 位） |
| `<arxiv:doi>` | doi |
| `<id>`（末段） | arxiv_id |
| `<link rel="related" type="application/pdf" href>` | pdf_url |

**PDF 直链规律**：`https://arxiv.org/pdf/{arxiv_id}` （如 `https://arxiv.org/pdf/2301.00001`）

**BibTeX 导出**：`https://arxiv.org/bibtex/{arxiv_id}`

---

## Semantic Scholar

**根 URL**：`https://api.semanticscholar.org/graph/v1`  
**鉴权**：Header `x-api-key: YOUR_KEY`（免费注册，高频必需；低频可不加 Key）  
**格式**：JSON  
**速率**：无 Key 约 100 req/5min；有 Key 1 req/s

### 搜索论文

```bash
# 关键词搜索（返回指定字段）
curl -s "https://api.semanticscholar.org/graph/v1/paper/search?query=attention+is+all+you+need&fields=title,authors,year,abstract,citationCount,externalIds,openAccessPdf&limit=10" \
  -H "x-api-key: YOUR_KEY"

# 按 DOI 查询单篇
curl -s "https://api.semanticscholar.org/graph/v1/paper/DOI:10.18653/v1/P16-1162?fields=title,authors,abstract,citationCount,openAccessPdf" \
  -H "x-api-key: YOUR_KEY"

# 按 arXiv ID 查询
curl -s "https://api.semanticscholar.org/graph/v1/paper/ARXIV:1706.03762?fields=title,authors,year,citationCount,openAccessPdf" \
  -H "x-api-key: YOUR_KEY"

# 批量查询（POST，最多 500 篇）
curl -s -X POST "https://api.semanticscholar.org/graph/v1/paper/batch?fields=title,year,citationCount" \
  -H "Content-Type: application/json" \
  -d '{"ids":["DOI:10.xxx/xxx","ARXIV:2301.00001"]}' \
  -H "x-api-key: YOUR_KEY"
```

### 作者查询

```bash
# 按作者名搜索
curl -s "https://api.semanticscholar.org/graph/v1/author/search?query=Yann+LeCun&fields=name,affiliations,paperCount,citationCount" \
  -H "x-api-key: YOUR_KEY"

# 获取作者全部论文
curl -s "https://api.semanticscholar.org/graph/v1/author/{author_id}/papers?fields=title,year,citationCount&limit=100" \
  -H "x-api-key: YOUR_KEY"
```

### 引用/被引

```bash
# 获取引用该论文的文章
curl -s "https://api.semanticscholar.org/graph/v1/paper/{paper_id}/citations?fields=title,year,authors&limit=50" \
  -H "x-api-key: YOUR_KEY"

# 获取该论文引用的文章
curl -s "https://api.semanticscholar.org/graph/v1/paper/{paper_id}/references?fields=title,year,authors&limit=50" \
  -H "x-api-key: YOUR_KEY"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `title` | title |
| `authors[].name` | authors[] |
| `year` | year |
| `abstract` | abstract |
| `citationCount` | citation_count |
| `externalIds.DOI` | doi |
| `externalIds.ArXiv` | arxiv_id |
| `openAccessPdf.url` | pdf_url |

**注意**：`fields` 参数必须显式指定，否则默认只返回 `paperId` 和 `title`。

---

## Crossref

**根 URL**：`https://api.crossref.org`  
**鉴权**：无需；建议在请求中带 `mailto` 参数  
**格式**：JSON  
**适用**：跨学科 DOI、期刊、出版商、ISSN、参考文献基础核对

```bash
# 按 DOI 查询单篇
curl -s "https://api.crossref.org/works/10.1038/nature12373?mailto=your@email.com"

# 关键词搜索
curl -s "https://api.crossref.org/works?query.title=graph+neural+network&rows=10&mailto=your@email.com"

# 期刊 ISSN 查询
curl -s "https://api.crossref.org/journals/2041-1723/works?rows=10&mailto=your@email.com"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `message.title[0]` | title |
| `message.author[].given/family` | authors[] |
| `message.published-print.date-parts` / `published-online` | publication_date / year |
| `message.container-title[0]` | venue |
| `message.DOI` | doi |
| `message.type` | publication_type |
| `message.ISSN[]` | issn |
| `message.ISBN[]` | isbn |
| `message.license[].URL` | license |

**注意**：Crossref 不保证摘要和 PDF。它适合作为 DOI/出版信息的权威补全，不应替代全文获取。

---

## OpenAlex

**根 URL**：`https://api.openalex.org`  
**鉴权**：无需；建议带 `mailto` 参数  
**格式**：JSON  
**适用**：跨学科作者、机构、概念、引用关系和开放获取状态补充

```bash
# 关键词搜索
curl -s "https://api.openalex.org/works?search=large+language+models&per-page=10&mailto=your@email.com"

# 字段选择：限制返回字段以提升速度并降低 token 消耗
curl -s "https://api.openalex.org/works?search=synthetic+biology+gene+circuit&per-page=10&select=id,title,authorships,publication_year,cited_by_count,doi,primary_location,open_access,concepts&mailto=your@email.com"

# 按 DOI 查询
curl -s "https://api.openalex.org/works/https://doi.org/10.1038/nature12373?mailto=your@email.com"

# 作者搜索
curl -s "https://api.openalex.org/authors?search=Yann+LeCun&per-page=10&mailto=your@email.com"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `title` | title |
| `authorships[].author.display_name` | authors[] |
| `publication_year` | year |
| `publication_date` | publication_date |
| `primary_location.source.display_name` | venue |
| `doi` | doi |
| `type` | publication_type |
| `cited_by_count` | citation_count |
| `open_access.oa_status` | open_access_status |
| `primary_location.pdf_url` | pdf_url |
| `id` | openalex_id |
| `concepts[]` | openalex_concepts[] |

**注意**：OpenAlex 的概念分类适合跨学科召回，但具体期刊/会议质量仍应按 discipline profile 判断。

---

## OpenAlex 合成生物学查询（推荐写法）

OpenAlex 在合成生物学检索中适合作为跨学科召回与元数据补全来源。优先使用 `search=` 覆盖主题关键词，再用年份、类型、OA 或已验证的 concept ID 做辅助过滤。

### 正确的 search 关键词查询

```bash
# 用 search= 而非仅靠 concepts.id，获取更高相关性的结果
curl -s "https://api.openalex.org/works?search=synthetic+biology+metabolic+engineering+CRISPR+gene+circuit&filter=publication_year:2024-2026,type:journal-article&sort=cited_by_count:desc&per-page=10&select=id,title,authorships,publication_year,cited_by_count,doi,primary_location,open_access,concepts&mailto=your@email.com" \
  -H "User-Agent: academic-search-skill/1.x (mailto:your@email.com)"
```

### 避免的写法

```bash
# 错误 1：不要用管道符拼接 concepts.id 的 OR 条件，容易触发 400 或语义不符合预期
curl -s "https://api.openalex.org/works?filter=concepts.id:C169760540|or.concepts.id:C121457385"

# 错误 2：不要只用宽泛 concepts.id 过滤合成生物学主题，结果会混入大量相邻学科
curl -s "https://api.openalex.org/works?filter=concepts.id:C150903083"
```

### concepts.id 参考与使用边界

- `C150903083`：Biotechnology，可能覆盖合成生物学，但范围偏宽。
- 使用前先查询概念端点：`https://api.openalex.org/concepts?search=synthetic+biology`。
- concept ID 只能作为辅助过滤信号，不应替代 `search=` 关键词相关性。
- 当 concept ID 不确定时，优先分多组 `search=` 查询，再按标题、摘要、concepts 和 venue 人工/规则筛选。

### search + concepts.id 组合

```bash
# search 覆盖核心词，concepts.id 仅作辅助过滤；ID 必须先验证精确性
curl -s "https://api.openalex.org/works?search=synthetic+biology+gene+circuit&filter=concepts.id:C150903083,publication_year:2024-2026&sort=cited_by_count:desc&per-page=10&select=id,title,authorships,publication_year,cited_by_count,doi,primary_location,open_access,concepts&mailto=your@email.com" \
  -H "User-Agent: academic-search-skill/1.x (mailto:your@email.com)"
```

### 合成生物学字段关注点

| OpenAlex 字段 | 用途 |
|---------------|------|
| `title` | 判断主题相关性 |
| `authorships[]` | 作者、机构、国家和作者身份消歧 |
| `publication_year` | 年份过滤和同年引用比较 |
| `cited_by_count` | OpenAlex 自有引用计数，不能等同 Google Scholar |
| `primary_location` | 首选来源、期刊、OA 页面和 PDF 候选 |
| `open_access` | OA 状态补充，精确 PDF 仍优先用 Unpaywall 验证 |
| `concepts[]` | 学科标签和 score，用于辅助相关性判断 |
| `doi` | DOI 精确查询、Crossref/Unpaywall 合并和去重 |

---

## Unpaywall

**根 URL**：`https://api.unpaywall.org/v2`  
**鉴权**：无需；必须带 email 参数  
**格式**：JSON  
**适用**：开放获取状态、合法 OA PDF 链接、出版商访问限制判定

```bash
# 按 DOI 查询开放获取状态
curl -s "https://api.unpaywall.org/v2/10.1038/nature12373?email=your@email.com"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `doi` | doi |
| `title` | title |
| `year` | year |
| `journal_name` | venue |
| `is_oa` + `oa_status` | open_access_status |
| `best_oa_location.url_for_pdf` | pdf_url |
| `best_oa_location.license` | license |

**full_text_status 判定**：

| 条件 | 状态 |
|------|------|
| `best_oa_location.url_for_pdf` 存在且响应为 PDF | `open_pdf` |
| `is_oa=false` | `no_open_pdf` |
| 出版商页面存在但 PDF 需要登录/订阅 | `needs_institution` |
| PDF URL 返回 HTML | `html_not_pdf` |
| 403、Cloudflare、验证码 | `anti_bot_blocked` |

---

## PubMed（NCBI E-utilities）

**根 URL**：`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`  
**鉴权**：无需（有 API Key 可提升速率）  
**格式**：XML / JSON  
**速率**：无 Key 3 req/s；有 Key 10 req/s；请求加 `&email=your@email.com`

### 三步流程

```bash
# Step 1：esearch — 搜索，获取 PMID 列表
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=CRISPR+gene+editing&retmax=20&retmode=json&email=your@email.com"

# Step 2：efetch — 按 PMID 批量获取详情（XML 格式，含摘要）
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=12345678,23456789&rettype=abstract&retmode=xml&email=your@email.com"

# Step 3（可选）：elink — 获取相关文献
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=pubmed&db=pubmed&id=12345678&linkname=pubmed_pubmed&retmode=json&email=your@email.com"
```

**元数据/摘要获取**（`esummary` 返回 JSON DocSum 元数据；需要摘要正文时改用 `efetch` XML）：

```bash
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id=12345678&retmode=json&email=your@email.com"
```

**响应字段映射**（`esummary` / DocSum JSON）：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `result[pmid].title` | title |
| `result[pmid].authors[].name` | authors[] |
| `result[pmid].pubdate`（前 4 位） | year |
| `result[pmid].source` | venue |
| `result[pmid].articleids[type=doi].value` | doi |
| `result[pmid].uid` | pubmed_id |

---

## Europe PMC

**根 URL**：`https://www.ebi.ac.uk/europepmc/webservices/rest`
**鉴权**：无需
**格式**：JSON / XML
**适用**：生命科学开放全文、PMCID、预印本、引用补充、MeSH/全文字段补全

```bash
# 关键词搜索
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=synthetic+biology+gene+circuit&format=json&pageSize=10"

# DOI 精确查询
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI:%2210.1038/s41587-020-0500-9%22&format=json"

# 预印本搜索（Europe PMC preprint records）
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=synthetic+biology+SRC:PPR&format=json&pageSize=10"

# 获取 Europe PMC 全文 XML（source/id 来自搜索结果，如 PMC/PMC1234567）
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/{source}/{id}/fullTextXML"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `resultList.result[].title` | title |
| `authorString` | authors[] |
| `pubYear` | year |
| `journalTitle` | venue |
| `doi` | doi |
| `pmid` | pubmed_id |
| `pmcid` | pmcid |
| `pubTypeList.pubType[]` | publication_type |
| `isOpenAccess` | open_access_status |
| `hasPDF` / `inEPMC` | full_text_status 候选信号 |

**注意**：`isOpenAccess=true`、`hasPDF=true` 需要继续验证 URL 和 Content-Type 后才能标记为 `open_pdf`。

---

## bioRxiv / medRxiv

**根 URL**：`https://api.biorxiv.org`
**鉴权**：无需
**格式**：JSON
**适用**：生命科学和医学预印本；合成生物学最新进展扫描

```bash
# 按 DOI 查询 bioRxiv 记录
curl -s "https://api.biorxiv.org/details/biorxiv/10.1101/2024.01.01.123456/na/json"

# 按日期窗口获取 bioRxiv 记录（可分页）
curl -s "https://api.biorxiv.org/details/biorxiv/2026-01-01/2026-01-31/0/json"

# medRxiv 同样使用 details/medrxiv
curl -s "https://api.biorxiv.org/details/medrxiv/2026-01-01/2026-01-31/0/json"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `collection[].title` | title |
| `collection[].authors` | authors[] |
| `collection[].date` | publication_date / year |
| `collection[].doi` | doi |
| `collection[].category` | keywords[] |
| `collection[].abstract` | abstract |
| `collection[].published` | publication_type 补充信号 |

**注意**：bioRxiv API 适合 DOI 和日期窗口检索；主题关键词发现优先用 Europe PMC 的 preprint 索引或 WebSearch scoped 到 `site:biorxiv.org`。所有结果标记为 `publication_type="preprint"`，不要和 peer-reviewed 结果静默混排。

---

## NCBI Life-Science Databases

**根 URL**：`https://eutils.ncbi.nlm.nih.gov/entrez/eutils/`
**鉴权**：无需（有 API Key 可提升速率）
**格式**：XML / JSON
**适用**：合成生物学中的基因、序列、SRA/GEO 数据集、BioProject、BioSample 等 accession 补全

```bash
# Gene：按基因和物种搜索
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gene&term=araC%5BGene%20Name%5D+AND+Escherichia+coli%5BOrganism%5D&retmode=json&email=your@email.com"

# Nucleotide：按 accession 查询序列记录
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=nucleotide&id=NC_000913&retmode=json&email=your@email.com"

# SRA：按关键词搜索测序数据
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=sra&term=synthetic+biology+Escherichia+coli&retmode=json&email=your@email.com"

# GEO DataSets：按关键词搜索表达数据
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=gds&term=metabolic+engineering+yeast&retmode=json&email=your@email.com"

# elink：从 PubMed 记录跳转关联数据
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/elink.fcgi?dbfrom=pubmed&db=sra&id={pmid}&retmode=json&email=your@email.com"
```

**字段写入建议**：

| NCBI 来源 | 标准字段 |
|-----------|----------|
| Gene symbol / description | `gene_symbols` |
| Nucleotide / GenBank / RefSeq accession | `sequence_accessions` |
| SRA run / study accession | `sra_accessions` |
| GEO accession | `geo_accessions` |
| Organism / BioSample metadata | `organism`、`strain`、`chassis` |

**注意**：NCBI 记录用于补全工程对象和数据集，不应替代论文来源。引用论文仍优先使用 PubMed、Europe PMC、Crossref、OpenAlex。

---

## UniProt

**根 URL**：`https://rest.uniprot.org`
**鉴权**：无需
**格式**：JSON / TSV / FASTA
**适用**：蛋白 accession、功能注释、基因名、物种和序列信息

```bash
# 搜索蛋白记录
curl -s "https://rest.uniprot.org/uniprotkb/search?query=gene:araC+AND+organism_name:%22Escherichia+coli%22&fields=accession,id,protein_name,gene_names,organism_name,cc_function&format=json&size=10"

# 按 accession 查询单条记录
curl -s "https://rest.uniprot.org/uniprotkb/P0A9E0.json"

# TSV 输出便于表格处理
curl -s "https://rest.uniprot.org/uniprotkb/search?query=synthetic+biology&fields=accession,protein_name,gene_names,organism_name&format=tsv&size=10"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `primaryAccession` | protein_accessions[] |
| `genes[].geneName.value` | gene_symbols[] |
| `organism.scientificName` | organism |
| `proteinDescription.recommendedName.fullName.value` | keywords[] / 备注 |
| `comments[type=FUNCTION]` | data_availability 或摘要补充说明 |

**注意**：UniProt 是蛋白和功能注释来源，不是论文排序来源。用于合成生物学检索时，应把 accession 和功能说明回填到已确认论文的元数据中。

---

## Papers with Code

**根 URL**：`https://paperswithcode.com/api/v1`  
**鉴权**：无需  
**格式**：JSON  
**速率**：无官方说明，适度使用

```bash
# 搜索论文
curl -s "https://paperswithcode.com/api/v1/papers/?q=object+detection&items_per_page=10"

# 获取论文详情
curl -s "https://paperswithcode.com/api/v1/papers/{paper_id}/"

# 获取论文对应代码仓库
curl -s "https://paperswithcode.com/api/v1/papers/{paper_id}/repositories/"

# 获取论文在 benchmark 上的结果
curl -s "https://paperswithcode.com/api/v1/papers/{paper_id}/results/"

# 按方法搜索
curl -s "https://paperswithcode.com/api/v1/methods/?q=transformer"
```

**响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `title` | title |
| `authors` | authors[] |
| `published` | year（前 4 位） |
| `abstract` | abstract |
| `arxiv_id` | arxiv_id |
| `url_pdf` | pdf_url |

**独特价值**：`repositories` 端点可直接获取论文对应 GitHub 仓库（stars、框架、官方/非官方标注）。

---

## ACM Digital Library

**官方 API**：无公开免费 API  
**推荐方式**：WebFetch + Jina，或 CDP  
**DOI 前缀**：`10.1145/`

```bash
# 通过 DOI 获取页面（Jina 转 Markdown）
curl -s "https://r.jina.ai/dl.acm.org/doi/10.1145/3292500.3330701"

# 获取 BibTeX（无需登录）
curl -s "https://dl.acm.org/action/exportCitation?doi=10.1145%2F3292500.3330701&format=bibtex&downloadName=acm-bibtex"

# 直接访问 DOI 页面（JSON-LD 含结构化元数据）
curl -s "https://dl.acm.org/doi/10.1145/3292500.3330701" | grep -o '"@type".*"Article"[^}]*}'
```

**BibTeX 导出 URL 格式**：
```
https://dl.acm.org/action/exportCitation?doi={URL编码后的DOI}&format=bibtex
```
DOI 中的 `/` 编码为 `%2F`。

**注意**：该端点在部分网络环境下会返回 Cloudflare challenge 或 HTML 错页，不一定稳定；若未返回 BibTeX 文本，改用 CDP 点击页面上的导出按钮。

**JSON-LD 提取**（页面 `<script type="application/ld+json">` 中）：含 `name`（标题）、`author`、`datePublished`、`description`（摘要）。

---

## IEEE Xplore

**官方 API**：需机构订阅 Key（`https://developer.ieee.org`）  
**无 Key 时**：WebFetch / Jina 抓公开摘要页  
**文章 URL 格式**：`https://ieeexplore.ieee.org/document/{arnumber}/`

```bash
# 有 Key 时：搜索 API
curl -s "https://ieeexploreapi.ieee.org/api/v1/search/articles?querytext=deep+learning&max_records=10&apikey=YOUR_KEY"

# 无 Key：Jina 抓摘要页
curl -s "https://r.jina.ai/ieeexplore.ieee.org/document/9607200/"

# 直接抓页面（JSON-LD 在 <script> 中）
curl -s -A "Mozilla/5.0" "https://ieeexplore.ieee.org/document/9607200/"
```

**有 Key 时响应字段映射**：

| JSON 字段 | 标准字段 |
|-----------|---------|
| `title` | title |
| `authors.authors[].full_name` | authors[] |
| `publication_year` | year |
| `abstract` | abstract |
| `doi` | doi |
| `pdf_url` | pdf_url |
| `article_number` | ieee_id |

---

## Google Scholar

**官方 API**：无  
**唯一可靠方式**：CDP 浏览器自动化（直连用户 Chrome）  
**不要尝试**：WebFetch、curl、WebSearch 搜索 scholar.google.com

### CDP 操作流程

```bash
# 1. 确保 CDP Proxy 就绪
bash ~/.claude/skills/academic-search/scripts/check-deps.sh

# 2. 打开 Google Scholar 搜索页
TARGET=$(curl -s "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/new?url=https://scholar.google.com" | node -p "JSON.parse(require('fs').readFileSync(0, 'utf8')).targetId")

# 3. 用搜索框搜索（GUI 方式，最稳定）
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/eval?target=$TARGET" \
  -d 'document.querySelector("input[name=q]").value = "attention is all you need"'
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/click?target=$TARGET" -d 'button[type=submit], input[type=submit]'

# 4. 等待结果加载后提取
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/eval?target=$TARGET" -d '
JSON.stringify(Array.from(document.querySelectorAll(".gs_ri")).slice(0,10).map(el => ({
  title: el.querySelector(".gs_rt a")?.textContent?.trim(),
  link: el.querySelector(".gs_rt a")?.href,
  authors_venue: el.querySelector(".gs_a")?.textContent?.trim(),
  cited_by: el.querySelector(".gs_fl a")?.textContent?.match(/Cited by (\d+)/)?.[1]
})))
'

# 5. 完成后关闭 tab
curl -s "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/close?target=$TARGET"
```

**主要用途**：获取引用数（Scholar 引用数最全面）、发现其他平台未收录的论文、查看相关论文推荐。

**注意**：操作间隔不要过短，避免触发 CAPTCHA。详见 `site-patterns/scholar.google.com.md`。

---

## CNKI（中国知网）

**官方 API**：无公开 API
**唯一可靠方式**：CDP 浏览器自动化（直连用户 Chrome，需携带机构登录态）
**不要尝试**：curl 直接爬取（反爬严重，结果为 JS 渲染页）、任何第三方非官方 API
**主要使用场景**：中文期刊论文、硕博学位论文、中文会议论文、被引/下载统计

### 登录态说明

| 访问级别 | 能获得什么 | 如何实现 |
|---------|-----------|---------|
| 未登录 | 标题、作者、来源、年份、摘要（部分截断） | CDP 直接打开 cnki.net |
| 机构 IP / 机构账号登录 | 全文 CAJ / PDF 下载链接 | 用户在 Chrome 中完成机构认证后再用 CDP |
| 个人 CNKI 账号 | 引用/下载统计、收藏记录 | 同上 |

> 通常仅需摘要和元数据时，未登录即可。如需全文下载链接，需用户先在 Chrome 完成机构认证。

### CDP 操作流程

```bash
# 1. 确保 CDP Proxy 就绪
bash ~/.claude/skills/academic-search/scripts/check-deps.sh

# 2. 打开知网检索页（KNS8 新版界面）
TARGET=$(curl -s "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/new?url=https://kns.cnki.net/kns8/defaultresult/index" \
  | node -p "JSON.parse(require('fs').readFileSync(0, 'utf8')).targetId")

# 3. 等待页面加载（JS 渲染较慢）
sleep 3

# 4. 填入搜索词
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/eval?target=$TARGET" \
  -d 'document.querySelector("#txt_SearchText").value = "大语言模型 时序预测"'

# 5. 点击检索按钮
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/click?target=$TARGET" \
  -d '#btnSearch'

# 6. 等待结果列表渲染
sleep 3

# 7. 提取结果（最多 20 条）
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/eval?target=$TARGET" -d '
JSON.stringify(
  Array.from(document.querySelectorAll(".result-table-list tbody tr")).slice(0, 20).map(tr => ({
    title:     tr.querySelector("td.name a")?.textContent?.trim(),
    url:       tr.querySelector("td.name a")?.href,
    authors:   tr.querySelector("td.author")?.textContent?.trim(),
    source:    tr.querySelector("td.source a")?.textContent?.trim(),
    date:      tr.querySelector("td.date")?.textContent?.trim(),
    database:  tr.querySelector("td.db")?.textContent?.trim(),
    cite:      tr.querySelector("td.quote a")?.textContent?.trim(),
    download:  tr.querySelector("td.download a")?.textContent?.trim()
  }))
)
'

# 8. 关闭 tab
curl -s "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/close?target=$TARGET"
```

### 通过直接 URL 跳转（带预设关键词）

```bash
# 构造搜索 URL：crossids 限定期刊+学位论文+会议论文
QUERY=$(python3 -c "import urllib.parse; print(urllib.parse.quote('深度学习 时序'))")
TARGET=$(curl -s "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/new?url=https://kns.cnki.net/kns8/defaultresult/index?crossids=YSTT4HG0%2CLSTPFHG2%2CIPFD9Y60&korder=SU&kw=${QUERY}" \
  | node -p "JSON.parse(require('fs').readFileSync(0, 'utf8')).targetId")
sleep 4
# 然后执行步骤 7 提取结果
```

### 获取单篇详情（摘要、关键词、基金）

```bash
# 在详情页提取结构化元数据
curl -s -X POST "http://127.0.0.1:${CDP_PROXY_PORT:-3456}/eval?target=$TARGET" -d '
(() => {
  const get = sel => document.querySelector(sel)?.textContent?.trim() ?? null;
  const getAll = sel => Array.from(document.querySelectorAll(sel)).map(el => el.textContent.trim());
  return JSON.stringify({
    title:     get("h1.title") ?? get(".doc-top h1"),
    authors:   getAll(".author a"),
    source:    get(".source a"),
    date:      get(".date") ?? get(".info-item .date"),
    abstract:  get("#ChDivSummary") ?? get(".abstract-text"),
    keywords:  getAll(".keyword a"),
    fund:      get(".fund a"),
    doi:       get(".doi a"),
    cnki_url:  location.href
  });
})()
'
```

### crossids 数据库代码

| 代码 | 数据库 | 说明 |
|------|--------|------|
| `YSTT4HG0` | 中国学术期刊网络出版总库（CNKI） | 主力期刊库，最常用 |
| `LSTPFHG2` | 中国博硕士学位论文全文数据库 | 硕博论文 |
| `IPFD9Y60` | 中国重要会议论文全文数据库 | 会议论文 |
| `WSLHLHGH` | 中国重要报纸全文数据库 | 学术性低，一般不选 |
| `NYHFWBF4` | 中国年鉴网络出版总库 | 年鉴统计，专项使用 |

**建议默认组合**（学术搜索）：`YSTT4HG0,LSTPFHG2,IPFD9Y60`

### 响应字段映射

| DOM 元素 / 字段 | 标准 Schema 字段 |
|----------------|----------------|
| `td.name a` / `h1.title` | `title` |
| `td.author` / `.author a` | `authors[]` |
| `td.source a` / `.source a` | `venue` |
| `td.date` / `.date` | `year`（取前 4 位） |
| `td.quote a` | `citation_count` |
| `td.download a` | `download_count`（CNKI 特有） |
| `#ChDivSummary` | `abstract` |
| `.keyword a` | `keywords[]` |
| `.doi a` | `doi` |
| `location.href` | `cnki_url`（CNKI 特有） |

**注意**：`source_platforms` 中记为 `"cnki"`。详见 `site-patterns/cnki.net.md`。
