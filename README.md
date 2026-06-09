[Cex Product Scraper Uk Webuy Com](https://apify.com/sync-network/cex-product-scraper-uk-webuy-com?fpr=data)

# CeX Product Scraper - United Kingdom (uk.webuy.com)

Extract product data from CeX United Kingdom including prices, trade-in values, stock levels, ratings, and images.

## Why Use This Scraper?

Save time and get accurate product data from CeX United Kingdom in minutes. Perfect for:

- **Price Comparison** - Track selling prices and trade-in values across products
- **Market Research** - Analyze product availability and pricing trends
- **Inventory Tracking** - Monitor stock levels for products you're interested in
- **Value Assessment** - Compare trade-in vs selling prices to find opportunities

## Features

- **Fast API-based scraping** - Reliable and efficient data extraction
- **Flexible Search** - Enter keywords, URLs, or comma-separated lists
- **Price Filtering** - Set min/max price ranges to target specific products
- **Rich Data Output** - Get titles, prices, trade-in values, stock, images, and more
- **Configurable** - Choose which data fields you need

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `search_input` | string | Yes | Keywords, URLs, or comma-separated list (e.g., "iphone" or "iphone, ps5") |
| `max_items` | integer | Yes | Max items per keyword (1-50) |
| `min_price` | integer | No | Minimum price filter |
| `max_price` | integer | No | Maximum price filter |
| `include_images` | boolean | No | Include product images (default: true) |
| `include_trade_values` | boolean | No | Include trade-in cash/voucher values (default: true) |
| `include_stock_status` | boolean | No | Include stock status (default: true) |
| `throttle` | integer | No | Delay between API requests in seconds (default: 1) |
| `retry_failed` | boolean | No | Retry failed API calls (default: true) |

## Output

Each item includes:

- `title` - Product name
- `price` - Selling price with currency symbol
- `sellPrice` - Numeric selling price
- `trade_in_cash` - Trade-in cash value
- `trade_in_voucher` - Trade-in voucher value
- `stock_status` - In Stock / Out of Stock
- `stock_quantity` - Available quantity
- `grade` - Product grade (A, B, C, etc.)
- `category` - Product category
- `manufacturer` - Manufacturer name
- `image` - Main product image URL
- `productUrl` - Link to product page
- `rating` - Customer rating
- `capacity` - Capacity (if applicable)
- `network` - Network (if applicable)
- `condition` - New / Refurbished/Used
- `scrapedAt` - Timestamp

## Example Input

```
{
  "search_input": "iphone",
  "max_items": 5,
  "include_trade_values": true,
  "include_images": true,
  "include_stock_status": true
}
```

## Example Output

```
[
  {
    "title": "Apple iPhone 15 Pro 128GB Natural Titanium",
    "price": "£899.00",
    "sellPrice": 899,
    "trade_in_cash": "£520.00",
    "trade_in_voucher": "£650.00",
    "stock_status": "In Stock",
    "stock_quantity": 12,
    "grade": "A",
    "category": "Mobile Phones",
    "manufacturer": "Apple",
    "image": "https://uk.webuy.com/product-images/iphone-15-pro.jpg",
    "productUrl": "https://uk.webuy.com/mobile-phones/apple/iphone-15-pro-128gb-natural-titanium",
    "rating": 4.5,
    "condition": "Refurbished/Used",
    "scrapedAt": "2026-03-28T10:00:00.000Z"
  }
]
```

## Tips

- Start with `max_items: 2-5` for testing
- Use comma-separated keywords for bulk searches: "iphone, ipad, macbook"
- Set `throttle: 0` for maximum speed, or `throttle: 1-3` to be more conservative
- Disable optional fields for faster results if you don't need them

## Related CEX Scrapers

Explore CEX product scrapers for different regions:

- 🇦🇺 **Australia** - [Cex Product Scraper (au.webuy.com)](https://apify.com/sync-network/cex-product-scraper-australia-au-webuy-com) - AUD prices
- 🇮🇨 **Canary Islands** - [Cex Product Scraper (ic.webuy.com)](https://apify.com/sync-network/cex-product-scraper-canary-islands-ic-webuy-com) - EUR prices
- 🇮🇳 **India** - [Cex Product Scraper (in.webuy.com)](https://apify.com/sync-network/cex-product-scraper-india-in-webuy-com) - INR prices
- 🇮🇪 **Ireland** - [Cex Product Scraper (ie.webuy.com)](https://apify.com/sync-network/cex-product-scraper-ireland-ie-webuy-com) - EUR prices
- 🇮🇹 **Italy** - [Cex Product Scraper (it.webuy.com)](https://apify.com/sync-network/cex-product-scraper-italy-it-webuy-com) - EUR prices
- 🇲🇾 **Malaysia** - [Cex Product Scraper (my.webuy.com)](https://apify.com/sync-network/cex-product-scraper-malaysia-my-webuy-com) - MYR prices
- 🇲🇽 **Mexico** - [Cex Product Scraper (mx.webuy.com)](https://apify.com/sync-network/cex-product-scraper-mexico-mx-webuy-com) - MXN prices
- 🇵🇱 **Poland** - [Cex Product Scraper (pl.webuy.com)](https://apify.com/sync-network/cex-product-scraper-poland-pl-webuy-com) - PLN prices
- 🇵🇹 **Portugal** - [Cex Product Scraper (pt.webuy.com)](https://apify.com/sync-network/cex-product-scraper-portugal-pt-webuy-com) - EUR prices
- 🇪🇸 **Spain** - [Cex Product Scraper (es.webuy.com)](https://apify.com/sync-network/cex-product-scraper-spain-es-webuy-com) - EUR prices
- 🇬🇧 **United Kingdom** - [Cex Product Scraper (uk.webuy.com)](https://apify.com/sync-network/cex-product-scraper-uk-webuy-com) - GBP prices