# Changelog

All notable changes to ShelfWise are documented in this page.

## [1.0.0] — Hackathon MVP

### Added

- FastAPI backend with SQLite persistence.
- Multi-source UPC scraper with 10 core sources and 271-source JSON registry (default 10 registry sources queried).
- Deterministic product reasoning agent with Jaccard deduplication and weighted voting.
- Optional Azure OpenAI / GitHub Models / Ollama enrichment.
- Image verification pipeline: background, quality, focus, and perceptual-hash deduplication.
- Foundry IQ knowledge graph simulation with BM25 semantic search.
- Accessible vanilla JavaScript frontend with SSE progress streaming.
- Marketplace exports: CSV, JSON, Shopify, Amazon, WooCommerce, eBay, Etsy, BigCommerce, DoorDash, Uber Eats, Grubhub.
- Docker and docker-compose support.
- GitHub Actions CI pipeline.
- POS CSV import workflow for delivery-app listing generation.

### Notes

- Built for the Agents League Hackathon 2026 — Reasoning Agents Track.
- Works without any API keys in deterministic local mode.

## Upcoming

See [Roadmap](Roadmap) for planned features.
