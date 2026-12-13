# Komood Store Feed

## Shopify API

This scraper uses Shopify's `/products.json` API endpoint instead of HTML scraping. This was implemented by a previous agent and is likely more robust than web scraping since it's a stable API.

## No Item Limit

Unlike other feeds that cap at 50 items, this feed tracks all products without limit.

**Rationale:** Komood rotates the display order of shirts in the store. A limit would cause new shirts that aren't shown at the top to be excluded from the feed. Since this is a small store with a limited number of products, tracking all of them is safe.

## ID Cleaning

Product IDs are cleaned before deduplication:
- `ausverkauft-` prefix is stripped (added when item is sold out)
- `-t-shirt` suffix is stripped (inconsistently present)

**Rationale:** Komood changes product handles based on availability status. The cleaning ensures the same shirt isn't treated as a new product when it goes in/out of stock. The suffix removal handles their inconsistent naming.
