# Scraping & Reasoning

ShelfWise combines broad web scraping with a deterministic reasoning agent to produce high-confidence product listings.

## Scraping Layer

### Core Sources

These sources have dedicated parsers and are always queried first:

| Source | Weight | Notes |
|--------|--------|-------|
| Open Food Facts | 0.90 | Grocery, food, beverage |
| UPCItemDB | 0.85 | General product database |
| BarcodeLookup | 0.75 | Broad UPC coverage |
| Go-UPC | 0.70 | Product metadata |
| Buycott | 0.65 | Crowdsourced data |
| EANdata | 0.60 | European/article numbering |
| Lookify | 0.55 | Product lookup |
| UPCDatabase | 0.50 | Community database |
| Brave Search | 0.45 | Web fallback (requires API key) |
| Google Search | 0.40 | Web fallback (requires API key) |

### Registry Sources

`backend/scraper_registry.json` defines **271 configurable sources** in addition to the 10 core sources. By default, the top 10 weighted registry sources are queried. Set the `SHELFWISE_MAX_REGISTRY_SOURCES` environment variable to query more (up to all 271).

Each registry entry includes:

- `name`
- `url_template`
- `weight`
- `enabled` flag
- optional `parser` reference

### Concurrency & Resilience

- All sources for a single UPC are queried concurrently.
- Circuit breakers skip sources that fail repeatedly (configurable threshold/recovery time).
- Exponential backoff retries recover transient failures; 4xx client errors are not retried except 429.
- Request coalescing prevents duplicate in-flight requests.
- Rotating user-agents reduce blocking.
- `ScraperHealth` records per-source calls, success rate, and average latency; exposed via `/api/metrics`.

## Reasoning Layer

The `ProductReasoningAgent` transforms raw source records into a single consolidated product.

### Step-by-Step Consolidation

1. **Source weighting** — drop sources below a minimum confidence weight.
2. **Name resolution** — cluster candidate names by Jaccard similarity and select the largest cluster.
3. **Brand resolution** — weighted vote across sources.
4. **Category resolution** — weighted vote across sources.
5. **Attribute merge** — collect all key/value pairs, keeping the highest-weighted value for duplicates.
6. **Description generation** — compose a human-readable description from resolved fields.
7. **Image selection** — pick the highest-scoring verified image.
8. **Confidence scoring** — combine source coverage, field completeness, and enrichment status.
9. **Citation generation** — record which source contributed which fields.
10. **Optional LLM enrichment** — send the consolidated record to an LLM for refinement.

### Confidence Score

Confidence is a float in `[0, 1]` derived from:

- Number and weight of agreeing sources
- Completeness of core fields (name, brand, category, image, description)
- Whether LLM enrichment succeeded
- Image verification score

### Citations

Every consolidated product includes a list of citations:

```json
{
  "source": "Open Food Facts",
  "source_url": "https://world.openfoodfacts.org/product/049000050088",
  "fields": ["name", "brand", "category"],
  "confidence": 0.90,
  "note": "High-confidence grocery source"
}
```

Citations make the reasoning transparent and auditable.

## Optional LLM Enrichment

When an endpoint is configured, the agent sends a structured prompt to:

1. Azure AI Inference SDK
2. Azure AI Projects Agent SDK
3. OpenAI-compatible endpoint (GitHub Models / Ollama)

The LLM can:

- Clean up descriptions
- Standardize category names
- Suggest missing attributes
- Flag low-confidence records

If the LLM call fails or no key is configured, the deterministic local result is returned unchanged.

## Local PLU / No-Photo Fallback

For store-specific PLUs and other codes with no public UPC data, ShelfWise falls back to:

1. Building a product record from POS CSV seed data.
2. Searching the web for product images by name/brand.
3. Running the same verification pipeline on search results.

This keeps the catalog complete even when global databases have no match.

## Delivery-App Use Case

For merchants uploading a POS CSV to list items on Uber Eats, DoorDash, or Grubhub, the reasoning agent is especially valuable:

- POS exports often have inconsistent or truncated names.
- Multiple public databases help recover full product names and photos.
- Category standardization maps POS departments to delivery-app categories.
- Verified images ensure listings meet marketplace guidelines.

## Adding Custom Sources

1. Edit `backend/scraper_registry.json`.
2. Add a parser in `scraper.py` if the response format is non-standard.
3. Tune the `weight` based on observed accuracy.
4. Run `pytest tests/test_scraper.py` to verify.
