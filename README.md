# CA State Bar Scraper API

Scrape CA State Bar with a JSON API. This repo has working Python examples for DataGuru's CA State Bar scraper API: California Attorneys.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.001 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## CA State Bar APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [California Attorneys](#california-attorneys) | Search licensed attorneys of the State Bar of California by bar number, name, location, practice area or law school. Returns license status, admission date, contact details, practice areas, languages, certified specialties and disciplinary history. | $0.001 | [https://dataguru.cc/apis/california-attorneys/](https://dataguru.cc/apis/california-attorneys/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/california-state-bar-scraper-api.git
cd california-state-bar-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py california-attorneys
```

## Examples

Every example covers all 1 CA State Bar API. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O ca-state-bar.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### California Attorneys

Search licensed attorneys of the State Bar of California by bar number, name, location, practice area or law school. Returns license status, admission date, contact details, practice areas, languages, certified specialties and disciplinary history.

- Endpoint: `GET https://api.dataguru.cc/api/v1/california/attorneys`
- Price: $0.001 per record returned ($1.00 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/california-attorneys/
- Documentation: https://dataguru.cc/documentation/california-attorneys/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `bar_number` | string | no | State Bar number, e.g. 115321. |
| `city` | string | no | City of the registered address, e.g. Los Angeles. |
| `first_name` | string | no | First name or its beginning. |
| `last_name` | string | no | Last name or its beginning, e.g. Smi. |
| `law_school` | string | no | Part of the law school name, e.g. Stanford. |
| `page` | integer | no | Page number (default 1). |
| `page_size` | integer | no | Results per page, 1-100 (default 20). |
| `practice_area` | string | no | Exact practice area as listed by the State Bar, e.g. Immigration. |
| `q` | string | no | Free-text search across name, firm, city, practice areas, law school and bar number. |
| `state` | string | no | Two-letter state of the registered address, e.g. CA. |
| `zip` | string | no | ZIP code or its beginning, e.g. 900. |

**Response fields:** See the schema below.

```bash
curl "https://api.dataguru.cc/api/v1/california/attorneys?last_name=Smith&city=San+Francisco&page_size=5" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY"
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "results": [
    {
      "name": {
        "suffix": "Jr",
        "full_name": "R. Edward Pfiester Jr",
        "last_name": "Pfiester",
        "first_name": "R.",
        "middle_name": "Edward"
      },
      "contact": {
        "fax": "+1 555-0100",
        "email": "name@example.com",
        "phone": "+1 555-0100",
        "address": {
          "zip": "90039-3707",
          "city": "Los Angeles",
          "full": "R Edward Pfiester Jr A Law Corporation, 2000 Riverside Dr, Los Angeles, CA 90039-3707",
          "state": "CA",
          "country": "US",
          "country_code": "US",
          "organization": "R Edward Pfiester Jr A Law Corporation",
          "street_lines": [
            "2000 Riverside Dr"
          ]
        },
        "website": "www.pfiesterlaw.com"
      },
      "license": {
        "status": "Active",
        "status_note": null,
        "admission_date": "1973-01-02",
        "secondary_status": null
      },
      "languages": {
        "by_staff": [
          "Spanish"
        ],
        "by_attorney": [
          "Spanish"
        ]
      },
      "bar_number": "55010",
      "cla_member": true,
      "law_school": {
        "name": "Univ of Texas SOL",
        "location": "Austin TX"
      },
      "profile_url": "https://apps.calbar.ca.gov/attorney/Licensee/Detail/55010",
      "cla_sections": [
        "Litigation"
      ],
      "consumer_alert": null,
      "practice_areas": [
        "Personal Injury"
      ],
      "search_listing": {
        "city": "Los Angeles",
        "listed_name": "Pfiester Jr, R. Edward",
        "admission_month": "January 1973"
      },
      "license_history": [],
      "state_bar_court_cases": [],
      "certified_legal_specialties": []
    },
    {
      "name": {
        "suffix": "Jr",
        "full_name": "Charles Edward Slyngstad Jr",
        "last_name": "Slyngstad",
        "first_name": "Charles",
        "middle_name": "Edward"
      },
      "contact": {
        "fax": "+1 555-0100",
        "email": "name@example.com",
        "phone": "+1 555-0100",
        "address": {
          "zip": "90071-2942",
          "city": "Los Angeles",
          "full": "Burke, Williams & Sorensen, LLP, 444 S Flower St Ste 4000, Los Angeles, CA 90071-2942",
          "state": "CA",
          "country": "US",
          "country_code": "US",
          "organization": "Burke",
          "street_lines": [
            "Williams & Sorensen",
            "LLP",
            "444 S Flower St Ste 4000"
          ]
        },
        "website": "www.bwslaw.com"
      },
      "license": {
        "status": "Active",
        "status_note": null,
        "admission_date": "1979-11-29",
        "secondary_status": null
      },
      "languages": {
        "by_staff": [
          "Spanish"
        ],
        "by_attorney": []
      },
      "bar_number": "89103",
      "cla_member": true,
      "law_school": {
        "name": "UC Hastings COL",
        "location": "San Francisco CA"
      },
      "profile_url": "https://apps.calbar.ca.gov/attorney/Licensee/Detail/89103",
      "cla_sections": [
        "Labor & Employment",
        "Litigation",
        "Privacy Law"
      ],
      "consumer_alert": null,
      "practice_areas": [
        "Appellate Practice",
        "Business Law",
        "Commercial Law",
        "Elder Law",
        "Government"
      ],
      "search_listing": {
        "city": "Los Angeles",
        "listed_name": "Slyngstad Jr, Charles Edward",
        "admission_month": "November 1979"
      },
      "license_history": [],
      "state_bar_court_cases": [],
      "certified_legal_specialties": [
        {
          "specialty": "Legal Malpractice Law",
          "certified_by": "State Bar of California"
        }
      ]
    }
  ],
  "count": 194517,
  "page": 1,
  "page_size": 2,
  "total_pages": 97259,
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "California Attorneys",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [GitHub](https://github.com/dataguru-cc/github-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
