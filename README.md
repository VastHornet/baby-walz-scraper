[Baby Walz Scraper](https://apify.com/studio-amba/baby-walz-scraper?fpr=data)

# Baby-Walz Scraper

Scrape baby and kids products from baby-walz.de, one of Germany's largest online retailers for strollers, car seats, nursery furniture, clothing, and toys for ages 0-6.

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryUrls` | Array | No | Category page URLs from baby-walz.de |
| `searchQuery` | String | No | German keyword, e.g. `"kinderwagen"`, `"maxi cosi"`, `"babybett"` |
| `maxResults` | Integer | No | Product limit (default: 100) |
| `proxyConfiguration` | Object | No | Proxy settings |

Defaults to searching `"baby"` if nothing is provided.

## Output

| Field | Type | Example |
| --- | --- | --- |
| `name` | String | `"Maxi-Cosi CabrioFix i-Size"` |
| `brand` | String | `"Maxi-Cosi"` |
| `price` | Number | `149.99` |
| `originalPrice` | Number | `179.99` |
| `currency` | String | `"EUR"` |
| `ean` | String | EAN/GTIN barcode |
| `sku` | String | Product ID |
| `inStock` | Boolean | `true` |
| `rating` | Number | `4.6` |
| `reviewCount` | Number | `89` |
| `imageUrl` | String | JSON-LD image |
| `imageUrls` | Array | Gallery images from data-src attributes |
| `description` | String | Product description |
| `category` | String | `"Unterwegs > Autositze"` from breadcrumbs |

```
{
    "name": "Maxi-Cosi CabrioFix i-Size",
    "brand": "Maxi-Cosi",
    "price": 149.99,
    "originalPrice": 179.99,
    "currency": "EUR",
    "inStock": true,
    "rating": 4.6,
    "category": "Unterwegs > Autositze",
    "url": "https://www.baby-walz.de/p/maxi-cosi-cabriofix-i-size/",
    "scrapedAt": "2026-03-15T10:00:00.000Z"
}
```

## How it works

- Listing pages: follows `a[href*="/p/"]` links and product card selectors
- Detail pages: JSON-LD `Product` type is the primary data source, with HTML fallback
- Pagination via `rel="next"` and `.pagination__next` links
- Breadcrumbs skip "Home" and "Startseite"
- Max 500 requests per crawl, concurrency limited to 5

## Cost

CheerioCrawler, no browser. **~$0.25 per 1,000 products.**

## Notes

- German-language content only
- Product URLs contain `/p/` in the path
- Placeholder and data:image sources are filtered from the image gallery