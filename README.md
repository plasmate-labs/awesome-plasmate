# Awesome Plasmate [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for [Plasmate](https://plasmate.app) - the browser engine for AI agents.

## Contents

- [Official](#official)
- [Commercial](#commercial)
- [Installation](#installation)
- [AI Framework Integrations](#ai-framework-integrations)
- [Automation & No-Code](#automation--no-code)
- [Web Scraping](#web-scraping)
- [Auditing Tools](#auditing-tools)
- [Automation & Workflows](#automation--workflows)
- [Database & Storage](#database--storage)
- [Developer Tools](#developer-tools)
- [Example Apps](#example-apps)
- [Quickstart Templates](#quickstart-templates)
- [Standards & Proposals](#standards--proposals)
- [Marketing & Brand](#marketing--brand)
- [Articles & Talks](#articles--talks)
- [Community](#community)

## Official

- [Plasmate Engine](https://github.com/plasmate-labs/plasmate) - The core browser engine. Rust, Apache 2.0.
- [Documentation](https://docs.plasmate.app) - Official docs site.
- [Website](https://plasmate.app) - Landing page with benchmarks and comparison.
- [MCP Registry](https://registry.modelcontextprotocol.io/servers/io.github.plasmate-labs%2Fplasmate) - Listed on the official MCP Registry. First browser/web tool in the registry.
- [SOM Cache](https://github.com/plasmate-labs/som-cache) - Semantic CDN for AI agents.
- [Plasmate Cloud](https://github.com/plasmate-labs/plasmate-cloud) - Fleet orchestration (coming soon).
- [Chrome Extension](https://github.com/plasmate-labs/plasmate-extension) - Export auth cookies to Plasmate.
- [Blog](https://blog.plasmate.app) - Technical blog with benchmarks, tutorials, and case studies.

## Commercial

- [Plasmate Labs](https://plasmatelabs.com) - Company site. Research-driven AI infrastructure.
- [Plasmate Cloud](https://cloud.plasmate.app) - Managed SOM compilation, fleet orchestration, proxy network.
- [SOM Cache](https://somcache.com) - Semantic CDN for AI agents. Pre-compiled structured web content.
- [SOMReady](https://somready.com) - SaaS for publishers. Serve SOM to AI agents, analytics dashboard, attribution tracking.

## Installation

- **Rust:** `cargo install plasmate`
- **Python:** `pip install plasmate`
- **Node.js:** `npm install plasmate`
- **Homebrew:** `brew tap plasmate-labs/plasmate && brew install plasmate`
- **MCP:** `claude mcp add plasmate -- npx plasmate-mcp`

## AI Framework Integrations

- [LangChain](https://github.com/plasmate-labs/langchain-plasmate) - PlasmateSOMLoader, PlasmateWebBrowseTool, PlasmateBatchLoader.
- [LlamaIndex](https://github.com/plasmate-labs/llamaindex-plasmate) - PlasmateWebReader for RAG pipelines.
- [Browser Use](https://github.com/plasmate-labs/plasmate/tree/master/integrations/browser-use) - Drop-in SOM extractor replacing Browser Use's default DOM serialisation.
- [CrewAI](https://github.com/plasmate-labs/crewai-plasmate) - PlasmateFetchTool for CrewAI agents.
- [AutoGen](https://github.com/plasmate-labs/autogen-plasmate) - plasmate_fetch function for AutoGen.
- [Smolagents](https://github.com/plasmate-labs/smolagents-plasmate) - PlasmateFetchTool for HuggingFace Smolagents.
- [Haystack](https://github.com/plasmate-labs/haystack-plasmate) - PlasmateWebFetcher component for deepset's RAG framework.
- [DSPy](https://github.com/plasmate-labs/dspy-plasmate) - PlasmateRetriever and tools for Stanford's LLM programming framework.
- [Dify](https://github.com/plasmate-labs/dify-plasmate) - Tool plugin for the open-source LLM application platform.
- [MCP Server](https://github.com/plasmate-labs/plasmate-mcp) - Use with Claude Code, Claude Desktop, Cursor, Windsurf. ([npm](https://www.npmjs.com/package/plasmate-mcp))
- [OpenAI GPT Action](https://github.com/plasmate-labs/openai-gpt-plasmate) - Give ChatGPT custom GPTs structured web browsing.
- [OpenClaw Skill](https://github.com/plasmate-labs/skill-openclaw) - Browse the web via Plasmate in OpenClaw.
- [Langflow](https://github.com/plasmate-labs/langflow-plasmate) - Custom components for the visual AI builder (146K stars).
- [Stagehand](https://github.com/plasmate-labs/stagehand-plasmate) - Integration with Stagehand's act/extract/observe primitives.
- [Graphiti](https://github.com/plasmate-labs/graphiti-plasmate) - Build real-time knowledge graphs from web content.
- [Semantic Kernel](https://github.com/plasmate-labs/semantic-kernel-plasmate) - Microsoft's AI orchestration framework plugin.
- [Vercel AI SDK](https://github.com/plasmate-labs/plasmate/tree/master/integrations/vercel-ai) - Tools for the Vercel AI SDK. ([npm](https://www.npmjs.com/package/@plasmate/ai))
- [Open WebUI](https://github.com/plasmate-labs/openwebui-plasmate) - Tool and function for self-hosted LLM interfaces (124K stars).
- [GitHub Copilot](https://github.com/plasmate-labs/copilot-plasmate) - Copilot SDK extension for structured web browsing.

## Automation & No-Code

- [n8n Community Node](https://github.com/plasmate-labs/n8n-nodes-plasmate) - Use Plasmate in n8n workflows without writing code. Four operations: Fetch Page, Extract Text, Extract Links, Extract Structured Data. Install via `n8n-nodes-plasmate`.
- [Activepieces](https://github.com/plasmate-labs/activepieces-plasmate) - Piece for the open-source Zapier alternative. Three actions with selector filtering.
- [Flowise](https://github.com/plasmate-labs/flowise-plasmate) - Custom nodes for the visual LLM flow builder (51K stars).
- [Make.com](https://github.com/plasmate-labs/make-plasmate) - Custom app for visual workflow automation (Zapier alternative).
- [Zapier](https://github.com/plasmate-labs/zapier-plasmate) - Zapier CLI app with 4 actions and page change trigger.
- [Airtable](https://github.com/plasmate-labs/airtable-plasmate) - Store web content in Airtable with automation scripts.
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

## Web Scraping

- [Scrapy Middleware](https://github.com/plasmate-labs/scrapy-plasmate) - Drop-in Scrapy downloader middleware using Plasmate.
- [Python Scraper](https://github.com/plasmate-labs/plasmate-python) - Standalone Python scraping toolkit with batch support.
- [ScrapeGraphAI](https://github.com/plasmate-labs/scrapegraphai-plasmate) - Plasmate fetcher for graph-based AI scraping pipelines.
- [Crawl4AI](https://github.com/plasmate-labs/crawl4ai-plasmate) - Drop-in replacement for Crawl4AI with 10-100x token compression.
- [Firecrawl](https://github.com/plasmate-labs/firecrawl-plasmate) - Drop-in replacement for Firecrawl with local execution.

## Auditing Tools

- [Site Auditor](https://github.com/plasmate-labs/plasmate-audit) - SEO and content quality auditing. 10x faster than Chrome-based tools.
- [Accessibility Auditor](https://github.com/plasmate-labs/plasmate-a11y) - A11y checks powered by SOM analysis.

## Automation & Workflows

- [n8n Node](https://github.com/plasmate-labs/n8n-nodes-plasmate) - Community node for n8n workflow automation.
- [MarkItDown Plugin](https://github.com/plasmate-labs/markitdown-plasmate) - Convert live URLs via Plasmate instead of BeautifulSoup.
- [Temporal](https://github.com/plasmate-labs/temporal-plasmate) - Enterprise workflow orchestration (used by Stripe, Netflix).

## Database & Storage

- [Supabase](https://github.com/plasmate-labs/supabase-plasmate) - Store and search web content with pgvector semantic search.
- [Prisma](https://github.com/plasmate-labs/prisma-plasmate) - Type-safe ORM integration with full-text search.
- [PlanetScale](https://github.com/plasmate-labs/planetscale-plasmate) - Serverless MySQL with branching workflow.

## Developer Tools

- [VS Code Extension](https://github.com/plasmate-labs/vscode-plasmate) - Fetch and view web pages as SOM directly in your editor.
- [Cursor Extension](https://github.com/plasmate-labs/cursor-plasmate) - Fetch web pages as SOM in the AI-first IDE.
- [Raycast Extension](https://github.com/plasmate-labs/raycast-plasmate) - Fetch web pages as SOM directly from your launcher.
- [Cloudflare Workers](https://github.com/plasmate-labs/cloudflare-worker-plasmate) - Deploy SOM compilation to the edge.
- [Benchmarks](https://github.com/plasmate-labs/plasmate-benchmarks) - Reproducible benchmark suite. Run them yourself.
- [GitHub Action](https://github.com/plasmate-labs/som-action) - Fetch pages with Plasmate in CI/CD workflows.
- [Plasmate WASM](https://github.com/plasmate-labs/plasmate-wasm) - SOM compiler as WebAssembly. Run in any JS runtime — browser, Deno, Bun — without a binary install.
- [Pi Extension](https://github.com/plasmate-labs/pi-plasmate) - Web browsing via Plasmate SOM for the Pi coding agent.
- [Jupyter Notebooks](https://github.com/plasmate-labs/notebooks) - Interactive notebooks for learning Plasmate. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/plasmate-labs/notebooks/blob/main/01-getting-started.ipynb)

## Example Apps

- [Plasmate Chat](https://github.com/plasmate-labs/plasmate-chat) - Chat with any website. RAG demo using Plasmate + LlamaIndex + Streamlit.
- [Price Tracker](https://github.com/plasmate-labs/plasmate-price-tracker) - Monitor product prices, get Slack/Discord/Email alerts on drops.

## Quickstart Templates

- [Python Quickstart](https://github.com/plasmate-labs/quickstart-python) - Use this template to get started with Python.
- [Node.js Quickstart](https://github.com/plasmate-labs/quickstart-node) - Use this template for Node.js.
- [Rust Quickstart](https://github.com/plasmate-labs/quickstart-rust) - Use this template for Rust.
- [Shell Quickstart](https://github.com/plasmate-labs/quickstart-shell) - Three shell scripts using `plasmate fetch` + `jq`. No language runtime required — works anywhere bash and jq are available.
- [Replit Template](https://github.com/plasmate-labs/replit-template) - Try Plasmate in your browser. [![Run on Replit](https://replit.com/badge/github/plasmate-labs/replit-template)](https://replit.com/github/plasmate-labs/replit-template)

## Standards & Proposals

- [W3C Community Group](https://www.w3.org/community/web-content-browser-ai/) - Web Content Browser for AI Agents. Open for anyone to join.
- [SOM Specification](https://docs.plasmate.app/som-spec) - Semantic Object Model v1.0.
- [AWP Specification](https://docs.plasmate.app/awp) - Agent Web Protocol.
- [Robots.txt Proposal](https://docs.plasmate.app/robots-txt-proposal) - SOM directives for robots.txt.
- [Schema.org Proposal](https://github.com/schemaorg/schemaorg/issues/4786) - WebPageSemanticRepresentation type.

## Marketing & Brand

*Official brand guidelines and press kit coming soon. In the meantime, the Plasmate mark and wordmark are used throughout the official repos — see [plasmate-labs/skill-openclaw](https://github.com/plasmate-labs/skill-openclaw) for an approved usage example. Community-contributed social assets (OG cards, square tiles) available on request via [Discord](https://discord.gg/plasmate).*

## Articles & Talks

- [Real-World Token Savings: 51-URL Benchmark Analysis](https://github.com/plasmate-labs/plasmate-benchmarks/blob/main/results/2026-04-01-summary.md) - First full run of the benchmark suite across 51 real-world URLs. Highlights: Google Cloud 117.9x, NYT 110.3x, Linear 81.5x, Stripe docs 54.3x. 6.7M tokens saved in a single pass. Includes category breakdowns, failure analysis, and honest accounting of where SOM loses to raw HTML.
- [Failure Mode Analysis: Why Plasmate Gets 403 on Some Sites](https://github.com/plasmate-labs/plasmate/issues/25) - Investigation into TLS fingerprinting as the root cause of 403s that persist despite browser-realistic HTTP headers. Covers the difference between header-based blocking (fixable with `--user-agent`) and TLS fingerprint detection (requires deeper changes).

*PRs welcome — blog posts, tutorials, conference talks, demo videos.*

## Community

- [Discord](https://discord.gg/plasmate) - Chat with the team and other users.
- [GitHub Discussions](https://github.com/plasmate-labs/plasmate/discussions) - Ask questions and share ideas.
- [X/Twitter](https://x.com/plasmate_labs) - Updates and announcements.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.


---

## Part of the Plasmate Ecosystem

| | |
|---|---|
| **Engine** | [plasmate](https://github.com/plasmate-labs/plasmate) - The browser engine for agents |
| **MCP** | [plasmate-mcp](https://github.com/plasmate-labs/plasmate-mcp) - Claude Code, Cursor, Windsurf |
| **Extension** | [plasmate-extension](https://github.com/plasmate-labs/plasmate-extension) - Chrome cookie export |
| **SDKs** | [Python](https://github.com/plasmate-labs/plasmate-python) / [Node.js](https://github.com/plasmate-labs/quickstart-node) / [Go](https://docs.plasmate.app/sdk-go) / [Rust](https://github.com/plasmate-labs/quickstart-rust) |
| **Frameworks** | [LangChain](https://github.com/langchain-ai/langchain/pull/36208) / [CrewAI](https://github.com/plasmate-labs/crewai-plasmate) / [AutoGen](https://github.com/plasmate-labs/autogen-plasmate) / [Smolagents](https://github.com/plasmate-labs/smolagents-plasmate) / [Langflow](https://github.com/plasmate-labs/langflow-plasmate) / [Flowise](https://github.com/plasmate-labs/flowise-plasmate) |
| **Tools** | [Scrapy](https://github.com/plasmate-labs/scrapy-plasmate) / [Audit](https://github.com/plasmate-labs/plasmate-audit) / [A11y](https://github.com/plasmate-labs/plasmate-a11y) / [GitHub Action](https://github.com/plasmate-labs/som-action) / [WASM](https://github.com/plasmate-labs/plasmate-wasm) |
| **Resources** | [Awesome Plasmate](https://github.com/plasmate-labs/awesome-plasmate) / [Notebooks](https://github.com/plasmate-labs/notebooks) / [Benchmarks](https://github.com/plasmate-labs/plasmate-benchmarks) / [Pi](https://github.com/plasmate-labs/pi-plasmate) |
| **Docs** | [docs.plasmate.app](https://docs.plasmate.app) |
| **W3C** | [Web Content Browser for AI Agents](https://www.w3.org/community/web-content-browser-ai/) |
