# Week 05 - Context Engineering and Advanced RAG Project Summary

This repository documents the **Week 05** guided lab work from the **AI Engineer Essentials** course by **Zuu Crew**.

The project centers on **context engineering for RAG systems** using the **Nawaloka Hospital website** as the knowledge source. The learning path begins with browser-based crawling for JavaScript-rendered pages, moves into chunking and vector indexing, and then extends into **modern LCEL-based RAG**, **semantic caching with CAG**, **corrective retrieval with CRAG**, and **prompt-structure thinking for KV-cache efficiency**.

This README is written as a **learning showcase** based on the material covered in:

- `notebooks/`
- `src/`
- `config/`
- `LEARNING_GUIDE.md`

Credit goes to **the tutor and the Zuu Crew teaching material** for the repo design, guided exercises, architecture direction, and instructional content behind this project.

## Important Note

The notebooks and the codebase do not cover the exact same surface area:

- the notebooks mainly demonstrate **crawling**, **3 chunking strategies**, **vector indexing**, and **RAG/CAG/CRAG**
- the source code and `LEARNING_GUIDE.md` extend the material into **5 chunking strategies**, **semantic cache design**, **corrective retrieval design**, and **KV-cache-oriented prompt structure**

## What Was Built

This project builds a **context engineering pipeline** around the Nawaloka Hospital website:

```text
Website
  -> Playwright crawl
  -> HTML cleanup and Markdown conversion
  -> JSONL corpus creation
  -> chunking
  -> embeddings
  -> Chroma vector index
  -> retrieval
  -> grounded answer generation
  -> cache / corrective retrieval
```

The core engineering lesson throughout the repo is that answer quality depends on the full system, not just the model:

- crawl quality affects corpus quality
- corpus quality affects chunk quality
- chunk quality affects retrieval quality
- retrieval quality affects answer quality
- caching affects latency and cost
- prompt structure affects grounding, consistency, and runtime behavior

## What Was Learned

### 1. Context engineering as a system design problem

This repo shows that context engineering is the discipline of deciding:

- what information reaches the model
- how that information is split
- how much of it is retrieved
- how it is formatted
- when previous work can be reused through caching

The main takeaway is that strong RAG systems are built through **data handling, retrieval design, and application structure**, not only through prompt writing.

### 2. Web crawling for JavaScript-heavy sources

The project uses **Playwright** instead of plain HTTP scraping because modern sites often render content dynamically.

Main takeaways:

- browser rendering matters for real-world RAG ingestion
- BFS crawling gives controlled coverage across depth levels
- internal-link filtering is necessary to avoid noisy expansion
- Markdown conversion makes downstream chunking easier
- polite delays and content filtering are part of production-minded ingestion

### 3. Chunking as a retrieval quality lever

The repo teaches that chunking is a design choice with tradeoffs across:

- precision
- recall
- latency
- vector count
- storage size
- generation context quality

The codebase covers:

- semantic chunking
- fixed-window chunking
- sliding-window chunking
- parent-child chunking
- late chunking

### 4. Vector indexing and retrieval

The project shows how crawled content becomes a searchable knowledge base:

- chunk text is converted into embeddings
- embeddings are stored in **ChromaDB**
- metadata such as URL, title, strategy, and chunk index stay attached to each vector
- retrieval then supplies evidence for grounded generation

### 5. Modern RAG, CAG, and CRAG patterns

This repo goes beyond baseline RAG and covers three answer-generation paths:

- **RAG** as the standard retrieval-plus-generation baseline
- **CAG** for semantic cache hits on repeated or paraphrased questions
- **CRAG** for self-correcting retrieval when confidence is weak

This makes the project a stronger showcase of applied AI engineering than a simple "chat with documents" demo.

### 6. Prompt structure and KV-cache awareness

`LEARNING_GUIDE.md` and the prompt templates add another layer of learning:

- stable prompt prefixes matter
- dynamic evidence should be separated cleanly
- grounded response format matters for consistency
- safety constraints belong in prompt design

KV-cache is covered conceptually here as a prompt-structure optimization idea, even though it is not implemented as a standalone runtime module.

## Current Project Outputs

The current repo already contains generated artifacts from the workflow:

- `44` crawled Markdown pages in `data/nawaloka_markdown/`
- `44` JSONL source documents in `data/nawaloka_docs.jsonl`
- `1106` semantic chunks in `data/chunks_semantic.jsonl`
- `1044` fixed-window chunks in `data/chunks_fixed.jsonl`
- `1791` sliding-window chunks in `data/chunks_sliding.jsonl`
- a persisted Chroma SQLite file in `data/vectorstore/chroma.sqlite3`

These outputs make the repo a concrete showcase of the pipeline, not only a notebook-only exercise.

## Detailed Notebook Learnings

### `notebooks/01_crawl_nawaloka.ipynb`

This notebook covers how the ingestion pipeline starts.

Main topics:

- installing **Playwright** and browser binaries directly inside a notebook
- preparing the notebook environment with `python-dotenv`, `beautifulsoup4`, `markdownify`, and `nest-asyncio`
- handling notebook execution on Windows where asyncio and Playwright can conflict
- loading `.env` safely and supporting either `OPENROUTER_API_KEY` or `OPENAI_API_KEY`
- validating configuration before running the pipeline
- importing service-layer code from `src/` instead of redefining logic inside the notebook
- defining crawl seeds with a base URL, multiple start paths, exclude patterns, max depth, and polite request delay
- using `NawalokaWebCrawler` as a reusable service
- saving crawl results in two useful formats: individual Markdown files and one JSONL corpus
- performing basic quality checks on a crawl through counts, file size checks, and random samples

Key implementation details:

- crawl target is the Nawaloka site
- crawl depth is set to **3**
- request delay is **2.0 seconds**
- output files include Markdown pages and `nawaloka_docs.jsonl`
- file naming is based on URL path normalization

### `notebooks/02_chunk_and_embed.ipynb`

This notebook covers how crawled documents become a searchable vector index.

Main topics:

- loading the JSONL corpus produced by notebook 01
- understanding why chunking happens before vector indexing
- importing chunking logic from the application layer instead of writing it inline
- running three demo strategies from the notebook: `semantic_chunk`, `fixed_chunk`, and `sliding_chunk`
- saving chunk outputs back to JSONL for inspection and reuse
- cleaning the existing vector store directory to avoid corruption issues
- initializing embeddings through a provider factory instead of hardcoding the model client
- combining chunks from multiple strategies into one vector index
- transforming raw chunk dictionaries into LangChain `Document` objects
- attaching useful metadata to each vector: URL, title, strategy, and chunk index
- persisting a Chroma collection locally
- running a similarity sanity check after indexing

Key implementation details:

- embeddings are created through `get_default_embeddings()`
- vector store collection name is `nawaloka`
- the notebook demonstrates **3 chunking strategies**, even though the codebase supports **5**
- semantic, fixed, and sliding chunks are merged into one collection

### `notebooks/03_chat_with_web_demo.ipynb`

This notebook covers how the indexed knowledge base becomes a usable AI assistant.

Main topics:

- reconnecting to a persisted Chroma vector store
- creating a retriever with `search_type="similarity"`
- configuring `k` using shared config values
- initializing both the embedding model factory and the chat LLM factory
- instantiating three service-layer chat patterns: `RAGService`, `CAGService`, and `CRAGService`
- testing **standard RAG** as the baseline
- creating a **semantic cache** using `CAGCache`
- loading known FAQs from configuration into the cache
- understanding FAQ warming: first register FAQ questions, then optionally pre-generate answers with RAG
- comparing latency, cache hits, document usage, confidence, and correction behavior
- running one user question through all three systems side by side
- summarizing the strengths of RAG, CAG, and CRAG for different query types

Key implementation details:

- cache similarity threshold is set to **0.90**
- history TTL is **24 hours**
- CRAG expands retrieval from `top_k` to `expanded_k`
- the notebook includes both performance comparison and readiness checks for service initialization

## Source Code Learnings

### 1. Package structure and architecture boundaries

The package structure under `src/context_engineering/` is one of the main engineering lessons in this repo.

Key points covered:

- `__init__.py` at the package root exposes the intended public API
- `application/` contains use cases and orchestration logic
- `domain/` contains core models, prompts, and helper functions
- `infrastructure/` contains provider-specific integration points
- package-level exports make notebook imports cleaner and more intentional
- placeholder packages for API, DB, monitoring, tools, and evaluation signal planned extensibility

Relevant files:

- `src/context_engineering/__init__.py`
- `src/context_engineering/application/__init__.py`
- `src/context_engineering/domain/__init__.py`
- `src/context_engineering/infrastructure/__init__.py`
- `src/context_engineering/application/chat_service/__init__.py`
- `src/context_engineering/application/ingest_documents_service/__init__.py`
- `src/context_engineering/domain/prompts/__init__.py`
- `src/context_engineering/infrastructure/llm_providers/__init__.py`

### 2. Configuration system

`src/context_engineering/config.py` is one of the most important files in the repo.

Key points covered:

- loading YAML config files through helper functions
- safe nested config access through `_get_nested()`
- computing project paths relative to the package location
- separating non-secret configuration from secrets in `.env`
- abstracting provider choice through `PROVIDER`, `MODEL_TIER`, and `OPENROUTER_BASE_URL`
- resolving model names through `get_chat_model()` and `get_embedding_model()`
- centralizing defaults for generation, embedding, retrieval, chunking, caching, correction, and crawling
- flattening FAQs from `config/faqs.yaml`
- mapping provider names to environment variables through `get_api_key()`
- validating runtime prerequisites through `validate()`
- dumping active settings for debugging through `dump()`

Important config values exposed by this module:

- provider default: `openai`
- model tier: `general`
- retrieval top-k: **4**
- retrieval threshold: **0.7**
- CAG similarity threshold: **0.90**
- CRAG confidence threshold: **0.6**
- CRAG expanded retrieval: **8**

### 3. Domain models and utilities

#### `src/context_engineering/domain/models.py`

This file formalizes the core language of the project.

Key points covered:

- `Document` models a crawled page with URL, title, content, and metadata
- `Chunk` models a chunk with strategy, source, and ordering information
- `Evidence` models retrieved support for answer generation
- `RAGQuery` models query-time options
- `RAGResponse` models output, evidence, confidence, timing, and cache metadata
- `__post_init__` validation is used to fail early on invalid inputs

Useful detail:

- `Chunk.__post_init__` currently validates only `semantic`, `fixed`, and `sliding`, which reveals a mismatch with the broader 5-strategy design in `chunkers.py`

#### `src/context_engineering/domain/utils.py`

This file contains the helper logic that supports grounded answering and confidence estimation.

Key points covered:

- `format_docs()` converts retrieved LangChain documents into a structured context block
- source formatting includes URL, title, and preview content
- `calculate_confidence()` uses a heuristic instead of an LLM judge
- confidence combines keyword overlap, average document length, and strategy diversity
- `extract_citations()` detects `[URL]` references
- `truncate_text()` prepares short evidence snippets safely

Confidence weights used here:

- `0.5` keyword overlap
- `0.3` content richness
- `0.2` strategy diversity

#### `src/context_engineering/domain/prompts/rag_templates.py`

This file shows that prompt engineering belongs in code, not scattered across notebooks.

Key points covered:

- `RAG_TEMPLATE` constrains the assistant to the retrieved context
- the prompt enforces grounded answering, inline citations, and no medical diagnosis
- the response format is structured into key facts, answer, and contact suggestion
- `SYSTEM_HEADER`, `EVIDENCE_SLOT`, `USER_SLOT`, and `ASSISTANT_GUIDANCE` support reusable prompt composition
- `build_rag_prompt()` and `build_system_message()` separate prompt construction from calling code

## Ingestion and Chunking Logic

### `src/context_engineering/application/ingest_documents_service/web_crawler.py`

This file contains the main crawling implementation and covers some of the most practical engineering details in the repo.

Key points covered:

- `NawalokaWebCrawler` encapsulates base URL, depth, exclusions, visited URLs, and collected documents
- `_run_async_sync()` bridges async Playwright code into sync notebook use
- Windows and Jupyter need special event-loop handling for Playwright
- `should_crawl()` filters already-visited URLs, off-domain URLs, excluded paths, and media file extensions
- `extract_content()` removes noisy elements like `script`, `style`, `nav`, `footer`, `aside`, `noscript`, and `iframe`
- headings are collected from `h1` to `h4`
- internal links are normalized with `urljoin`
- fragments and query parameters are removed from discovered links
- multiple selectors are tried to find meaningful page content: `div#root`, `main`, `article`, content-like containers, then `body`
- rendered HTML is converted into Markdown with `markdownify`
- regex cleanup removes JavaScript warnings and excessive blank lines
- `crawl_async()` performs **breadth-first crawling** with a queue
- the crawler opens Chromium headlessly, waits for rendering, scrolls for lazy loading, extracts HTML, stores substantial documents, and adds new URLs to the queue
- request delays are used for politeness

Key implementation details:

- content shorter than 100 characters is skipped
- crawl progress prints docs saved, visited URLs, and queue size
- the crawler includes explicit 404 and network error handling

### `src/context_engineering/application/ingest_documents_service/chunkers.py`

This file covers most of the retrieval design tradeoffs in the project.

#### Shared utility: `count_tokens()`

Key points covered:

- token counting uses `tiktoken`
- token-aware splitting matters for LLM usage
- the code falls back to `cl100k_base` if model-specific encoding is unavailable

#### `semantic_chunk()`

Key points covered:

- Markdown headings are used as semantic boundaries
- `MarkdownHeaderTextSplitter` preserves content structure
- semantic chunking works best for structured documents
- heading metadata is retained for traceability
- oversized sections are recursively split again

Parameters used:

- semantic min chunk size: **200**
- semantic max chunk size: **1000**

#### `fixed_chunk()`

Key points covered:

- uniform chunk size creates predictable embedding budgets
- overlap helps preserve context across boundaries
- character count is used as an approximation of token count
- separator priority influences cleaner splitting

Parameters used:

- chunk size: **800**
- overlap: **100**

#### `sliding_chunk()`

Key points covered:

- overlapping windows improve recall
- repeated coverage increases the chance of catching important facts
- recall gains come with more duplication and larger index size
- stride-based movement differs from recursive text splitting

Parameters used:

- window size: **512**
- stride size: **256**

#### `parent_child_chunk()`

Key points covered:

- retrieval precision can be separated from generation context size
- large parent chunks and smaller child chunks work together
- children are indexed while parent references are preserved
- `parent_id` and `child_id` make context reconstruction possible
- this pattern is strong for production RAG systems

Parameters used:

- parent size: **1200**
- child size: **250**
- child overlap: **50**

#### `late_chunk_index()` and `late_chunk_split()`

Key points covered:

- large passages can be indexed first and split later at retrieval time
- this keeps the vector index smaller
- query-term matching guides localized split extraction
- relevance can be approximated using match positions
- deduplication is needed after extracting overlapping late chunks

Parameters used:

- base size: **1000**
- split size: **300**
- context window: **150**

#### `ChunkingService`

Key points covered:

- a single service object exposes all chunking strategies
- strategy lookup through a dictionary reduces branching complexity
- `available_strategies()` makes the API self-describing

Overall takeaway:

- there is no universally best chunking method
- the right method depends on structure, recall needs, cost, index size, and downstream answer style

## Chat and Retrieval Services

### `src/context_engineering/application/chat_service/rag_service.py`

This file shows how modern LangChain RAG should be assembled.

Key points covered:

- the RAG pipeline is built with **LCEL** instead of older chain helpers
- `RunnableParallel` combines retrieval output with the original question
- the chain shape is retriever -> document formatting -> prompt -> LLM -> string output parser
- `build_rag_chain()` supports custom `k` and prompt-template injection
- `RAGService` wraps retrieval, answer generation, evidence tracking, and timing
- `stream()` and `batch()` make the service reusable across interfaces

### `src/context_engineering/application/chat_service/cag_cache.py`

This file shows the internal mechanics of semantic caching.

Key points covered:

- cache persistence is handled with `pickle`
- the cache is split into FAQ cache and history cache
- FAQ entries and history entries have different expiry behavior
- embeddings are stored with cached responses
- lookup happens by cosine similarity instead of exact text match
- vectorized NumPy operations make similarity lookup efficient
- TTL cleanup removes expired dynamic history
- FAQ entries can be loaded before responses are generated
- FAQ responses can later be updated after warming
- history eviction removes the oldest entries when the cache limit is exceeded
- stats reporting tracks cache readiness and size

Important details:

- semantic cache threshold is designed around **0.90 to 0.95**
- FAQ cache never expires
- history cache defaults to **24 hours**
- maximum dynamic cache size is **1000**

### `src/context_engineering/application/chat_service/cag_service.py`

This file shows how cache becomes part of the answer pipeline instead of an afterthought.

Key points covered:

- CAG wraps a `RAGService` and a `CAGCache`
- cache lookup happens before calling RAG
- FAQ matches have higher priority than history matches
- cache hits return answer, evidence URLs, similarity score, matched query, cache source, and low latency
- cache misses fall back to standard RAG
- miss results are added to history for future reuse
- FAQ warming batch-generates answers for pending FAQs
- session-level hit rate and source-specific hit counts are tracked

### `src/context_engineering/application/chat_service/crag_service.py`

This file shows how retrieval can become self-correcting.

Key points covered:

- CRAG performs an initial retrieval first
- a confidence score is calculated before generation
- low confidence triggers a second retrieval with a larger `k`
- the final evidence set is used to generate the answer
- confidence values before and after correction are exposed for debugging
- `analyze_confidence()` can inspect retrieval quality without generating an answer
- `batch_generate()` supports repeated evaluation

Important details:

- initial retrieval uses the configured top-k
- corrected retrieval uses **expanded_k = 8**
- default correction threshold is **0.6**

## Infrastructure Layer

### `src/context_engineering/infrastructure/llm_providers/llm_services.py`

This file shows how model access is abstracted.

Key points covered:

- `get_chat_llm()` acts as a provider factory
- the factory supports model override, provider override, tier selection, temperature override, token limit override, and streaming
- OpenRouter can be used as a unified OpenAI-compatible base URL
- custom headers are attached for OpenRouter requests
- direct provider access still uses a compatible client shape
- helper functions expose reasoning models, strong models, and model listing

Main engineering value:

- model providers can be switched without rewriting application logic

### `src/context_engineering/infrastructure/llm_providers/embeddings.py`

This file shows the same abstraction principle for embeddings.

Key points covered:

- embedding creation is hidden behind `get_default_embeddings()`
- provider names and tiers determine the underlying model
- provider prefixes are stripped when needed
- OpenRouter and direct OpenAI access are both supported
- embedding configuration includes batch size and progress visibility
- `get_small_embeddings()` exposes a cheaper alternative

Important details:

- `text-embedding-3-large` is treated as the default
- `text-embedding-3-small` is the lighter option

## Config File Learnings

### `config/config.yaml`

This file shows how operational behavior can be controlled without changing code.

Key points covered:

- provider choice is configured separately from code
- LLM defaults are centralized
- chunking hyperparameters are externally configurable
- retrieval, CAG, CRAG, crawling, paths, and logging are adjustable
- configuration-driven experimentation is easier when settings are not hardcoded

Key values currently defined:

- provider default: `openai`
- provider tier: `general`
- temperature: `0.0`
- max tokens: `2000`
- retrieval top-k: `4`
- retrieval threshold: `0.7`
- crawl depth: `3`
- crawl delay: `2.0`
- crawl max pages: `100`

### `config/models.yaml`

This file shows how model routing can be described declaratively.

Key points covered:

- chat models are grouped by provider and tier
- embedding models are grouped similarly
- OpenRouter model names include provider prefixes
- direct provider configs exist for OpenAI, Anthropic, Google, Groq, and DeepSeek
- the file also serves as lightweight documentation for context windows and embedding dimensions

### `config/faqs.yaml`

This file shows how common questions can be turned into reusable cache assets.

Key points covered:

- FAQ categories are organized by topic
- static FAQ questions support semantic cache warming
- the categories include general, services, appointments, payments, and international
- FAQ design helps reduce latency and repeated API cost

## `LEARNING_GUIDE.md` Learnings

`LEARNING_GUIDE.md` provides the broader theory behind the notebooks and source code.

### Context engineering

Key points covered:

- context engineering means optimizing what reaches the LLM
- the core pillars are chunking, retrieval, and caching
- the final goal is right information, right amount, right format

### Why Playwright matters

Key points covered:

- modern sites often render content with JavaScript frameworks
- plain HTTP scraping may only see empty shells like `div#root`
- Playwright offers browser rendering, auto-wait behavior, async support, and better handling of lazy loading and SPA navigation

### BFS crawling strategy

Key points covered:

- BFS explores breadth before depth
- this gives controlled site coverage
- it is easier to reason about than random recursive crawling
- queue-based crawling is a strong fit for depth-limited ingestion

### Polite crawling

Key points covered:

- respect for websites is part of engineering quality
- request delays, domain filtering, and content filtering are basic crawling hygiene

### Chunking theory

Key points covered:

- chunks that are too small lose context
- chunks that are too large dilute relevance and waste tokens
- chunking is a retrieval design problem, not just a preprocessing step
- semantic fits structured documents
- fixed is useful for simple baselines
- sliding favors recall
- parent-child is a strong production pattern
- late chunking supports dynamic citation-focused retrieval

### CAG theory

Key points covered:

- exact-string caching is weak for paraphrased questions
- semantic caching works because meaning can match even when wording changes
- a two-tier cache is useful: static FAQs never expire while dynamic history should expire
- FAQ pre-warming is a practical optimization for known questions

### CRAG theory

Key points covered:

- retrieval can fail silently if weak evidence still reaches generation
- confidence scoring can decide when corrective retrieval is needed
- corrective retrieval can expand search to improve evidence quality

### KV-cache theory

Key points covered:

- KV-cache is about reusing internal LLM computations for shared prompt prefixes
- stable prompt prefixes can reduce latency across turns
- prompt structure matters for performance, not only for answer quality
- stable sections should come first
- dynamic sections should be separated cleanly

Accuracy note:

- KV-cache is discussed conceptually in the guide and prompt templates
- it is **not** implemented here as a dedicated runtime optimization module

## Practical Engineering Lessons From This Repo

- keep **config in YAML**, not scattered across notebooks
- keep business logic in **services**, not inside notebook cells
- use notebooks for **execution and exploration**, not as the only place where logic lives
- attach metadata to chunks so retrieval outputs are explainable
- design prompts to be grounded, safe, citation-friendly, and reusable
- treat caching, retrieval, and chunking as first-class engineering concerns
- build software in layers so the same logic can move from a notebook to production code

## Tradeoffs Highlighted by This Repo

### Chunking tradeoffs

- semantic chunking preserves meaning but depends on structure
- fixed chunking is predictable but can split important ideas awkwardly
- sliding window improves recall but increases duplicate coverage and index size
- parent-child improves precision plus context but needs more retrieval logic
- late chunking reduces index size but adds retrieval-time complexity

### Retrieval tradeoffs

- low `k` is cheaper and faster but may miss evidence
- high `k` improves coverage but can add noise

### Caching tradeoffs

- high similarity thresholds are safer but miss some paraphrases
- lower thresholds catch more variants but risk false matches

### CRAG tradeoffs

- corrective retrieval improves robustness
- but it adds extra retrieval work and latency when triggered

### Prompt tradeoffs

- more instructions can improve control
- unstable prompts reduce reuse and can hurt latency or consistency

## Reusable Architecture In `src`

The notebooks are the guided learning path, but the longer-term engineering value of the repo is in the reusable code under `src/context_engineering/`.

The architecture separates concerns into:

- `domain/` for models, prompts, and utility logic
- `application/` for crawling, chunking, RAG, CAG, and CRAG workflows
- `infrastructure/` for LLM and embedding provider integration
- `config.py` as a central bridge between YAML config and runtime behavior

This structure makes the project easier to:

- reuse outside notebooks
- test incrementally
- switch providers
- change chunking or retrieval behavior without rewriting notebook logic
- grow into API, DB, evaluation, and monitoring layers later

## Skills and Technical Patterns

This repo covers:

- Playwright-based crawling for JavaScript-rendered websites
- BFS traversal with depth limits
- HTML cleanup and Markdown conversion
- JSONL corpus creation
- token-aware chunking design
- semantic, fixed, sliding-window, parent-child, and late chunking strategies
- embedding model abstraction
- Chroma vector store creation and persistence
- LangChain LCEL chain composition
- grounded prompt construction with citations
- semantic caching with FAQ and history layers
- confidence-based corrective retrieval
- configuration-driven experimentation
- provider abstraction with OpenRouter and direct provider access
- prompt-structure thinking for KV-cache reuse

## Notebook Order

Recommended notebook order:

1. `notebooks/01_crawl_nawaloka.ipynb`
2. `notebooks/02_chunk_and_embed.ipynb`
3. `notebooks/03_chat_with_web_demo.ipynb`

## Project Structure

```text
Week 05/
|-- config/
|   |-- config.yaml
|   |-- faqs.yaml
|   `-- models.yaml
|-- data/
|   |-- chunks_fixed.jsonl
|   |-- chunks_semantic.jsonl
|   |-- chunks_sliding.jsonl
|   |-- nawaloka_docs.jsonl
|   |-- nawaloka_markdown/
|   `-- vectorstore/
|-- notebooks/
|   |-- 01_crawl_nawaloka.ipynb
|   |-- 02_chunk_and_embed.ipynb
|   `-- 03_chat_with_web_demo.ipynb
|-- src/
|   `-- context_engineering/
|       |-- application/
|       |-- domain/
|       |-- infrastructure/
|       |-- __init__.py
|       `-- config.py
|-- LEARNING_GUIDE.md
|-- README.md
|-- README_GUIDE.md
|-- pyproject.toml
|-- requirements.txt
|-- template.py
`-- uv.lock
```

## Final Takeaways

At first glance, an AI app can look like:

- pick a model
- send a prompt
- get an answer

This project shows that real AI engineering is much broader:

- crawling quality affects corpus quality
- corpus quality affects chunk quality
- chunk quality affects retrieval quality
- retrieval quality affects answer quality
- caching affects latency and cost
- prompt structure affects safety, consistency, and performance
- architecture affects maintainability and scalability

The repo therefore covers both **AI concepts** and **software engineering discipline**.

## Credits

Credit to the tutor and **Zuu Crew** for the teaching framework behind this project.
