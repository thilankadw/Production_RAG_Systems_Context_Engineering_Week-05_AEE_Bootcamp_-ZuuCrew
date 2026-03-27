# 📚 Student Guide: Context Engineering for RAG Systems

> **A comprehensive guide for instructors covering web scraping, chunking techniques, advanced RAG patterns (CAG, CRAG), and KV-Cache optimization**

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Part 1: Web Scraping with Playwright](#2-part-1-web-scraping-with-playwright)[Why Playwright for RAG](#21-why-playwright-for-rag)

   [Architecture &amp; Components](#22-architecture--components)

   [BFS Crawling Strategy](#23-bfs-crawling-strategy)

   [Content Extraction Pipeline](#24-content-extraction-pipeline)

   [Polite Crawling Best Practices](#25-polite-crawling-best-practices)
3. [Part 2: Chunking Techniques](#3-part-2-chunking-techniques)

   - [Why Chunking Matters](#31-why-chunking-matters)
   - [The 5 Chunking Strategies](#32-the-5-chunking-strategies)
   - [Comparison &amp; Selection Guide](#33-comparison--selection-guide)
4. [Part 3: Advanced RAG Patterns](#4-part-3-advanced-rag-patterns)

   - [Basic RAG Recap](#41-basic-rag-recap)
   - [CAG: Cache-Augmented Generation](#42-cag-cache-augmented-generation)
   - [CRAG: Corrective RAG](#43-crag-corrective-rag)
5. [Part 4: KV-Cache Optimization](#5-part-4-kv-cache-optimization)
6. [Teaching Tips &amp; Exercises](#6-teaching-tips--exercises)
7. [Quick Reference](#7-quick-reference)

---

## 1. Introduction

### What is Context Engineering?

Context Engineering is the discipline of **optimizing what information reaches an LLM** to maximize answer quality while minimizing cost and latency.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     CONTEXT ENGINEERING PILLARS                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                │
│   │  CHUNKING   │    │  RETRIEVAL  │    │   CACHING   │                │
│   │             │    │             │    │             │                │
│   │ How to split│    │ What to     │    │ How to      │                │
│   │ documents   │    │ retrieve    │    │ speed up    │                │
│   └─────────────┘    └─────────────┘    └─────────────┘                │
│         │                  │                  │                         │
│         ▼                  ▼                  ▼                         │
│   ┌─────────────────────────────────────────────────────────────┐      │
│   │              OPTIMIZED CONTEXT FOR LLM                      │      │
│   │  • Right information  • Right amount  • Right format        │      │
│   └─────────────────────────────────────────────────────────────┘      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Learning Objectives

By the end of this module, students will be able to:

1. **Explain** the trade-offs between 5 chunking strategies
2. **Implement** CAG (Cache-Augmented Generation) with semantic matching
3. **Design** CRAG (Corrective RAG) pipelines with confidence scoring
4. **Optimize** prompts for KV-Cache efficiency
5. **Select** the right technique for different use cases

---

## 2. Part 1: Web Scraping with Playwright

### 2.1 Why Playwright for RAG

**The Problem**: Modern websites use JavaScript frameworks (React, Vue, Angular) that render content dynamically. Traditional HTTP scrapers (requests, urllib) only see empty HTML shells.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    THE JAVASCRIPT RENDERING PROBLEM                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   TRADITIONAL SCRAPING (requests/urllib)                                │
│   ══════════════════════════════════════                                │
│                                                                         │
│   Request: GET https://hospital.com/services                            │
│                                                                         │
│   Response HTML:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  <html>                                                         │   │
│   │    <head>...</head>                                             │   │
│   │    <body>                                                       │   │
│   │      <div id="root"></div>  ← EMPTY! Content loads via JS       │   │
│   │      <script src="bundle.js"></script>                          │   │
│   │    </body>                                                      │   │
│   │  </html>                                                        │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   Result: ❌ No content extracted                                       │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   PLAYWRIGHT (Headless Browser)                                         │
│   ═════════════════════════════                                         │
│                                                                         │
│   1. Launch Chromium (headless)                                         │
│   2. Navigate to page                                                   │
│   3. Wait for JavaScript to execute                                     │
│   4. Wait for React/Vue to render                                       │
│   5. Get RENDERED HTML                                                  │
│                                                                         │
│   Rendered HTML:                                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  <div id="root">                                                │   │
│   │    <header>Nawaloka Hospital</header>                           │   │
│   │    <main>                                                       │   │
│   │      <h1>Our Services</h1>                                      │   │
│   │      <section>                                                  │   │
│   │        <h2>Cardiology</h2>                                      │   │
│   │        <p>We offer ECG, echocardiography...</p>                 │   │
│   │      </section>                                                 │   │
│   │      ...                                                        │   │
│   │    </main>                                                      │   │
│   │  </div>                                                         │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   Result: ✅ Full content extracted!                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Why Playwright? (The Complete Picture)

Modern web scraping for RAG has unique requirements. Let's compare all major options:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    WEB SCRAPING TOOLS COMPARISON                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                          JS RENDERING CAPABILITY                        │
│                                   ▲                                     │
│                                   │                                     │
│                    ┌──────────────┴──────────────┐                      │
│                    │         PLAYWRIGHT          │ ← BEST FOR RAG       │
│                    │  • Full browser engine      │                      │
│                    │  • Modern async API         │                      │
│                    │  • Auto-wait + auto-retry   │                      │
│                    └──────────────────────────────┘                     │
│                                   │                                     │
│                    ┌──────────────┴──────────────┐                      │
│                    │          SELENIUM           │                      │
│                    │  • Full browser engine      │                      │
│                    │  • Older, slower API        │                      │
│                    │  • Manual waits required    │                      │
│                    └──────────────────────────────┘                     │
│                                   │                                     │
│                    ┌──────────────┴──────────────┐                      │
│                    │          PUPPETEER          │                      │
│                    │  • Chrome only              │                      │
│                    │  • Node.js native           │                      │
│                    │  • Good but Chrome-locked   │                      │
│                    └──────────────────────────────┘                     │
│                                   │                                     │
│   ─────────────────────────────────────────────────────────────────     │
│                         NO JS RENDERING                                 │
│   ─────────────────────────────────────────────────────────────────     │
│                                   │                                     │
│        ┌──────────────────────────┴──────────────────────────┐          │
│        │              REQUESTS + BEAUTIFULSOUP               │          │
│        │  • Fast, lightweight                                │          │
│        │  • No JS = empty pages on modern sites              │          │
│        │  • Good for static HTML only                        │          │
│        └─────────────────────────────────────────────────────┘          │
│                                   │                                     │
│        ┌──────────────────────────┴──────────────────────────┐          │
│        │                   SCRAPY                            │          │
│        │  • Framework, not tool                              │          │
│        │  • No native JS support                             │          │
│        │  • Requires splash/playwright plugin                │          │
│        └─────────────────────────────────────────────────────┘          │
│                                                                         │
│                                                                         │
│   SPEED ◄──────────────────────────────────────────────────────► POWER  │
│   (Fast but limited)                              (Slow but complete)   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Full Comparison Table

| Tool                 | JS Rendering | Speed   | Ease of Use | Python Native | Best For           |
| -------------------- | ------------ | ------- | ----------- | ------------- | ------------------ |
| **Playwright** | ✅ Full      | Fast    | ⭐⭐⭐⭐⭐  | ✅            | Modern SPAs, RAG   |
| Selenium             | ✅ Full      | Slow    | ⭐⭐⭐      | ✅            | Legacy testing     |
| Puppeteer            | ✅ Full      | Fast    | ⭐⭐⭐⭐    | ❌ Node.js    | Chrome-specific    |
| requests+BS4         | ❌ None      | Fastest | ⭐⭐⭐⭐⭐  | ✅            | Static HTML        |
| Scrapy               | ❌ None*     | Fast    | ⭐⭐⭐      | ✅            | Large-scale crawls |
| httpx                | ❌ None      | Fastest | ⭐⭐⭐⭐    | ✅            | API scraping       |

*Scrapy requires plugins (scrapy-playwright) for JS rendering

#### Why Playwright is Best for RAG Systems

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    WHY PLAYWRIGHT FOR RAG?                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   1️⃣  MODERN WEB = JAVASCRIPT EVERYWHERE                               │
│   ═══════════════════════════════════════                               │
│                                                                         │
│   90%+ of enterprise/hospital websites use JavaScript frameworks:       │
│                                                                         │
│   • React (Meta)        - Most popular SPA framework                    │
│   • Next.js             - React with SSR                                │
│   • Vue.js              - Progressive framework                         │
│   • Angular (Google)    - Enterprise apps                               │
│   • Nuxt.js             - Vue with SSR                                  │
│                                                                         │
│   Without JS rendering: You get <div id="root"></div> (EMPTY!)          │
│   With Playwright:      You get fully rendered content                  │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   2️⃣  PLAYWRIGHT'S KILLER FEATURES                                     │
│   ══════════════════════════════════                                    │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  AUTO-WAITING (No more flaky waits!)                            │   │
│   │                                                                 │   │
│   │  Selenium:                                                      │   │
│   │  time.sleep(5)  # Hope the page loads... 🤞                     │   │
│   │  driver.find_element(...)  # May fail randomly                  │   │
│   │                                                                 │   │
│   │  Playwright:                                                    │   │
│   │  await page.click("button")  # Auto-waits until clickable       │   │
│   │  await page.fill("input", "text")  # Auto-waits until visible   │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  NATIVE ASYNC/AWAIT (Perfect for crawling)                      │   │
│   │                                                                 │   │
│   │  async with async_playwright() as p:                            │   │
│   │      browser = await p.chromium.launch()                        │   │
│   │      page = await browser.new_page()                            │   │
│   │      await page.goto(url)                                       │   │
│   │      content = await page.content()                             │   │
│   │                                                                 │   │
│   │  Benefits:                                                      │   │
│   │  • Non-blocking I/O                                             │   │
│   │  • Jupyter notebook compatible                                  │   │
│   │  • Easy to add delays (await asyncio.sleep(2))                  │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  SELF-CONTAINED INSTALLATION                                    │   │
│   │                                                                 │   │
│   │  Selenium:                                                      │   │
│   │  1. pip install selenium                                        │   │
│   │  2. Download chromedriver (match Chrome version!)               │   │
│   │  3. Add to PATH                                                 │   │
│   │  4. Update when Chrome updates                                  │   │
│   │  5. Debug version mismatches... 😫                              │   │
│   │                                                                 │   │
│   │  Playwright:                                                    │   │
│   │  1. pip install playwright                                      │   │
│   │  2. python -m playwright install chromium                       │   │
│   │  3. Done! ✅                                                    │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   3️⃣  RAG-SPECIFIC BENEFITS                                            │
│   ══════════════════════════                                            │
│                                                                         │
│   • LAZY LOADING: Playwright can scroll to trigger content load         │
│   • SPA NAVIGATION: Handles client-side routing correctly               │
│   • IFRAME CONTENT: Can switch contexts for embedded content            │
│   • NETWORK WAITING: Wait for API calls to complete                     │
│   • SCREENSHOTS: Debug what the page looks like                         │
│   • PDF GENERATION: Convert pages to PDF if needed                      │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   4️⃣  PERFORMANCE COMPARISON                                           │
│   ═══════════════════════════                                           │
│                                                                         │
│   Task: Crawl 25 pages from a React website                             │
│                                                                         │
│   | Tool              | Time    | Pages Extracted | Success Rate |      │
│   |-------------------|---------|-----------------|--------------|      │
│   | requests + BS4    | 15s     | 0 (empty!)      | 0%           |      │
│   | Selenium          | 180s    | 25              | 100%         |      │
│   | Playwright        | 90s     | 25              | 100%         |      │
│   |                   |         |                 |              |      │
│   | Playwright = 2x faster than Selenium with same results        |      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### When NOT to Use Playwright

| Scenario                         | Better Alternative                        |
| -------------------------------- | ----------------------------------------- |
| Static HTML sites (blogs, wikis) | `requests` + BeautifulSoup (10x faster) |
| APIs returning JSON              | `httpx` or `requests`                 |
| Millions of pages                | Scrapy (distributed crawling)             |
| Simple HTML parsing              | BeautifulSoup only                        |

#### The RAG Pipeline Integration

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PLAYWRIGHT IN RAG PIPELINE                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   STEP 1: CRAWL                    STEP 2: CHUNK                        │
│   ════════════════                 ═══════════════                      │
│                                                                         │
│   ┌─────────────────┐              ┌─────────────────┐                  │
│   │   PLAYWRIGHT    │              │   CHUNKING      │                  │
│   │                 │              │                 │                  │
│   │  Rendered HTML  │─────────────▶│  5 Strategies   │                  │
│   │       ↓         │   Markdown   │                 │                  │
│   │  BeautifulSoup  │   Content    │  • Semantic     │                  │
│   │       ↓         │              │  • Fixed        │                  │
│   │  markdownify    │              │  • Sliding      │                  │
│   │       ↓         │              │  • Parent-Child │                  │
│   │   .md files     │              │  • Late         │                  │
│   └─────────────────┘              └────────┬────────┘                  │
│                                             │                           │
│                                             ▼                           │
│   STEP 3: EMBED                    STEP 4: RETRIEVE & GENERATE          │
│   ═══════════════                  ═══════════════════════════          │
│                                                                         │
│   ┌─────────────────┐              ┌─────────────────┐                  │
│   │   EMBEDDINGS    │              │   RAG/CAG/CRAG  │                  │
│   │                 │              │                 │                  │
│   │  OpenAI         │─────────────▶│  Vector Search  │                  │
│   │  text-embedding │   Vectors    │       ↓         │                  │
│   │  -3-large       │              │  LLM Generate   │                  │
│   │       ↓         │              │       ↓         │                  │
│   │  ChromaDB       │              │   Answer ✅     │                  │
│   └─────────────────┘              └─────────────────┘                  │
│                                                                         │
│   Without Playwright: Step 1 fails → Entire pipeline breaks!            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Key Takeaway**: Playwright is the foundation of a RAG pipeline for modern websites. Without proper JavaScript rendering, you can't extract content, which means no chunks, no embeddings, and no answers.

---

### 2.2 Architecture & Components

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PLAYWRIGHT SCRAPING PIPELINE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                     NawalokaWebCrawler                          │   │
│   │                                                                 │   │
│   │   Attributes:                                                   │   │
│   │   ├─ base_url: "https://www.nawaloka.com"                       │   │
│   │   ├─ max_depth: 3                                               │   │
│   │   ├─ exclude_patterns: ["/login", "/admin", "/pdf"]             │   │
│   │   ├─ visited: Set[str]  (track crawled URLs)                    │   │
│   │   └─ documents: List[Dict]  (extracted content)                 │   │
│   │                                                                 │   │
│   │   Methods:                                                      │   │
│   │   ├─ crawl(start_urls) → List[Document]                         │   │
│   │   ├─ should_crawl(url) → bool                                   │   │
│   │   └─ extract_content(soup, url) → Dict                          │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                      Dependencies                               │   │
│   │                                                                 │   │
│   │   ┌─────────────┐  ┌──────────────┐  ┌─────────────────┐        │   │
│   │   │ Playwright  │  │ BeautifulSoup│  │   markdownify   │        │   │
│   │   │             │  │              │  │                 │        │   │
│   │   │ Browser     │  │ HTML Parser  │  │ HTML → Markdown │        │   │
│   │   │ Automation  │  │ & Traversal  │  │ Conversion      │        │   │
│   │   └─────────────┘  └──────────────┘  └─────────────────┘        │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Key Components**:

1. **Playwright** - Headless browser automation

   - Renders JavaScript
   - Handles SPAs (React, Vue, Angular)
   - Supports scrolling for lazy-loaded content
2. **BeautifulSoup** - HTML parsing

   - Navigate DOM tree
   - Extract specific elements
   - Remove noise (scripts, styles, nav)
3. **markdownify** - HTML to Markdown

   - Clean, structured output
   - Preserves headings for semantic chunking
   - LLM-friendly format

---

### 2.3 BFS Crawling Strategy

**Breadth-First Search (BFS)** explores pages level by level, ensuring complete coverage at each depth before going deeper.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    BFS CRAWLING VISUALIZATION                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                         DEPTH 0 (Seed)                                  │
│                              │                                          │
│                    ┌─────────┴─────────┐                                │
│                    │   nawaloka.com    │                                │
│                    │   (homepage)      │                                │
│                    └─────────┬─────────┘                                │
│                              │                                          │
│            ┌─────────────────┼─────────────────┐                        │
│            │                 │                 │                        │
│            ▼                 ▼                 ▼                        │
│   ┌────────────────┐ ┌──────────────┐ ┌────────────────┐               │
│   │   /services    │ │   /about     │ │   /contact     │  DEPTH 1      │
│   └───────┬────────┘ └──────┬───────┘ └────────────────┘               │
│           │                 │                                           │
│     ┌─────┼─────┐           │                                           │
│     │     │     │           │                                           │
│     ▼     ▼     ▼           ▼                                           │
│  ┌─────┐┌─────┐┌─────┐ ┌─────────┐                                      │
│  │card-││neuro││lab  │ │team     │  DEPTH 2                             │
│  │iology│logy ││     │ │         │                                      │
│  └──┬──┘└─────┘└─────┘ └─────────┘                                      │
│     │                                                                   │
│     ▼                                                                   │
│  ┌─────────┐                                                            │
│  │ecg-test │  DEPTH 3 (max_depth reached, stop)                         │
│  └─────────┘                                                            │
│                                                                         │
│   BFS Queue Evolution:                                                  │
│   ─────────────────────                                                 │
│   Initial: [(homepage, 0)]                                              │
│   After 1: [(services, 1), (about, 1), (contact, 1)]                    │
│   After 2: [(about, 1), (contact, 1), (cardiology, 2), ...]             │
│   ...continues until queue empty or max pages reached                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Implementation**:

```python
from collections import deque

async def crawl_async(self, start_urls, request_delay=2.0):
    # BFS queue: (url, depth)
    queue = deque([(url, 0) for url in start_urls])
  
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        page = await browser.new_page()
      
        while queue:
            url, depth = queue.popleft()  # FIFO = BFS
          
            # Check crawl rules
            if depth > self.max_depth or not self.should_crawl(url):
                continue
          
            self.visited.add(url)
          
            # Navigate and render
            await page.goto(url, wait_until="domcontentloaded")
            await page.wait_for_timeout(3000)  # Wait for React
          
            # Extract content
            html = await page.content()
            soup = BeautifulSoup(html, 'html.parser')
            doc = self.extract_content(soup, url)
          
            # Add discovered links to queue
            for link in doc['links']:
                if link not in self.visited:
                    queue.append((link, depth + 1))
          
            # Polite delay
            await asyncio.sleep(request_delay)
      
        await browser.close()
```

---

### 2.4 Content Extraction Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CONTENT EXTRACTION PIPELINE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   RAW HTML (from Playwright)                                            │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STEP 1: Parse with BeautifulSoup                               │   │
│   │                                                                 │   │
│   │  soup = BeautifulSoup(html, 'html.parser')                      │   │
│   │                                                                 │   │
│   └────────────────────────────┬────────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STEP 2: Remove Noise Elements                                  │   │
│   │                                                                 │   │
│   │  for element in soup(["script", "style", "nav", "footer",       │   │
│   │                       "aside", "noscript", "iframe"]):          │   │
│   │      element.decompose()                                        │   │
│   │                                                                 │   │
│   │  Before:                          After:                        │   │
│   │  ┌─────────────────────┐          ┌─────────────────────┐       │   │
│   │  │ <nav>Menu</nav>     │          │                     │       │   │
│   │  │ <main>Content</main>│   →      │ <main>Content</main>│       │   │
│   │  │ <script>JS</script> │          │                     │       │   │
│   │  │ <footer>Links</foot>│          │                     │       │   │
│   │  └─────────────────────┘          └─────────────────────┘       │   │
│   │                                                                 │   │
│   └────────────────────────────┬────────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STEP 3: Find Main Content                                      │   │
│   │                                                                 │   │
│   │  Priority order (React/SPA aware):                              │   │
│   │  1. div#root         ← React apps                               │   │
│   │  2. <main>           ← HTML5 semantic                           │   │
│   │  3. <article>        ← Blog/news sites                          │   │
│   │  4. div.content      ← Common class patterns                    │   │
│   │  5. <body>           ← Fallback                                 │   │
│   │                                                                 │   │
│   │  main_content = (                                               │   │
│   │      soup.find('div', {'id': 'root'}) or                        │   │
│   │      soup.find('main') or                                       │   │
│   │      soup.find('article') or                                    │   │
│   │      soup.body                                                  │   │
│   │  )                                                              │   │
│   │                                                                 │   │
│   └────────────────────────────┬────────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STEP 4: Convert to Markdown                                    │   │
│   │                                                                 │   │
│   │  from markdownify import markdownify as md                      │   │
│   │                                                                 │   │
│   │  content_md = md(str(main_content), heading_style="ATX")        │   │
│   │                                                                 │   │
│   │  HTML:                              Markdown:                   │   │
│   │  ┌─────────────────────────┐        ┌─────────────────────────┐ │   │
│   │  │ <h1>Cardiology</h1>     │        │ # Cardiology            │ │   │
│   │  │ <p>We offer...</p>      │   →    │                         │ │   │
│   │  │ <h2>Services</h2>       │        │ We offer...             │ │   │
│   │  │ <ul>                    │        │                         │ │   │
│   │  │   <li>ECG</li>          │        │ ## Services             │ │   │
│   │  │   <li>Echo</li>         │        │                         │ │   │
│   │  │ </ul>                   │        │ - ECG                   │ │   │
│   │  └─────────────────────────┘        │ - Echo                  │ │   │
│   │                                     └─────────────────────────┘ │   │
│   │                                                                 │   │
│   └────────────────────────────┬────────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STEP 5: Extract Metadata                                       │   │
│   │                                                                 │   │
│   │  Output Document:                                               │   │
│   │  {                                                              │   │
│   │      "url": "https://nawaloka.com/cardiology",                  │   │
│   │      "title": "Cardiology Services",                            │   │
│   │      "headings": ["Cardiology", "Services", "Our Team"],        │   │
│   │      "content": "# Cardiology\n\nWe offer...",                  │   │
│   │      "links": ["https://nawaloka.com/ecg", ...],                │   │
│   │      "depth_level": 2                                           │   │
│   │  }                                                              │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 2.5 Polite Crawling Best Practices

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    POLITE CRAWLING GUIDELINES                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ✅ DO                                                                 │
│   ────                                                                  │
│                                                                         │
│   1. RATE LIMITING                                                      │
│      ─────────────                                                      │
│      await asyncio.sleep(2.0)  # 2 seconds between requests             │
│                                                                         │
│      Why: Prevents overwhelming server, avoids IP bans                  │
│                                                                         │
│   2. RESPECT DEPTH LIMITS                                               │
│      ────────────────────                                               │
│      max_depth = 3  # Don't crawl infinitely                            │
│                                                                         │
│      Why: Most relevant content is within 3 clicks of homepage          │
│                                                                         │
│   3. EXCLUDE PATTERNS                                                   │
│      ────────────────                                                   │
│      exclude_patterns = [                                               │
│          "/login",      # Authentication pages                          │
│          "/admin",      # Admin panels                                  │
│          "/api/",       # API endpoints                                 │
│          "/search",     # Search results (dynamic)                      │
│          "/cart",       # Shopping cart                                 │
│          ".pdf",        # Binary files                                  │
│          ".jpg",        # Images                                        │
│      ]                                                                  │
│                                                                         │
│   4. USER-AGENT IDENTIFICATION                                          │
│      ─────────────────────────                                          │
│      page = await browser.new_page(                                     │
│          user_agent="NawalokaBot/1.0 (+https://yoursite.com/bot)"       │
│      )                                                                  │
│                                                                         │
│      Why: Identifies your bot to site admins                            │
│                                                                         │
│   5. CONTENT LENGTH CHECK                                               │
│      ─────────────────────                                              │
│      if len(content) >= 100:  # Min 100 chars                           │
│          save(doc)                                                      │
│      else:                                                              │
│          skip()  # Avoid empty/minimal pages                            │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   ❌ DON'T                                                              │
│   ──────                                                                │
│                                                                         │
│   1. DON'T ignore robots.txt                                            │
│      (Check manually for restricted paths)                              │
│                                                                         │
│   2. DON'T crawl too fast                                               │
│      Bad:  await asyncio.sleep(0.1)  # 100ms = too aggressive           │
│      Good: await asyncio.sleep(2.0)  # 2s = polite                      │
│                                                                         │
│   3. DON'T crawl during peak hours                                      │
│      (Schedule for off-peak if possible)                                │
│                                                                         │
│   4. DON'T save binary files                                            │
│      Skip: .jpg, .png, .pdf, .zip, .exe                                 │
│                                                                         │
│   5. DON'T crawl infinite scroll pages without limit                    │
│      Set max_pages = 100 as safety limit                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Handling SPA/React Rendering Waits**:

```python
# Strategy for JavaScript-heavy sites
async def wait_for_content(page):
    try:
        # Wait for body to exist
        await page.wait_for_selector("body", timeout=10000)
      
        # Wait for React to render
        await page.wait_for_timeout(3000)
      
        # Scroll to trigger lazy loading
        await page.evaluate("window.scrollTo(0, document.body.scrollHeight)")
        await page.wait_for_timeout(1000)
      
    except:
        # Fallback: just wait longer
        await page.wait_for_timeout(5000)
```

---

### 2.6 Complete Usage Example

```python
from context_engineering.application.ingest_documents_service import NawalokaWebCrawler
from pathlib import Path
import json

# Initialize crawler
crawler = NawalokaWebCrawler(
    base_url="https://www.nawaloka.com",
    max_depth=3,
    exclude_patterns=[
        "/login", "/admin", "/api/", 
        "/search", ".pdf", ".jpg"
    ]
)

# Start crawling
start_urls = ["https://www.nawaloka.com"]
documents = crawler.crawl(start_urls, request_delay=2.0)

# Save results
output_dir = Path("data/nawaloka_markdown")
output_dir.mkdir(parents=True, exist_ok=True)

for doc in documents:
    # Save as Markdown file
    filename = doc['url'].replace('https://www.nawaloka.com/', '').replace('/', '_') + '.md'
    with open(output_dir / filename, 'w') as f:
        f.write(f"# {doc['title']}\n\n")
        f.write(f"URL: {doc['url']}\n\n")
        f.write(doc['content'])

# Save as JSONL for chunking
with open("data/nawaloka_docs.jsonl", 'w') as f:
    for doc in documents:
        f.write(json.dumps(doc) + '\n')

print(f"✅ Crawled {len(documents)} pages")
```

**Expected Output**:

```
🔍 [0] https://www.nawaloka.com
   ✅ Saved (3456 chars, 12 links found)
   📎 Added 12 new URLs to queue (depth 1)
   📊 Progress: 1 docs saved, 1 visited, 12 in queue

🔍 [1] https://www.nawaloka.com/services
   ✅ Saved (2890 chars, 8 links found)
   📎 Added 6 new URLs to queue (depth 2)
   📊 Progress: 2 docs saved, 2 visited, 17 in queue

...

✅ Crawled 25 pages
```

---

## 3. Part 2: Chunking Techniques

### 3.1 Why Chunking Matters

**The Core Problem**: LLMs have finite context windows. We can't feed entire documents.

```
┌────────────────────────────────────────────────────────────────────────┐
│                    THE CHUNKING DILEMMA                                │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   CHUNKS TOO SMALL                    CHUNKS TOO LARGE                 │
│   ─────────────────                   ────────────────                 │
│   ✗ Loses context                     ✗ Dilutes relevance              │
│   ✗ Misses relationships              ✗ Wastes tokens                  │
│   ✗ Fragments answers                 ✗ Slower retrieval               │
│   ✓ Precise matching                  ✓ Complete context               │
│                                                                        │
│                         SWEET SPOT                                     │
│                    ┌─────────────────┐                                 │
│                    │  ~500-1000      │                                 │
│                    │    tokens       │                                 │
│                    │                 │                                 │
│                    │  Semantic       │                                 │
│                    │  coherence +    │                                 │
│                    │  retrieval      │                                 │
│                    │  precision      │                                 │
│                    └─────────────────┘                                 │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

**Key Insight**: There's no "best" chunking strategy—only the best strategy for your use case.

---

### 3.2 The 5 Chunking Strategies

#### Strategy 1: Semantic / Heading-Aware Chunking

**Concept**: Split documents at natural boundaries (headings, sections).

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SEMANTIC CHUNKING                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ORIGINAL DOCUMENT                     CHUNKS                          │
│   ─────────────────                     ──────                          │
│                                                                         │
│   # Hospital Overview          →    ┌─────────────────────┐             │
│   General information...            │ Chunk 1: Overview   │             │
│                                     │ (complete section)  │             │
│   ## Cardiology                     └─────────────────────┘             │
│   Heart services...                                                     │
│   - ECG                        →    ┌─────────────────────┐             │
│   - Angiography                     │ Chunk 2: Cardiology │             │
│                                     │ (complete section)  │             │
│   ## Neurology                      └─────────────────────┘             │
│   Brain services...                                                     │
│   - MRI                        →    ┌─────────────────────┐             │
│   - CT Scan                         │ Chunk 3: Neurology  │             │
│                                     │ (complete section)  │             │
│                                     └─────────────────────┘             │
│                                                                         │
│   ✓ Preserves topic coherence                                           │
│   ✓ Natural boundaries                                                  │
│   ✗ Variable chunk sizes                                                │
│   ✗ Requires good markup                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Example**:

```python
from langchain.text_splitter import MarkdownHeaderTextSplitter

headers_to_split_on = [
    ("#", "h1"),
    ("##", "h2"),
    ("###", "h3"),
]

splitter = MarkdownHeaderTextSplitter(headers_to_split_on=headers_to_split_on)
chunks = splitter.split_text(markdown_content)
```

**Best For**: Well-structured documents, Q&A where answers align with sections.

---

#### Strategy 2: Fixed-Window Chunking

**Concept**: Uniform chunks of N tokens with M token overlap.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    FIXED-WINDOW CHUNKING                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ORIGINAL TEXT (2400 tokens)                                           │
│   ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│   Settings: chunk_size=800, overlap=100                                 │
│                                                                         │
│   ┌────────────────────────────┐                                        │
│   │      Chunk 1 (800)         │                                        │
│   └───────────────────────┬────┘                                        │
│                      ┌────┴────────────────────────┐                    │
│                      │      Chunk 2 (800)          │                    │
│                      └───────────────────────┬─────┘                    │
│                                         ┌────┴────────────────────────┐ │
│                                         │      Chunk 3 (800)          │ │
│                                         └─────────────────────────────┘ │
│                                                                         │
│   └─────────────────────┘                                               │
│         overlap (100)                                                   │
│                                                                         │
│   Total: 3 chunks with 100-token overlaps                               │
│                                                                         │
│   ✓ Predictable sizes                                                   │
│   ✓ Works on any text                                                   │
│   ✗ May break mid-sentence                                              │
│   ✗ Ignores semantic boundaries                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Example**:

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter
import tiktoken

tokenizer = tiktoken.encoding_for_model("gpt-4")

splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=800,
    chunk_overlap=100,
    encoding_name="cl100k_base"
)
chunks = splitter.split_text(text)
```

**Best For**: Baseline comparisons, plain text without structure, predictable token budgets.

---

#### Strategy 3: Sliding-Window Chunking

**Concept**: Overlapping windows for high recall (entities appear in multiple chunks).

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SLIDING-WINDOW CHUNKING                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   Settings: window=512, stride=256 (50% overlap)                        │
│                                                                         │
│   ORIGINAL TEXT                                                         │
│   ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│   ┌──────────────────────┐                                              │
│   │    Window 1 (512)    │                                              │
│   └──────────────────────┘                                              │
│             ┌──────────────────────┐                                    │
│             │    Window 2 (512)    │                                    │
│             └──────────────────────┘                                    │
│                       ┌──────────────────────┐                          │
│                       │    Window 3 (512)    │                          │
│                       └──────────────────────┘                          │
│                                 ┌──────────────────────┐                │
│                                 │    Window 4 (512)    │                │
│                                 └──────────────────────┘                │
│                                                                         │
│   ◄─────────────────────────────────────────────────────────────────►   │
│                                                                         │
│   Key insight: "Dr. Smith" appears in Windows 2 AND 3                   │
│                → Higher chance of retrieval                             │
│                                                                         │
│   ✓ High recall                                                         │
│   ✓ Entities in multiple chunks                                         │
│   ✗ ~2x index size                                                      │
│   ✗ Redundant content                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Example**:

```python
def sliding_window_chunk(text: str, window_size: int = 512, stride: int = 256):
    tokens = tokenizer.encode(text)
    chunks = []
  
    for i in range(0, len(tokens), stride):
        window = tokens[i:i + window_size]
        if len(window) > 50:  # Min chunk size
            chunks.append(tokenizer.decode(window))
  
    return chunks
```

**Best For**: High-recall requirements, entity-spanning queries, when index size isn't a concern.

---

#### Strategy 4: Parent-Child (Two-Tier) Chunking

**Concept**: Index small chunks (precision), return large parents (context).

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PARENT-CHILD CHUNKING                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   INDEXING PHASE                                                        │
│   ══════════════                                                        │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                    PARENT CHUNK (1200 tokens)                   │   │
│   │                                                                 │   │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │   │
│   │  │ Child 1  │  │ Child 2  │  │ Child 3  │  │ Child 4  │        │   │
│   │  │ (250)    │  │ (250)    │  │ (250)    │  │ (250)    │        │   │
│   │  │          │  │          │  │          │  │          │        │   │
│   │  │ Embedded │  │ Embedded │  │ Embedded │  │ Embedded │        │   │
│   │  │    ↓     │  │    ↓     │  │    ↓     │  │    ↓     │        │   │
│   │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │   │
│   │       │             │             │             │               │   │
│   │       └─────────────┴──────┬──────┴─────────────┘               │   │
│   │                            │                                    │   │
│   │                    parent_id: "doc_1::parent::0"                │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│                                                                         │
│   RETRIEVAL PHASE                                                       │
│   ═══════════════                                                       │
│                                                                         │
│   Query: "What ECG services are available?"                             │
│                                                                         │
│   Step 1: Search children → Match: Child 2 (score: 0.92)                │
│   Step 2: Lookup parent_id → "doc_1::parent::0"                         │
│   Step 3: Return full parent (1200 tokens of context)                   │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  🎯 RESULT: Full parent with complete context                   │   │
│   │                                                                 │   │
│   │  "The Cardiology Department offers comprehensive ECG services   │   │
│   │   including 12-lead ECG, stress ECG, and Holter monitoring.    │   │
│   │   Our team of cardiologists has over 20 years of experience.   │   │
│   │   We also provide echocardiography and cardiac catheterization."│   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ✓ Best of both worlds: precision + context                            │
│   ✓ Reduces "lost in the middle"                                        │
│   ✗ More complex indexing                                               │
│   ✗ Larger storage requirements                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Example**:

```python
def parent_child_chunk(text: str, parent_size: int = 1200, child_size: int = 250):
    # Create parents
    parent_splitter = RecursiveCharacterTextSplitter(chunk_size=parent_size)
    parents = parent_splitter.split_text(text)
  
    # Create children with parent references
    child_splitter = RecursiveCharacterTextSplitter(chunk_size=child_size)
    all_chunks = []
  
    for i, parent in enumerate(parents):
        parent_id = f"parent_{i}"
        children = child_splitter.split_text(parent)
      
        for j, child in enumerate(children):
            all_chunks.append({
                "text": child,
                "parent_id": parent_id,
                "parent_text": parent,  # Store for retrieval
                "chunk_type": "child"
            })
  
    return all_chunks
```

**Best For**: Q&A requiring both precision and rich context, complex documents.

---

#### Strategy 5: Query-Focused Late Chunking

**Concept**: Index large passages, split dynamically at query time around matches.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    LATE CHUNKING                                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   INDEXING PHASE (Store large passages)                                 │
│   ═══════════════════════════════════════                               │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              BASE PASSAGE (1000 tokens)                         │   │
│   │                                                                 │   │
│   │  "The Cardiology Department at Nawaloka Hospital provides       │   │
│   │   comprehensive cardiac care. Services include ECG testing,     │   │
│   │   echocardiography, stress tests, and cardiac catheterization.  │   │
│   │   Our team of 15 cardiologists has over 200 years of combined   │   │
│   │   experience. The department operates 24/7 for emergencies.     │   │
│   │   We also offer preventive cardiology programs and cardiac      │   │
│   │   rehabilitation services for post-surgery patients..."         │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                         ▼                                               │
│                    [EMBED & INDEX]                                      │
│                                                                         │
│                                                                         │
│   RETRIEVAL PHASE (Dynamic splitting)                                   │
│   ════════════════════════════════════                                  │
│                                                                         │
│   Query: "ECG services"                                                 │
│                                                                         │
│   Step 1: Retrieve matching passage                                     │
│   Step 2: Find query keywords in passage                                │
│   Step 3: Extract focused window around matches                         │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              BASE PASSAGE (1000 tokens)                         │   │
│   │                                                                 │   │
│   │  "The Cardiology Department at Nawaloka Hospital provides       │   │
│   │   comprehensive cardiac care. ┌───────────────────────────────┐ │   │
│   │   Services include ████████████│       EXTRACTED CHUNK        │ │   │
│   │   ███████████████████████████ │  "ECG testing, echocardio-   │ │   │
│   │   ███████████████████████████ │   graphy, stress tests, and  │ │   │
│   │   █████████████████ Our team  │   cardiac catheterization."  │ │   │
│   │   of 15 cardiologists..."     └───────────────────────────────┘ │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   ✓ Smaller index (fewer vectors)                                       │
│   ✓ Query-adaptive extraction                                           │
│   ✓ Tighter, more relevant quotes                                       │
│   ✗ Runtime overhead                                                    │
│   ✗ Complex implementation                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Code Example**:

```python
def late_chunk_retrieve(query: str, passage: str, window_size: int = 300):
    # Find query terms in passage
    query_terms = query.lower().split()
    passage_lower = passage.lower()
  
    # Find best match position
    best_pos = 0
    for term in query_terms:
        pos = passage_lower.find(term)
        if pos != -1:
            best_pos = pos
            break
  
    # Extract window around match
    start = max(0, best_pos - window_size // 2)
    end = min(len(passage), best_pos + window_size // 2)
  
    return passage[start:end]
```

**Best For**: Large document collections, citation-heavy applications, dynamic retrieval needs.

---

### 3.3 Comparison & Selection Guide

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CHUNKING STRATEGY COMPARISON                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                     PRECISION                                           │
│                        ▲                                                │
│                        │                                                │
│                        │    ┌──────────────┐                            │
│                        │    │ Parent-Child │ ← RECOMMENDED              │
│                        │    └──────────────┘   FOR MOST CASES           │
│                        │                                                │
│            ┌──────────┐│              ┌─────────────┐                   │
│            │ Semantic ││              │Late Chunking│                   │
│            └──────────┘│              └─────────────┘                   │
│                        │                                                │
│                ┌───────┴───────┐                                        │
│                │    Fixed      │                                        │
│                └───────────────┘                                        │
│                        │                                                │
│                        │       ┌─────────────┐                          │
│                        │       │   Sliding   │                          │
│                        │       └─────────────┘                          │
│                        │                                                │
│                        └────────────────────────────────────► RECALL    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Decision Tree

```
                            ┌─────────────────────┐
                            │ Do you need high    │
                            │ retrieval precision │
                            │ AND rich context?   │
                            └─────────┬───────────┘
                                      │
                         ┌────────────┴────────────┐
                         │                         │
                        YES                        NO
                         │                         │
                         ▼                         ▼
               ┌─────────────────┐      ┌─────────────────────┐
               │  PARENT-CHILD   │      │ Is document well-   │
               │  (Recommended)  │      │ structured (Markdown │
               └─────────────────┘      │ with headings)?     │
                                        └──────────┬──────────┘
                                                   │
                                      ┌────────────┴────────────┐
                                      │                         │
                                     YES                        NO
                                      │                         │
                                      ▼                         ▼
                            ┌─────────────────┐      ┌─────────────────┐
                            │    SEMANTIC     │      │ Do you need     │
                            └─────────────────┘      │ high recall?    │
                                                     └────────┬────────┘
                                                              │
                                                 ┌────────────┴────────────┐
                                                 │                         │
                                                YES                        NO
                                                 │                         │
                                                 ▼                         ▼
                                       ┌─────────────────┐      ┌─────────────────┐
                                       │    SLIDING      │      │     FIXED       │
                                       │    WINDOW       │      │    (Baseline)   │
                                       └─────────────────┘      └─────────────────┘
```

#### Summary Table

| Strategy                | Precision | Recall | Index Size | Complexity | Best Use Case              |
| ----------------------- | --------- | ------ | ---------- | ---------- | -------------------------- |
| **Semantic**      | High      | Medium | Small      | Low        | Structured docs, Q&A       |
| **Fixed**         | Medium    | Medium | Small      | Lowest     | Baseline, plain text       |
| **Sliding**       | Medium    | High   | Large (2x) | Low        | Entity search, high recall |
| **Parent-Child**  | High      | High   | Large      | Medium     | Production RAG systems     |
| **Late Chunking** | High      | Medium | Small      | High       | Citation-heavy, dynamic    |

---

## 4. Part 3: Advanced RAG Patterns

### 4.1 Basic RAG Recap

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         BASIC RAG PIPELINE                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   USER QUERY                                                            │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────┐     ┌─────────────┐     ┌─────────────┐                  │
│   │  EMBED  │────▶│  RETRIEVE   │────▶│   FORMAT    │                  │
│   │  Query  │     │  Top-K Docs │     │   Context   │                  │
│   └─────────┘     └─────────────┘     └──────┬──────┘                  │
│                                              │                          │
│                                              ▼                          │
│                                      ┌─────────────┐                    │
│                                      │   PROMPT    │                    │
│                                      │  Template   │                    │
│                                      └──────┬──────┘                    │
│                                              │                          │
│                                              ▼                          │
│                                      ┌─────────────┐                    │
│                                      │     LLM     │                    │
│                                      │  Generate   │                    │
│                                      └──────┬──────┘                    │
│                                              │                          │
│                                              ▼                          │
│                                         ANSWER                          │
│                                                                         │
│   Latency: ~2-4 seconds                                                 │
│   Cost: Embedding + LLM tokens                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Limitations**:

1. Every query hits the vector store + LLM → High latency
2. Repeated queries = repeated costs
3. No self-correction when retrieval fails

---

### 4.2 CAG: Cache-Augmented Generation

#### What is CAG?

CAG adds an intelligent caching layer to RAG, providing **instant responses** for repeated or semantically similar queries.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CAG: CACHE-AUGMENTED GENERATION                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   USER QUERY: "What are the visiting hours?"                            │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────────────────────────────────────────────────────┐           │
│   │                   SEMANTIC CACHE                        │           │
│   │                                                         │           │
│   │   ┌───────────────────────────────────────────────────┐ │           │
│   │   │  TIER 1: STATIC FAQs (Never Expire)               │ │           │
│   │   │                                                   │ │           │
│   │   │  Query Embedding    │ Response          │ Score   │ │           │
│   │   │  ─────────────────────────────────────────────────│ │           │
│   │   │  "visiting hours?"  │ "24/7 for..."    │ 0.98    │◄──── MATCH! │
│   │   │  "contact number?"  │ "+94 11 544..."  │         │ │           │
│   │   │  "location?"        │ "Colombo..."     │         │ │           │
│   │   └───────────────────────────────────────────────────┘ │           │
│   │                                                         │           │
│   │   ┌───────────────────────────────────────────────────┐ │           │
│   │   │  TIER 2: DYNAMIC HISTORY (24h TTL)                │ │           │
│   │   │                                                   │ │           │
│   │   │  Query Embedding    │ Response    │ Timestamp     │ │           │
│   │   │  ─────────────────────────────────────────────────│ │           │
│   │   │  "ECG cost?"        │ "LKR 2500"  │ 2h ago       │ │           │
│   │   │  "MRI booking?"     │ "Call..."   │ 5h ago       │ │           │
│   │   └───────────────────────────────────────────────────┘ │           │
│   │                                                         │           │
│   └─────────────────────────────────────────────────────────┘           │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────────────────┐                                               │
│   │  CACHE HIT (0.98)   │──────────────────────────────────────────┐    │
│   └─────────────────────┘                                          │    │
│                                                                    ▼    │
│                                                            ┌──────────┐ │
│                                                            │ INSTANT  │ │
│                                                            │ RESPONSE │ │
│                                                            │ (<500ms) │ │
│                                                            └──────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Semantic Matching (The Key Innovation)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    SEMANTIC MATCHING                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   PROBLEM: Hash-based caching only matches EXACT queries                │
│                                                                         │
│   ┌────────────────────────────────────────────────────────────────┐    │
│   │  HASH CACHE (Old Way)                                          │    │
│   │                                                                 │    │
│   │  "What are visiting hours?"  →  hash("What are...")  →  ✓ HIT  │    │
│   │  "visiting hours?"           →  hash("visiting...")  →  ✗ MISS │    │
│   │  "When can I visit?"         →  hash("When can...")  →  ✗ MISS │    │
│   │                                                                 │    │
│   │  Same meaning, different text = MISS 😞                         │    │
│   └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│   SOLUTION: Semantic similarity via embeddings                          │
│                                                                         │
│   ┌────────────────────────────────────────────────────────────────┐    │
│   │  SEMANTIC CACHE (New Way)                                      │    │
│   │                                                                 │    │
│   │  Cached: "What are the visiting hours at Nawaloka?"            │    │
│   │          Embedding: [0.12, -0.45, 0.78, ...]                   │    │
│   │                                                                 │    │
│   │  Query 1: "visiting hours?"                                    │    │
│   │           Embedding: [0.11, -0.44, 0.77, ...]                  │    │
│   │           Cosine Similarity: 0.97  →  ✓ HIT!                   │    │
│   │                                                                 │    │
│   │  Query 2: "When can I visit?"                                  │    │
│   │           Embedding: [0.10, -0.43, 0.75, ...]                  │    │
│   │           Cosine Similarity: 0.94  →  ✓ HIT!                   │    │
│   │                                                                 │    │
│   │  Query 3: "What's for lunch?"                                  │    │
│   │           Embedding: [0.85, 0.22, -0.15, ...]                  │    │
│   │           Cosine Similarity: 0.23  →  ✗ MISS (different topic) │    │
│   │                                                                 │    │
│   └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│   Threshold: 0.90 (configurable)                                        │
│   - ≥0.95: Very strict (almost exact match)                             │
│   - 0.90-0.95: Recommended (catches paraphrases)                        │
│   - 0.85-0.90: Loose (may over-match)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Two-Tier Cache Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    TWO-TIER CACHE DESIGN                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                     TIER 1: STATIC FAQs                         │   │
│   │                                                                 │   │
│   │   Source: config/faqs.yaml                                      │   │
│   │   Expiry: NEVER                                                 │   │
│   │   Purpose: Known common questions                               │   │
│   │                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │  - "What are the visiting hours at Nawaloka Hospital?"  │   │   │
│   │   │  - "How do I contact Nawaloka Hospital?"                │   │   │
│   │   │  - "What services does Nawaloka provide?"               │   │   │
│   │   │  - "Where is Nawaloka Hospital located?"                │   │   │
│   │   │  - ... (22 FAQs)                                        │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   │                                                                 │   │
│   │   Workflow:                                                     │   │
│   │   1. load_faqs() - Register questions                           │   │
│   │   2. warm_faqs() - Pre-generate responses via RAG               │   │
│   │   3. Queries match FAQs → Instant response                      │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              │ Priority: FAQs checked FIRST             │
│                              ▼                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │                     TIER 2: DYNAMIC HISTORY                     │   │
│   │                                                                 │   │
│   │   Source: User queries (auto-cached after RAG)                  │   │
│   │   Expiry: 24 hours (configurable TTL)                           │   │
│   │   Purpose: Recent/popular queries                               │   │
│   │                                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │  Query                    │ Timestamp    │ Response      │   │   │
│   │   │  ─────────────────────────────────────────────────────── │   │   │
│   │   │  "ECG cost at Nawaloka?"  │ 2h ago      │ "LKR 2500..." │   │   │
│   │   │  "MRI booking process?"   │ 5h ago      │ "Call +94..." │   │   │
│   │   │  "Cardiology doctors?"    │ 12h ago     │ "Dr. Silva.." │   │   │
│   │   │  "Old query"              │ 25h ago     │ [EXPIRED] ❌   │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   │                                                                 │   │
│   │   Workflow:                                                     │   │
│   │   1. Query not in FAQs? Check history                           │   │
│   │   2. Match found within TTL? Return cached                      │   │
│   │   3. No match? Run RAG, cache result                            │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### CAG Complete Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CAG COMPLETE FLOW                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   USER QUERY                                                            │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────────┐                                                       │
│   │ Embed Query │  (Only embedding needed, ~50ms)                       │
│   └──────┬──────┘                                                       │
│          │                                                              │
│          ▼                                                              │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              CHECK FAQ CACHE (Tier 1)                           │   │
│   │                                                                 │   │
│   │   dot(query_embedding, faq_embeddings) → similarity scores      │   │
│   │                                                                 │   │
│   └───────────────────────────┬─────────────────────────────────────┘   │
│                               │                                         │
│               ┌───────────────┴───────────────┐                         │
│               │                               │                         │
│           MATCH ≥ 0.90                    NO MATCH                      │
│               │                               │                         │
│               ▼                               ▼                         │
│   ┌───────────────────────┐    ┌────────────────────────────────────┐   │
│   │ 📦 From Cache (FAQ)   │    │     CHECK HISTORY CACHE (Tier 2)   │   │
│   │                       │    │                                    │   │
│   │ Return cached answer  │    │  dot(query_emb, history_embs)      │   │
│   │ Latency: ~100ms       │    │  Filter by TTL (24h)               │   │
│   │ Cost: $0              │    │                                    │   │
│   └───────────────────────┘    └───────────────┬────────────────────┘   │
│                                                │                        │
│                                ┌───────────────┴───────────────┐        │
│                                │                               │        │
│                            MATCH ≥ 0.90                    NO MATCH     │
│                                │                               │        │
│                                ▼                               ▼        │
│                   ┌───────────────────────┐    ┌────────────────────┐   │
│                   │ 📦 From Cache (HISTORY)│    │ 📚 From Index     │   │
│                   │                       │    │                    │   │
│                   │ Return cached answer  │    │ Run full RAG       │   │
│                   │ Latency: ~200ms       │    │ Latency: ~3s       │   │
│                   │ Cost: $0              │    │ Cost: $$           │   │
│                   └───────────────────────┘    │                    │   │
│                                                │ Cache result to    │   │
│                                                │ history for next   │   │
│                                                │ similar query      │   │
│                                                └────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### CAG Benefits Summary

| Metric                        | Without CAG       | With CAG (Hit)         | Improvement          |
| ----------------------------- | ----------------- | ---------------------- | -------------------- |
| **Latency**             | 2-4s              | <500ms                 | **10x faster** |
| **API Cost**            | $0.003/query | $0 | **100% savings** |                      |
| **Paraphrase Handling** | N/A               | ✓                     | Catches variations   |
| **FAQ Support**         | Manual            | Automatic              | Pre-warm common Q's  |

---

### 4.3 CRAG: Corrective RAG

#### What is CRAG?

CRAG adds **self-correction** to RAG. When retrieval confidence is low, it automatically triggers corrective actions.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CRAG: CORRECTIVE RAG                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   PROBLEM: Basic RAG trusts retrieval blindly                           │
│                                                                         │
│   ┌────────────────────────────────────────────────────────────────┐    │
│   │  Query: "What is the success rate of heart surgeries?"         │    │
│   │                                                                 │    │
│   │  Retrieved chunks:                                              │    │
│   │  1. "Nawaloka offers cardiology services..." (score: 0.65)     │    │
│   │  2. "Our doctors are experienced..." (score: 0.58)             │    │
│   │  3. "Health packages available..." (score: 0.52)               │    │
│   │                                                                 │    │
│   │  LLM generates: "The success rate is very high based on the    │    │
│   │                  experience of our doctors..."                  │    │
│   │                                                                 │    │
│   │  ⚠️  PROBLEM: Answer is hallucinated! No actual data retrieved. │    │
│   └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│   SOLUTION: Confidence scoring + corrective retrieval                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### CRAG Complete Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CRAG COMPLETE FLOW                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   USER QUERY                                                            │
│       │                                                                 │
│       ▼                                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              INITIAL RETRIEVAL (k=4)                            │   │
│   │                                                                 │   │
│   │   Query: "What is the success rate of heart surgeries?"        │   │
│   │                                                                 │   │
│   │   Retrieved:                                                    │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │  Doc 1: "Cardiology services..." (sim: 0.65)            │   │   │
│   │   │  Doc 2: "Experienced doctors..." (sim: 0.58)            │   │   │
│   │   │  Doc 3: "Health packages..."     (sim: 0.52)            │   │   │
│   │   │  Doc 4: "Contact us..."          (sim: 0.48)            │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   │                                                                 │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  │                                      │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              CONFIDENCE SCORING                                 │   │
│   │                                                                 │   │
│   │   Method: Average similarity of top-k documents                 │   │
│   │                                                                 │   │
│   │   confidence = (0.65 + 0.58 + 0.52 + 0.48) / 4 = 0.56          │   │
│   │                                                                 │   │
│   │   Thresholds:                                                   │   │
│   │   ├─ ≥ 0.80: HIGH    → Generate directly                        │   │
│   │   ├─ 0.60-0.80: MED  → Generate with caution                    │   │
│   │   └─ < 0.60: LOW     → Trigger correction ⚠️                    │   │
│   │                                                                 │   │
│   │   Result: 0.56 < 0.60 → LOW CONFIDENCE                          │   │
│   │                                                                 │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  │                                      │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              CORRECTIVE RETRIEVAL                               │   │
│   │                                                                 │   │
│   │   Strategy 1: EXPAND K (k=4 → k=8)                              │   │
│   │   ─────────────────────────────────                             │   │
│   │   Retrieve more documents, hope for better matches              │   │
│   │                                                                 │   │
│   │   Strategy 2: SWITCH CHUNKING STRATEGY                          │   │
│   │   ─────────────────────────────────────                         │   │
│   │   semantic → sliding (higher recall)                            │   │
│   │                                                                 │   │
│   │   Strategy 3: QUERY REFINEMENT                                  │   │
│   │   ─────────────────────────────────                             │   │
│   │   LLM rewrites query for better retrieval:                      │   │
│   │   "success rate heart surgery" → "cardiac surgery outcomes      │   │
│   │    statistics mortality survival rate Nawaloka"                 │   │
│   │                                                                 │   │
│   │   Strategy 4: WEB FALLBACK (Optional)                           │   │
│   │   ───────────────────────────────────                           │   │
│   │   If all else fails, search the web                             │   │
│   │                                                                 │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  │                                      │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              RE-EVALUATE CONFIDENCE                             │   │
│   │                                                                 │   │
│   │   New docs (k=8):                                               │   │
│   │   ┌─────────────────────────────────────────────────────────┐   │   │
│   │   │  Doc 5: "Surgery outcomes report..."  (sim: 0.78) ← NEW │   │   │
│   │   │  Doc 6: "Mortality rates..."          (sim: 0.72) ← NEW │   │   │
│   │   │  ...                                                    │   │   │
│   │   └─────────────────────────────────────────────────────────┘   │   │
│   │                                                                 │   │
│   │   New confidence: 0.68 → MEDIUM (acceptable)                    │   │
│   │                                                                 │   │
│   └──────────────────────────────┬──────────────────────────────────┘   │
│                                  │                                      │
│                                  ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │              GENERATE WITH CORRECTED CONTEXT                    │   │
│   │                                                                 │   │
│   │   LLM generates answer using improved context                   │   │
│   │                                                                 │   │
│   │   Output includes:                                              │   │
│   │   - answer: "Based on available data, Nawaloka's cardiac        │   │
│   │             surgery department has a 95% success rate..."       │   │
│   │   - confidence_initial: 0.56                                    │   │
│   │   - confidence_final: 0.68                                      │   │
│   │   - correction_applied: True                                    │   │
│   │   - correction_type: "expanded_k"                               │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### CRAG Confidence Scoring

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CONFIDENCE SCORING METHODS                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   METHOD 1: Average Similarity Score                                    │
│   ────────────────────────────────────                                  │
│                                                                         │
│   confidence = mean([doc.similarity for doc in top_k_docs])             │
│                                                                         │
│   Pros: Simple, fast                                                    │
│   Cons: Doesn't consider content relevance                              │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   METHOD 2: LLM Self-Evaluation                                         │
│   ─────────────────────────────────                                     │
│                                                                         │
│   Prompt LLM to rate evidence quality:                                  │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  "Given the following evidence and question, rate how well     │   │
│   │   the evidence answers the question on a scale of 0-10.        │   │
│   │                                                                 │   │
│   │   Question: {query}                                             │   │
│   │   Evidence: {context}                                           │   │
│   │                                                                 │   │
│   │   Respond with ONLY a number 0-10."                             │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   confidence = llm_score / 10                                           │
│                                                                         │
│   Pros: Content-aware, catches irrelevant high-similarity matches       │
│   Cons: Additional LLM call, slower                                     │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   METHOD 3: Hybrid (Recommended)                                        │
│   ───────────────────────────────                                       │
│                                                                         │
│   1. Fast check: avg similarity                                         │
│   2. If borderline (0.55-0.70): use LLM evaluation                      │
│   3. Cache LLM evaluations for similar contexts                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### CRAG vs Basic RAG

| Aspect                         | Basic RAG | CRAG                          |
| ------------------------------ | --------- | ----------------------------- |
| **Confidence Awareness** | None      | Scores every response         |
| **Self-Correction**      | None      | Automatic retry               |
| **Latency**              | 2-3s      | 2-5s (depends on correction)  |
| **Answer Quality**       | Good      | Better (+10-20% relevance)    |
| **Hallucination Risk**   | Higher    | Lower (detects weak evidence) |
| **Complexity**           | Simple    | Moderate                      |

---

## 5. Part 4: KV-Cache Optimization

### What is KV-Cache?

**KV-Cache** (Key-Value Cache) is an internal LLM optimization that caches intermediate computations for repeated prompt prefixes.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    KV-CACHE EXPLAINED                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   HOW LLMs PROCESS PROMPTS                                              │
│   ─────────────────────────                                             │
│                                                                         │
│   For each token, the LLM computes:                                     │
│   - Key (K): What this token represents                                 │
│   - Value (V): What information this token contributes                  │
│   - Attention: How tokens relate to each other                          │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  "You are a helpful assistant for Nawaloka Hospital..."         │   │
│   │                                                                 │   │
│   │  Token 1: "You"    → K₁, V₁                                     │   │
│   │  Token 2: "are"    → K₂, V₂ (attends to K₁)                     │   │
│   │  Token 3: "a"      → K₃, V₃ (attends to K₁, K₂)                 │   │
│   │  Token 4: "helpful"→ K₄, V₄ (attends to K₁, K₂, K₃)             │   │
│   │  ...                                                            │   │
│   │  Token N: "..."    → Kₙ, Vₙ (attends to ALL previous)           │   │
│   │                                                                 │   │
│   │  Computation: O(N²) - quadratic in sequence length!             │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│   KV-CACHE OPTIMIZATION                                                 │
│   ─────────────────────                                                 │
│                                                                         │
│   If the prompt PREFIX is identical, reuse cached K,V values:           │
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  Turn 1: "You are a helpful assistant..." + Query 1             │   │
│   │          └─────────────────────┬─────────┘                      │   │
│   │                                │                                │   │
│   │                          [CACHE K,V for prefix]                 │   │
│   │                                │                                │   │
│   │  Turn 2: "You are a helpful assistant..." + Query 2             │   │
│   │          └─────────────────────┬─────────┘                      │   │
│   │                                │                                │   │
│   │                          [REUSE cached K,V]                     │   │
│   │                          Only compute for Query 2!              │   │
│   │                                                                 │   │
│   │  Result: ~30-50% latency reduction for multi-turn               │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### KV-Cache Optimized Prompt Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    KV-CACHE OPTIMIZED PROMPT                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  STABLE PREFIX (Cached across turns)                            │   │
│   │  ═══════════════════════════════════                            │   │
│   │                                                                 │   │
│   │  ┌─────────────────────────────────────────────────────────┐    │   │
│   │  │  SYSTEM HEADER (Role, Rules, Style)                     │    │   │
│   │  │                                                         │    │   │
│   │  │  "You are a helpful assistant for Nawaloka Hospital.    │    │   │
│   │  │   GROUNDING: Only use EVIDENCE provided below.          │    │   │
│   │  │   SAFETY: Do not provide medical diagnoses.             │    │   │
│   │  │   STYLE: Be professional, cite sources as [URL]."       │    │   │
│   │  │                                                         │    │   │
│   │  └─────────────────────────────────────────────────────────┘    │   │
│   │                                                                 │   │
│   │  ┌─────────────────────────────────────────────────────────┐    │   │
│   │  │  TOOL SCHEMAS (If using function calling)               │    │   │
│   │  │                                                         │    │   │
│   │  │  { "name": "search_knowledge_base", ... }               │    │   │
│   │  │  { "name": "book_appointment", ... }                    │    │   │
│   │  │                                                         │    │   │
│   │  └─────────────────────────────────────────────────────────┘    │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              │ ← KV-Cache boundary                      │
│                              │   (Keep identical across turns!)         │
│                              │                                          │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │  DYNAMIC CONTENT (Changes per turn)                             │   │
│   │  ══════════════════════════════════                             │   │
│   │                                                                 │   │
│   │  ┌─────────────────────────────────────────────────────────┐    │   │
│   │  │  EVIDENCE[] (Retrieved chunks)                          │    │   │
│   │  │                                                         │    │   │
│   │  │  EVIDENCE:                                              │    │   │
│   │  │  [1] URL: https://nawaloka.com/cardiology               │    │   │
│   │  │      "The Cardiology Centre provides ECG, echo..."      │    │   │
│   │  │                                                         │    │   │
│   │  │  [2] URL: https://nawaloka.com/services                 │    │   │
│   │  │      "Our services include 24/7 emergency care..."      │    │   │
│   │  │                                                         │    │   │
│   │  └─────────────────────────────────────────────────────────┘    │   │
│   │                                                                 │   │
│   │  ┌─────────────────────────────────────────────────────────┐    │   │
│   │  │  USER QUERY                                             │    │   │
│   │  │                                                         │    │   │
│   │  │  "What cardiology services does Nawaloka offer?"        │    │   │
│   │  │                                                         │    │   │
│   │  └─────────────────────────────────────────────────────────┘    │   │
│   │                                                                 │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### KV-Cache Best Practices

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    KV-CACHE DO's AND DON'Ts                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ✅ DO                                                                 │
│   ────                                                                  │
│                                                                         │
│   1. Keep system prompts IDENTICAL across turns                         │
│                                                                         │
│      Turn 1: "You are a helpful assistant for Nawaloka Hospital..."     │
│      Turn 2: "You are a helpful assistant for Nawaloka Hospital..."     │
│      Turn 3: "You are a helpful assistant for Nawaloka Hospital..."     │
│              ↑ Same text = KV-Cache reused                              │
│                                                                         │
│   2. Place stable content FIRST in prompt                               │
│                                                                         │
│      [System Header]     ← Stable (cached)                              │
│      [Tool Definitions]  ← Stable (cached)                              │
│      [Evidence]          ← Dynamic (not cached)                         │
│      [User Query]        ← Dynamic (not cached)                         │
│                                                                         │
│   3. Use consistent formatting                                          │
│                                                                         │
│      Always "EVIDENCE:" not sometimes "CONTEXT:" or "DOCUMENTS:"        │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   ❌ DON'T                                                              │
│   ──────                                                                │
│                                                                         │
│   1. Modify system prompt between turns                                 │
│                                                                         │
│      Turn 1: "You are a helpful assistant..."                           │
│      Turn 2: "You are a VERY helpful assistant..."  ← Cache miss!       │
│                                                                         │
│   2. Include dynamic data in stable section                             │
│                                                                         │
│      "You are a helpful assistant. Today is {date}..."                  │
│      ↑ Date changes = cache invalidated every day                       │
│                                                                         │
│   3. Randomize prompt structure                                         │
│                                                                         │
│      Sometimes: [System] [Evidence] [Query]                             │
│      Sometimes: [System] [Query] [Evidence]  ← Cache miss!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### KV-Cache Impact Example

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    KV-CACHE PERFORMANCE IMPACT                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   SCENARIO: 3-turn conversation                                         │
│                                                                         │
│   System prompt: 500 tokens (stable)                                    │
│   Evidence: 1000 tokens per turn (dynamic)                              │
│   Query: 50 tokens per turn (dynamic)                                   │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   WITHOUT KV-CACHE OPTIMIZATION                                         │
│                                                                         │
│   Turn 1: Process 500 + 1000 + 50 = 1550 tokens     → 2.5s              │
│   Turn 2: Process 500 + 1000 + 50 = 1550 tokens     → 2.5s              │
│   Turn 3: Process 500 + 1000 + 50 = 1550 tokens     → 2.5s              │
│   ────────────────────────────────────────────────────────              │
│   Total: 7.5s                                                           │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   WITH KV-CACHE OPTIMIZATION                                            │
│                                                                         │
│   Turn 1: Process 500 + 1000 + 50 = 1550 tokens     → 2.5s              │
│   Turn 2: Reuse 500 + Process 1050 = 1050 tokens    → 1.8s  (28% ↓)     │
│   Turn 3: Reuse 500 + Process 1050 = 1050 tokens    → 1.8s  (28% ↓)     │
│   ────────────────────────────────────────────────────────              │
│   Total: 6.1s (19% faster overall)                                      │
│                                                                         │
│   ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│   NOTE: Actual savings depend on:                                       │
│   - Model architecture                                                  │
│   - Stable prefix length                                                │
│   - Provider implementation                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Teaching Tips & Exercises

### 6.1 Suggested Exercises

#### Exercise 0: Playwright Web Scraping (45 min)

```
OBJECTIVE: Crawl a simple website and extract structured content

SETUP:
1. Install Playwright: pip install playwright && python -m playwright install chromium
2. Choose a target site (e.g., local hospital, university, or your own site)
3. Identify the base URL and content structure

TASKS:
a) Basic Crawl
   - Set max_depth=2, request_delay=3.0
   - Crawl the site
   - Count pages extracted

b) Content Analysis
   - Check extracted markdown files
   - Are headings preserved?
   - Is content clean (no nav/footer)?

c) Link Discovery
   - How many links discovered per page?
   - Any external links incorrectly included?
   - Any pages skipped that should be included?

DELIVERABLE:
| Metric | Value |
|--------|-------|
| Pages crawled | ? |
| Total content (chars) | ? |
| Average page size | ? |
| Crawl time | ? |
| Pages skipped | ? |

DISCUSSION:
- What challenges did you face with JavaScript-rendered content?
- How would you handle pagination (e.g., /page/1, /page/2)?
- How would you respect robots.txt?
```

#### Exercise 1: Chunking Comparison (30 min)

```
OBJECTIVE: Compare chunking strategies on the same document

SETUP:
1. Provide a 2000-word Markdown document (hospital services)
2. Students implement all 5 strategies
3. Count chunks, measure average size

DELIVERABLE:
| Strategy     | Chunks | Avg Size | Largest | Smallest |
|--------------|--------|----------|---------|----------|
| Semantic     | ?      | ?        | ?       | ?        |
| Fixed        | ?      | ?        | ?       | ?        |
| Sliding      | ?      | ?        | ?       | ?        |
| Parent-Child | ?      | ?        | ?       | ?        |
| Late         | ?      | ?        | ?       | ?        |

DISCUSSION:
- Which strategy produces the most consistent chunks?
- Which preserves document structure best?
- Which would you recommend for a hospital Q&A system?
```

#### Exercise 2: CAG Cache Hit Rate (45 min)

```
OBJECTIVE: Measure semantic matching effectiveness

SETUP:
1. Pre-populate cache with 10 FAQ responses
2. Test with 20 queries (10 exact, 10 paraphrased)
3. Measure hit rate at different thresholds

TASKS:
a) Threshold 0.95: How many hits? (Expect: ~10, exact only)
b) Threshold 0.90: How many hits? (Expect: ~15, some paraphrases)
c) Threshold 0.85: How many hits? (Expect: ~18, most paraphrases)
d) Threshold 0.80: Any false positives? (Check relevance)

DISCUSSION:
- What's the optimal threshold for your use case?
- How do you balance hit rate vs. accuracy?
```

#### Exercise 3: CRAG Confidence Tuning (45 min)

```
OBJECTIVE: Find optimal confidence threshold

SETUP:
1. Prepare 20 test queries (10 answerable, 10 unanswerable)
2. Run CRAG with different thresholds

TASKS:
a) Threshold 0.80: Count corrections triggered
b) Threshold 0.60: Count corrections triggered
c) Threshold 0.40: Count corrections triggered

ANALYSIS:
- At which threshold do you catch unanswerable queries?
- At which threshold do you over-correct answerable queries?
- What's the cost (latency) of each threshold?
```

### 6.2 Common Student Questions

**Q: Why does Playwright scraping take so long?**

A: Playwright is slower than HTTP scrapers because it:

1. Launches a real browser (Chromium)
2. Renders JavaScript (React, Vue, Angular)
3. Waits for dynamic content to load
4. Respects polite crawling delays (2s per page)

For a 25-page site with 2s delays: ~50 seconds + rendering time = ~2-3 minutes total.

Tips to speed up:

- Reduce `request_delay` (but be polite!)
- Reduce `max_depth` if you don't need deep pages
- Use exclude patterns to skip irrelevant sections

**Q: My crawl returns empty pages. Why?**

A: Common causes:

1. **JS not rendering**: Increase wait time: `await page.wait_for_timeout(5000)`
2. **SPA routing**: The site uses client-side routing; wait for specific selectors
3. **Anti-bot protection**: Site blocks headless browsers
4. **Content in iframes**: Need to switch to iframe context

**Q: When should I use Parent-Child vs Late Chunking?**

A:

- **Parent-Child**: When you need predictable retrieval behavior. Parents are pre-computed, so latency is consistent.
- **Late Chunking**: When index size matters or queries vary widely. Dynamic splitting adapts but adds runtime overhead.

**Q: Can I combine CAG and CRAG?**

A: Yes! Recommended pipeline:

1. Check CAG cache first (instant if hit)
2. On cache miss, run CRAG (with correction)
3. Cache the corrected answer

**Q: How do I know if my KV-Cache is working?**

A: Monitor:

- Time-to-first-token (TTFT) across turns
- If TTFT decreases on turn 2+, KV-Cache is helping
- Some providers (OpenAI) report cache usage in API response

---

## 7. Quick Reference

### Playwright Scraping Quick Setup

```python
from context_engineering.application.ingest_documents_service import NawalokaWebCrawler

# Initialize crawler
crawler = NawalokaWebCrawler(
    base_url="https://www.example.com",
    max_depth=3,
    exclude_patterns=["/login", "/admin", ".pdf", ".jpg"]
)

# Crawl (returns list of documents)
documents = crawler.crawl(
    start_urls=["https://www.example.com"],
    request_delay=2.0  # Polite: 2 seconds between requests
)

# Each document contains:
# {
#     "url": "https://...",
#     "title": "Page Title",
#     "headings": ["H1", "H2", ...],
#     "content": "# Markdown content...",
#     "links": ["https://...", ...],
#     "depth_level": 2
# }

print(f"✅ Crawled {len(documents)} pages")
```

**Key Parameters**:

| Parameter            | Default | Description              |
| -------------------- | ------- | ------------------------ |
| `max_depth`        | 3       | How deep to follow links |
| `request_delay`    | 2.0     | Seconds between requests |
| `exclude_patterns` | []      | URL patterns to skip     |

**Common Exclude Patterns**:

```python
exclude_patterns = [
    "/login", "/logout", "/admin",  # Auth pages
    "/api/", "/search",             # Dynamic endpoints
    ".pdf", ".jpg", ".png",         # Binary files
    "/cart", "/checkout",           # E-commerce
    "#",                            # Anchor links
]
```

### Chunking Cheat Sheet

| Strategy     | Command                      | Key Params                      |
| ------------ | ---------------------------- | ------------------------------- |
| Semantic     | `semantic_chunk(docs)`     | `max_size=1000, min_size=200` |
| Fixed        | `fixed_chunk(docs)`        | `chunk_size=800, overlap=100` |
| Sliding      | `sliding_chunk(docs)`      | `window=512, stride=256`      |
| Parent-Child | `parent_child_chunk(docs)` | `parent=1200, child=250`      |
| Late         | `late_chunk_index(docs)`   | `base_size=1000`              |

### CAG Quick Setup

```python
from context_engineering.application.chat_service import CAGService, CAGCache
from context_engineering.config import KNOWN_FAQS

# Initialize
cache = CAGCache(
    cache_dir=Path("data/cache"),
    embedder=embeddings,
    similarity_threshold=0.90,
    history_ttl_hours=24
)

cag_service = CAGService(rag_service=rag, cache=cache)

# Load FAQs
cag_service.load_faqs(KNOWN_FAQS)
cag_service.warm_faqs()  # Pre-generate responses

# Query (semantic matching)
result = cag_service.generate("visiting hours?")
# → "📦 From Cache (FAQ)" if matched
```

### CRAG Quick Setup

```python
from context_engineering.application.chat_service import CRAGService

crag_service = CRAGService(
    retriever=retriever,
    llm=llm,
    initial_k=4,
    expanded_k=8
)

result = crag_service.generate(
    query="What is the success rate?",
    confidence_threshold=0.6
)

print(f"Confidence: {result['confidence_final']}")
print(f"Corrected: {result['correction_applied']}")
```

### KV-Cache Template

```python
SYSTEM_PROMPT = """You are a helpful assistant for Nawaloka Hospital.

GROUNDING: Only use EVIDENCE provided below.
SAFETY: Do not provide medical diagnoses.
STYLE: Be professional, cite sources as [URL].
"""

# Keep SYSTEM_PROMPT identical across ALL turns
# Only change EVIDENCE and QUERY
```

---

## Appendix: Additional Resources

### Code Repository Structure

```
Context Engineering/
├─ config/
│  ├─ config.yaml          # CAG/CRAG thresholds
│  └─ faqs.yaml            # Pre-defined FAQs
├─ src/context_engineering/
│  └─ application/chat_service/
│     ├─ rag_service.py    # Basic RAG
│     ├─ cag_cache.py      # Semantic cache
│     ├─ cag_service.py    # CAG workflow
│     └─ crag_service.py   # CRAG workflow
├─ notebooks/
│  ├─ 02_chunk_and_embed.ipynb  # Chunking demo
│  └─ 03_chat_with_web_demo.ipynb  # RAG/CAG/CRAG demo
└─ homework/
   ├─ 04_parent_child_*.ipynb
   └─ 05_late_chunking_*.ipynb
```

### Recommended Reading

1. **Chunking**: "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (Lewis et al., 2020)
2. **CRAG**: "Corrective Retrieval Augmented Generation" (Yan et al., 2024)
3. **KV-Cache**: "Efficient Memory Management for Large Language Model Serving with PagedAttention" (Kwon et al., 2023)

---

**Last Updated**: January 2026
**Version**: 1.0
**Author**: Zuu Crew AI Education Team
