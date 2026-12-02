# Crawl4AI in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) by Crawl4AI community · License: Apache-2.0 (see LICENSE).

**Layer:** Eyes — How agents read the world: documents, websites and files of unknown type.

## What it is

An async, Playwright-based crawler with clean Markdown output, content filtering, structured extraction (CSS or LLM), deep crawling, sessions, proxies and a Docker server with a REST API.

## Its job in a swarm

The web eye. A research agent hands it URLs and gets back clean Markdown or JSON to reason over.

## Install

```bash
pip install -U crawl4ai && crawl4ai-setup
```

## Quick start

```python
import asyncio
from crawl4ai import AsyncWebCrawler

async def main():
    async with AsyncWebCrawler() as crawler:
        r = await crawler.arun(url="https://example.com")
        print(r.markdown[:500])

asyncio.run(main())
```

## Wiring it in, step by step

1. pip install crawl4ai, then run crawl4ai-setup (installs the browser).
2. Use AsyncWebCrawler.arun for one page, arun_many or deep crawl for sites.
3. Add an extraction strategy for JSON output.
4. Respect robots.txt and site terms.

## Works well with

- **MarkItDown** — Turns PDF, Word, Excel, PowerPoint, HTML, images and audio into clean Markdown. ([mirror](https://github.com/chaitu0608/markitdown))
- **LangExtract** — Turns messy text into structured data and links every field to its exact source span. ([mirror](https://github.com/chaitu0608/langextract))
- **GenAI Processors** — Python library for async, parallel, streaming Gemini pipelines. ([mirror](https://github.com/chaitu0608/genai-processors))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `crwl --help` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://docs.crawl4ai.com
