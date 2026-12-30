<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=micromania-scraper"><img src="images/banner.png" alt="Micromania Scraper API by Piloterr – scrape Micromania data as JSON" width="100%"></a>
</p>

# Micromania Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Micromania Scraper API** lets you extract public data from Micromania as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Micromania Product API** — Micromania product API: read one Micromania product page from its URL or product id, with price, brand, EAN, platform and stock.
- **Micromania Search API** — Micromania search API: search micromania.fr by keyword or search URL, with product id, name, brand, EAN, price and stock for each result.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Micromania Product API](#micromania-product-api) | `/v2/micromania/product` | 100 | Micromania product API |
| [Micromania Search API](#micromania-search-api) | `/v2/micromania/search` | 200 | Micromania search API |

## Table of contents

- [How it works](#how-it-works)
- [Micromania Product API](#micromania-product-api)
- [Micromania Search API](#micromania-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Micromania Product API

Micromania product API: read one Micromania product page from its URL or product id, with price, brand, EAN, platform and stock.

`GET | POST https://api.piloterr.com/v2/micromania/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Micromania product URL or product id. A keyword or a search URL returns 400. |
| `return_page_source` | boolean | — | When true, returns the page HTML instead of the parsed JSON. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/micromania/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "162114",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MicromaniaProduct = {
  ean?: string;
  url?: string;
  name?: string;
  brand?: string;
  price?: number;
  images?: string[];
  currency?: string;
  in_stock?: boolean;
  platform?: string;
  condition?: string;
  categories?: string[];
  product_id?: string;
  description?: string;
  release_date?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "162114",
});

const response = await fetch(`https://api.piloterr.com/v2/micromania/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MicromaniaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/micromania/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "162114"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "ean": "0045496315481",
  "url": "https://www.micromania.fr/on/demandware.store/Sites-Micromania-Site/fr_FR/Product-Show?pid=162114",
  "name": "The Legend Of Zelda : Ocarina Of Time SWITCH 2",
  "brand": "NINTENDO",
  "price": 69.99,
  "images": [
    "https://www.micromania.fr/dw/image/v2/BCRB_PRD/on/demandware.static/-/Sites-masterCatalog_Micromania/default/dwcc51570b/images/high-res/5…"
  ],
  "currency": "EUR",
  "in_stock": true,
  "platform": "SWITCH 2",
  "condition": "neuf",
  "categories": [
    "Jeux Vidéo",
    "Switch 2"
  ],
  "product_id": "162114",
  "description": "L'aventure The Legend of Zelda : Ocarina of Time renaît le 5 novembre dans une version sublimée, recréée pour Nintendo Switch 2.",
  "release_date": "5 nov. 2026",
  "price_display": "69,99 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `ean` | string | EAN barcode, leading zeros kept. |
| `url` | string | Address of the page that was read. |
| `name` | string | Product name. |
| `brand` | string | Brand shown on the page. |
| `price` | number | Price in euros. |
| `images` | string[] | Product image URLs, up to 8. |
| `currency` | string | EUR, present with a price. |
| `in_stock` | boolean | False when out of stock or open for pre-order only. |
| `platform` | string | Gaming platform. |
| `condition` | string | neuf, reconditionné or occasion. |
| `categories` | string[] | Breadcrumb categories. |
| `product_id` | string | Micromania product id. |
| `description` | string | Product description text. |
| `release_date` | string | Release date as printed on the page, in French. |
| `price_display` | string | Price as shown on the page. |

## Micromania Search API

Micromania search API: search micromania.fr by keyword or search URL, with product id, name, brand, EAN, price and stock for each result.

`GET | POST https://api.piloterr.com/v2/micromania/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a Micromania search URL. A product URL returns 400. |
| `page` | number | — | Result page number, from 1. Default is 1. |
| `return_page_source` | boolean | — | When true, returns the page HTML instead of the parsed JSON. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/micromania/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "zelda",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MicromaniaSearch = {
  results?: {
    ean?: string;
    url?: string;
    name?: string;
    badge?: string;
    brand?: string;
    image?: string;
    price?: number;
    currency?: string;
    in_stock?: boolean;
    position?: number;
    condition?: string;
    product_id?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "zelda",
});

const response = await fetch(`https://api.piloterr.com/v2/micromania/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MicromaniaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/micromania/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "zelda"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "ean": "0045496337292",
      "url": "https://www.micromania.fr/p/console-nintendo-switch-2-edition-limitee-40eme-anniversaire-the-legend-of-zelda-164787.html",
      "name": "Console Nintendo Switch 2 Edition Limitée - 40ème Anniversaire The Legend Of Zelda",
      "badge": "Nouveauté",
      "brand": "NINTENDO",
      "image": "https://www.micromania.fr/dw/image/v2/BCRB_PRD/on/demandware.static/-/Sites-masterCatalog_Micromania/default/dw6d0925d3/images/high-res/1…",
      "price": 509.99,
      "currency": "EUR",
      "in_stock": false,
      "position": 1,
      "condition": "neuf",
      "product_id": "164787",
      "price_display": "509,99 €"
    }
  ],
  "pagination": {
    "next": "https://www.micromania.fr/on/demandware.store/Sites-Micromania-Site/fr_FR/Search-Show?q=zelda&page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 4,
    "total_results": 69
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Product cards: position, product_id, name, brand, ean, url, image, price, price_display, currency, in_stock, condition, badge, release_date. |
| `results[].ean` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].badge` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].currency` | string |  |
| `results[].in_stock` | boolean |  |
| `results[].position` | integer |  |
| `results[].condition` | string |  |
| `results[].product_id` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages and next page URL. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Micromania plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Micromania?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/micromania/product` **100**, `/v2/micromania/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper) for plans.

### What data does the Micromania API return?

Each endpoint returns structured JSON: **Micromania Product** — `ean`, `url`, `name`, `brand`, `price`, `images`; **Micromania Search** — `results[]`, `results[].ean`, `results[].url`, `results[].name`, `results[].badge`, `results[].brand`.

### How do I paginate Micromania results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=micromania-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=micromania-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=micromania-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Micromania is a trademark of its respective owner. This repository is not affiliated with or endorsed by Micromania. Examples are released under the MIT license.</sub>
