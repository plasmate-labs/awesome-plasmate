# Awesome Plasmate [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for [Plasmate](https://plasmate.app) - the browser engine for AI agents.

## Contents

- [Official](#official)
- [Installation](#installation)
- [AI Framework Integrations](#ai-framework-integrations)
- [Web Scraping](#web-scraping)
- [Auditing Tools](#auditing-tools)
- [Developer Tools](#developer-tools)
- [Quickstart Templates](#quickstart-templates)
- [Standards & Proposals](#standards--proposals)
- [Marketing & Brand](#marketing--brand)
- [Articles & Talks](#articles--talks)
- [Community](#community)

## Official

- [Plasmate Engine](https://github.com/plasmate-labs/plasmate) - The core browser engine. Rust, Apache 2.0.
- [Documentation](https://docs.plasmate.app) - Official docs site.
- [Website](https://plasmate.app) - Landing page with benchmarks and comparison.
- [SOM Cache](https://github.com/plasmate-labs/som-cache) - Semantic CDN for AI agents.
- [Plasmate Cloud](https://github.com/plasmate-labs/plasmate-cloud) - Fleet orchestration (coming soon).
- [Chrome Extension](https://github.com/plasmate-labs/plasmate-extension) - Export auth cookies to Plasmate.

## Installation

- **Rust:** `cargo install plasmate`
- **Python:** `pip install plasmate`
- **Node.js:** `npm install plasmate`
- **Homebrew:** `brew tap plasmate-labs/plasmate && brew install plasmate`
- **MCP:** `claude mcp add plasmate -- npx plasmate-mcp`

## AI Framework Integrations

- [LangChain](https://github.com/langchain-ai/langchain/pull/36208) - PlasmateSOMLoader, PlasmateWebBrowseTool, PlasmateBatchLoader. (PR pending)
- [LlamaIndex](https://github.com/run-llama/llama_index/pull/21144) - PlasmateWebReader for RAG pipelines. (PR pending)
- [Browser Use](https://github.com/browser-use/browser-use/pull/4516) - Integration guide and decision matrix. (PR pending)
- [CrewAI](https://github.com/plasmate-labs/crewai-plasmate) - PlasmateFetchTool for CrewAI agents.
- [AutoGen](https://github.com/plasmate-labs/autogen-plasmate) - plasmate_fetch function for AutoGen.
- [Smolagents](https://github.com/plasmate-labs/smolagents-plasmate) - PlasmateFetchTool for HuggingFace Smolagents.
- [MCP Server](https://github.com/plasmate-labs/plasmate-mcp) - Use with Claude Code, Claude Desktop, Cursor, Windsurf. ([npm](https://www.npmjs.com/package/plasmate-mcp))
- [OpenClaw Skill](https://github.com/plasmate-labs/skill-openclaw) - Browse the web via Plasmate in OpenClaw.

## Web Scraping

- [Scrapy Middleware](https://github.com/plasmate-labs/scrapy-plasmate) - Drop-in Scrapy downloader middleware using Plasmate.
- [Python Scraper](https://github.com/plasmate-labs/plasmate-python) - Standalone Python scraping toolkit with batch support.

## Auditing Tools

- [Site Auditor](https://github.com/plasmate-labs/plasmate-audit) - SEO and content quality auditing. 10x faster than Chrome-based tools.
- [Accessibility Auditor](https://github.com/plasmate-labs/plasmate-a11y) - A11y checks powered by SOM analysis.

## Developer Tools

- [Benchmarks](https://github.com/plasmate-labs/plasmate-benchmarks) - Reproducible benchmark suite. Run them yourself.
- [GitHub Action](https://github.com/plasmate-labs/som-action) - Fetch pages with Plasmate in CI/CD workflows.
- [Jupyter Notebooks](https://github.com/plasmate-labs/notebooks) - Interactive notebooks for learning Plasmate. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/plasmate-labs/notebooks/blob/main/01-getting-started.ipynb)

## Quickstart Templates

- [Python Quickstart](https://github.com/plasmate-labs/quickstart-python) - Use this template to get started with Python.
- [Node.js Quickstart](https://github.com/plasmate-labs/quickstart-node) - Use this template for Node.js.
- [Rust Quickstart](https://github.com/plasmate-labs/quickstart-rust) - Use this template for Rust.
- [Replit Template](https://github.com/plasmate-labs/replit-template) - Try Plasmate in your browser. [![Run on Replit](https://replit.com/badge/github/plasmate-labs/replit-template)](https://replit.com/github/plasmate-labs/replit-template)

## Standards & Proposals

- [W3C Community Group](https://www.w3.org/community/web-content-browser-ai/) - Web Content Browser for AI Agents. Open for anyone to join.
- [SOM Specification](https://docs.plasmate.app/som-spec) - Semantic Object Model v1.0.
- [AWP Specification](https://docs.plasmate.app/awp) - Agent Web Protocol.
- [Robots.txt Proposal](https://docs.plasmate.app/robots-txt-proposal) - SOM directives for robots.txt.
- [Schema.org Proposal](https://github.com/schemaorg/schemaorg/issues/4786) - WebPageSemanticRepresentation type.

## Marketing & Brand

*Coming soon.*

## Articles & Talks

*Coming soon. PRs welcome!*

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
| **Frameworks** | [LangChain](https://github.com/langchain-ai/langchain/pull/36208) / [CrewAI](https://github.com/plasmate-labs/crewai-plasmate) / [AutoGen](https://github.com/plasmate-labs/autogen-plasmate) / [Smolagents](https://github.com/plasmate-labs/smolagents-plasmate) |
| **Tools** | [Scrapy](https://github.com/plasmate-labs/scrapy-plasmate) / [Audit](https://github.com/plasmate-labs/plasmate-audit) / [A11y](https://github.com/plasmate-labs/plasmate-a11y) / [GitHub Action](https://github.com/plasmate-labs/som-action) |
| **Resources** | [Awesome Plasmate](https://github.com/plasmate-labs/awesome-plasmate) / [Notebooks](https://github.com/plasmate-labs/notebooks) / [Benchmarks](https://github.com/plasmate-labs/plasmate-benchmarks) |
| **Docs** | [docs.plasmate.app](https://docs.plasmate.app) |
| **W3C** | [Web Content Browser for AI Agents](https://www.w3.org/community/web-content-browser-ai/) |
