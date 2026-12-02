# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.3, Python 3.12 (uv), npm 11.9.0 |
| Overall | **Install and a real crawl passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| install | PASS | 2s | `uv pip install -q -e .` |
| browser-setup | PASS | 211s | `crawl4ai-setup 2>&1 \| tail -5` |
| real-crawl | PASS | 10s | `python -c "import asyncio` |
| undefined | from crawl4ai import AsyncWebCrawler | undefined | `` |
| undefined | async def m(): | undefined | `` |
| undefined |     async with AsyncWebCrawler() as c: | undefined | `` |
| undefined |         r=await c.arun(url='https://example.com'); print(r.success, r.markdown[:120]); assert r.success and 'documentation examples' in r.markdown | undefined | `` |
| undefined | asyncio.run(m())" | undefined | `` |

## What this means

The package installed, `crawl4ai-setup` installed its browser, and a real crawl of example.com succeeded in about one second, returning clean Markdown of the page.

## Output

<details><summary>install — PASS</summary>

```text
(no output)
```

</details>

<details><summary>browser-setup — PASS</summary>

```text
Crawl4AI Cloud is live: the same crawler, hosted.
  1,000 free credits every month, no card.
  Get a key in 10 seconds:  https://crawl4ai.com/signin/?ref=pip
  The library stays open source, forever.   Hide this banner: CRAWL4AI_NO_CLOUD_NOTICE=1
========================================================================
```

</details>

<details><summary>real-crawl — PASS</summary>

```text
from crawl4ai import AsyncWebCrawler
async def m():
    async with AsyncWebCrawler() as c:
        r=await c.arun(url='https://example.com'); print(r.success, r.markdown[:120]); assert r.success and 'documentation examples' in r.markdown
asyncio.run(m())"
[INIT].... → Crawl4AI 0.9.6 
[FETCH]... ↓ https://example.com                                                                                  | ✓ | ⏱: 1.32s 
[SCRAPE].. ◆ https://example.com                                                                                  | ✓ | ⏱: 0.01s 
[COMPLETE] ● https://example.com                                                                                  | ✓ | ⏱: 1.33s 
True This domain is for use in documentation examples without needing permission. This is not a service; avoid relying on it
```

</details>

<details><summary>undefined — from crawl4ai import AsyncWebCrawler</summary>

```text
(no output)
```

</details>

<details><summary>undefined — async def m():</summary>

```text
(no output)
```

</details>

<details><summary>undefined —     async with AsyncWebCrawler() as c:</summary>

```text
(no output)
```

</details>

<details><summary>undefined —         r=await c.arun(url='https://example.com'); print(r.success, r.markdown[:120]); assert r.success and 'documentation examples' in r.markdown</summary>

```text
(no output)
```

</details>

<details><summary>undefined — asyncio.run(m())"</summary>

```text
(no output)
```

</details>

## Not tested here

The repository's own pytest suite was not run: most of it drives a live browser against external sites. The real crawl above covers the core path the Agent Stack guide uses.

## Agent Stack guide check

Quick start (`AsyncWebCrawler().arun`) run for real against example.com in this test.
