# ShelfWise Wiki

Welcome to the **ShelfWise** wiki — the living documentation for the AI Product Portfolio Builder that turns UPC barcodes into marketplace-ready listings.

## What is ShelfWise?

ShelfWise helps small businesses, liquidation buyers, estate-sale resellers, and wholesalers unlock 30–40% more revenue from pallets and lots by automating product research. Paste a list of UPCs or upload a CSV, and ShelfWise returns enriched, e-commerce-ready product listings with verified images, descriptions, attributes, and citations.

**Primary focus:** Help merchants bring products online by turning a POS-exported CSV into marketplace-ready listings for Uber Eats, DoorDash, Grubhub, Shopify, Amazon, eBay, Etsy, and more.

### Key Capabilities

| Capability | Description |
|------------|-------------|
| **UPC-to-Listing Automation** | Paste UPCs or upload a CSV to get complete product records. |
| **Multi-Source Scraping** | 10 core sources + up to 271 registry sources queried concurrently (default 10 registry sources). Per-source health tracking. |
| **Reasoning Agent** | Deduplicates names, weighted-vote brand/category resolution, normalized attributes, and computes confidence scores. |
| **Verified Imagery** | Downloads candidate images and scores them for background, resolution, focus, sharpness, and duplication. Marketplace-aware sizing. Falls back to web image search for local PLUs. Supports manual upload/review. |
| **Optional LLM Enrichment** | Azure OpenAI / GitHub Models / Ollama integration with deterministic local fallback. |
| **Live Streaming UI** | Real-time SSE progress bars and job status updates. |
| **Multi-Format Export** | 11 formats with filtering and preview: CSV, JSON, Shopify, Amazon, WooCommerce, eBay, Etsy, BigCommerce, DoorDash, Uber Eats, Grubhub. |
| **Accessibility First** | WCAG 2.1 AA compliant, keyboard navigation, screen-reader support, reduced motion & high contrast. |

## Quick Links

- [🚀 Getting Started](Getting-Started)
- [🎯 Use Cases](Use-Cases)
- [🏗️ Architecture](Architecture)
- [📡 API Reference](API-Reference)
- [⚙️ Configuration](Configuration)
- [🗺️ Roadmap](Roadmap)
- [🧪 Testing](Testing)
- [🚢 Deployment](Deployment)

## Project Status

> **Current phase:** Hackathon-ready MVP with local reasoning, optional Azure OpenAI enrichment, Docker support, and CI/CD via GitHub Actions.

ShelfWise works **without any API keys** using a deterministic local reasoning engine. Optional cloud AI services can be enabled for higher-confidence enrichment.

## Repository

- Source code: `agents-league-shelfwise/`
- Main docs: `README.md`, `INNOVATION_STUDIO.md`, `TESTING_PLAN.md`
- License: MIT
