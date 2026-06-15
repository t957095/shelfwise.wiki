# Use Cases

ShelfWise is built to help anyone who needs to turn raw product identifiers into complete, sellable listings. The primary focus is helping small businesses and merchants bring their products online quickly.

## POS CSV → Delivery App Listings

**The core go-to-market use case:** A merchant downloads a CSV from their point-of-sale (POS) system, uploads it to ShelfWise, and receives enriched product data ready for delivery marketplaces.

### Target Users

- Restaurants moving onto third-party delivery apps
- Convenience stores and grocers selling on Uber Eats, DoorDash, Grubhub, or Instacart
- Liquor stores, bakeries, and specialty shops listing inventory online
- Ghost kitchens and virtual brands expanding to multiple platforms

### Workflow

1. Merchant exports a CSV from Square, Toast, Clover, Lightspeed, or another POS.
2. The CSV contains at minimum a `upc` column ( ShelfWise accepts it as-is ).
3. ShelfWise scrapes public databases, verifies images, and resolves names and categories.
4. Merchant downloads a marketplace-formatted export.
5. Merchant uploads the file to Uber Eats, DoorDash, Grubhub, Shopify, or their own website.

### Why It Matters

- POS exports often contain truncated or inconsistent names.
- Marketplace onboarding requires high-quality photos and descriptions.
- Manual listing creation for hundreds of SKUs is slow and error-prone.
- ShelfWise can cut onboarding time from days to minutes.

## Liquidation & Estate-Sale Resellers

- Buy pallets or lots with only UPC barcodes.
- Quickly generate e-commerce listings with images and descriptions.
- Export to Amazon, eBay, Etsy, Shopify, WooCommerce, or BigCommerce.

## Wholesalers & Distributors

- Maintain a digital catalog from a simple UPC list.
- Share enriched product data with retail buyers.
- Generate consistent descriptions and specs across a large catalog.

## Small Retailers

- Bring a brick-and-mortar inventory online.
- Create a searchable product gallery for a personal website.
- Keep listings updated by re-uploading the POS export.

## Future Platform Play

ShelfWise is designed to be valuable to delivery platforms themselves. A potential path is partnering with or selling to companies like **Uber**, **DoorDash**, **Grubhub**, or their merchant-services divisions, enabling their clients to upload POS CSVs directly within the platform and auto-generate compliant listings.

## Supported Exports by Channel

| Channel | Export Format |
|---------|---------------|
| Uber Eats | Uber Eats CSV |
| DoorDash | DoorDash CSV |
| Grubhub | Grubhub CSV |
| Shopify | Shopify CSV |
| Amazon | Amazon listing CSV |
| eBay | eBay listing CSV |
| Etsy | Etsy listing CSV |
| WooCommerce | WooCommerce CSV |
| BigCommerce | BigCommerce CSV |
| Personal website | JSON, CSV |

## Metrics That Matter

- **Time to list**: from POS export to marketplace-ready file.
- **Coverage rate**: % of UPCs successfully enriched.
- **Confidence score**: quality of each consolidated record.
- **Merchant activation**: time for a new merchant to complete onboarding.
