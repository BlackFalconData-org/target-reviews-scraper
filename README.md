# Target Reviews & Ratings Scraper

Extract structured data from [Target.com](https://Target.com) — Target.com product reviews and ratings by URL or TCIN. Every row carries the review text, star rating and verified-purchase flag alongside the product's full rating distribution, and products rated without any written review are still returned.

**[Target Reviews & Ratings Scraper on Apify →](https://apify.com/blackfalcondata/target-reviews-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 50.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from Target.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from Target.com.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "products": [
    "https://www.target.com/p/apple-airpods-pro-3/-/A-85978609"
  ],
  "maxResults": 25,
  "includeDetails": true,
  "onlyVerified": false,
  "onlyWithPhotos": false,
  "compact": false,
  "excludeEmptyFields": false,
  "descriptionFormat": "all",
  "incrementalMode": false,
  "emitUnchanged": false,
  "emitExpired": false
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `products` | array | — | Target.com product URLs (e.g. https://www.target.com/p/apple-airpods-pro-3/-/A-85978609) or bare TCINs (85978609). One entry per product; reviews from all products are merged and deduped. |
| `maxResults` | integer | `100` | Maximum total reviews across all products (0 = as many as Target serves). Target paginates at most 2,550 reviews per product. |
| `onlyVerified` | boolean | `false` | Only reviews Target marks as a verified purchase. |
| `onlyWithPhotos` | boolean | `false` | Only reviews that include customer photos. |
| `minRating` | integer | — | Drop reviews below this rating (1–5). Leave empty for all ratings. Ratings-only records (products with stars but no written review) are always kept. |
| `includeDetails` | boolean | `true` | Add the product title, brand, image and category to every review. Costs one extra request per product, not per review. |
| `descriptionMaxLength` | integer | `0` | Truncate the review body to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Which representations of the review body to emit. `all` keeps text + descriptionText + descriptionHtml + descriptionMarkdown. `text` / `html` / `markdown` keep only one variant. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields from each output record. Off by default to preserve dataset schema compatibility; turn on to slim output for LLM / agent consumption. |
| `incrementalMode` | boolean | `false` | Compare against the previous run and emit only new or changed reviews. Leave State Key empty and each product set is tracked separately. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked product set. Leave empty to auto-generate from the product list. |
| `emitUnchanged` | boolean | `false` | Also emit reviews that have not changed since the last run (incrementalMode only). |
| `emitExpired` | boolean | `false` | Also emit reviews that have disappeared since the last run — deleted or moderated away (incrementalMode only). Suppressed automatically when a filter or Target's own pagination window means the run did not see every review of a product. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of reviews included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED reviews. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 69-field schema. Missing values are `null` — never omitted.

- `tcin`
- `product_id`
- `product_url`
- `portalUrl`
- `product_title`
- `product_brand`
- `product_image_url`
- `product_category`
- `position`
- `page`
- `total_reviews_available`
- `total_pages_available`
- `review_id`
- `external_review_id`
- `channel`
- `rating`
- `rating_range`
- `title`
- `text`
- `is_recommended`
- `is_verified`
- `is_ratings_only`
- `is_syndicated`
- `is_incentivized`
- `status`
- `source_client`
- `badges`
- `badges_order`
- `tags`
- `entities`
- `reviewer_attributes`
- `client_response_count`
- `client_responses`
- `secondary_ratings`
- `secondary_ratings_order`
- `photo_urls`
- `video_urls`
- `author_nickname`
- `author_external_id`
- `feedback_helpful`
- `feedback_unhelpful`
- `feedback_inappropriate`
- `submitted_at`
- `modified_at`
- `statistics_average_rating`
- `statistics_rating_count`
- `statistics_review_count`
- `statistics_rating_distribution`
- `statistics_positive_percentage`
- `statistics_recommended_count`
- `statistics_not_recommended_count`
- `statistics_recommended_percentage`
- `statistics_reviews_with_images_count`
- `statistics_reviews_with_videos_count`
- `statistics_question_count`
- `statistics_secondary_averages`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `extractedUrls`
- `scraped_at`
- `listingId`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "tcin": "91122045",
  "product_id": "91122045",
  "product_url": "https://www.target.com/p/apple-macbook-neo-a18-pro-2026-laptop/-/A-95288385",
  "portalUrl": "https://www.target.com/p/apple-macbook-neo-a18-pro-2026-laptop/-/A-95288385",
  "product_title": "Apple MacBook Neo (A18 Pro, 2026) Laptop",
  "product_brand": "Apple",
  "product_image_url": "https://target.scene7.com/is/image/Target/GUEST_b9b8e7c7-e6c1-4d99-b5bc-fb167801174a",
  "product_category": "Traditional Laptops",
  "position": 1,
  "page": 1,
  "total_reviews_available": 114,
  "total_pages_available": 3
}
```

*Truncated — full records contain 69 fields. See Output fields for the complete schema.*

**[Try Target Reviews & Ratings Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/target-reviews-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Result | $0.0005 |

See the [actor on Apify](https://apify.com/blackfalcondata/target-reviews-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape Target.com?**
Use this actor on Apify to extract structured data from Target.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get Target.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape Target.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check Target.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Target Reviews & Ratings Scraper](https://apify.com/blackfalcondata/target-reviews-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 08*
