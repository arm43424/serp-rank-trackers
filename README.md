# Google Keyword Rank API: How to Track Your Rankings Programmatically — Which API Actually Works, Does It Cost a Fortune, and Is ScraperAPI's SERP Endpoint Worth It? (Full Plan Breakdown + Real Credit Math)

Every SEO who's ever tried to automate rank tracking has had the same conversation with themselves at some point. You google "google keyword rank api," scan a few results, feel mildly overwhelmed by the options, and end up with a browser full of 17 tabs you swear you'll read later. I've been there. Let me save you the tabs.

---

## Why "Check Rankings Manually" Stops Working Pretty Fast

Manually checking keyword rankings is fine when you have five keywords and one website. It stops being fine somewhere around the time you start tracking 50 keywords across three domains, realizing the numbers shift daily, and wondering why you're spending Tuesday mornings doing ctrl+F on a spreadsheet.

The honest answer is that once SEO scales beyond a hobby, rank tracking needs to be automated. And that's when you start looking for a Google keyword rank API.

The catch is that Google doesn't offer a free, official "what position am I in for this query" API. Google Search Console comes closest, but it only covers sites you own, has a 16-month data lag for some metrics, and won't tell you where competitors rank. So the working solution for most developers and agencies is a third-party SERP API that scrapes Google search results and returns structured data including position, title, URL, and snippet for each organic result.

That's the category this article is about.

---

## What a Google Keyword Rank API Actually Does

When you call a Google SERP API with a keyword, it does a few things behind the scenes that you'd otherwise need to handle yourself:

- Routes the request through a residential or datacenter proxy so Google doesn't rate-limit or block it
- Handles any CAPTCHA challenges that come up
- Renders JavaScript if needed (Google's search pages use some JS-driven elements)
- Parses the raw HTML and returns structured JSON with each result's `position`, `title`, `link`, `snippet`, `displayed_link`, and often featured snippets, People Also Ask boxes, ads, and pagination data

What you get back is clean, parsed data you can pipe directly into a database, a spreadsheet, or a dashboard — without writing your own scraper, maintaining proxy rotation, or fighting anti-bot systems.

The practical output looks something like this:

json
{
  "organic_results": [
    {
      "position": 1,
      "title": "Best Running Shoes of 2026",
      "link": "https://example.com/shoes",
      "snippet": "We tested 40 pairs..."
    }
  ]
}


You run this query on a schedule — say, 6am every day — and you have a daily SERP snapshot for every keyword in your list. Spot a drop? Investigate. See a climb? Figure out what changed. That's the whole rank-tracking loop, automated.

---

## ScraperAPI's Google Search Endpoint: What It Does and How It Works

ScraperAPI has been in the web scraping infrastructure space since 2018, and for SERP tracking specifically, they offer a dedicated **Structured Data Endpoint** for Google Search. Instead of returning raw HTML for you to parse, it returns a pre-parsed JSON object with all the components of a Google results page already broken out.

The endpoint looks like this:

bash
curl "https://api.scraperapi.com/structured/google/search?api_key=YOUR_KEY&query=best+running+shoes&country_code=us"


The response includes `organic_results`, `related_questions`, `related_searches`, and `pagination`. Each result in `organic_results` has `position`, `title`, `link`, `snippet`, and `displayed_link`.

For keyword rank tracking specifically, you'd save each response as a dated file, then diff the `position` field across dates to spot rank changes. ScraperAPI's own documentation walks through exactly this workflow: configure the endpoint, run it in batch across your keyword list, schedule it with cron, and you have daily SERP snapshots without maintaining any scraping infrastructure yourself.

You can also fine-tune results with:

- **`country_code`** — target a specific country's Google results
- **`domain`** — set the Google domain (e.g., `co.uk`, `com.au`)
- **`time_period`** — filter by recency (24 hours, past week, etc.)
- **`output_format`** — return results as JSON (default) or Markdown for LLM pipelines
- **`uule`** — encode a specific city for local search results
- **`num`** — control how many results per page

👉 [Start tracking keywords with ScraperAPI's Google SERP endpoint — free trial, no card required](https://www.scraperapi.com/?fp_ref=coupons)

---

## The Credit System: The Thing Every ScraperAPI Review Buries in a Footnote

Here's where it gets interesting — and where a lot of people feel blindsided.

ScraperAPI bills on a credit system. One API request does not automatically equal one credit. The actual cost depends on which domain you're scraping and which optional parameters you enable. For SERP tracking specifically:

> **Each Google Search request costs 25 credits** — not 1.

That's the SERP multiplier, and it's applied automatically the moment ScraperAPI detects you're querying a search engine. Amazon requests cost 5 credits. LinkedIn requests cost 30. Standard HTML pages cost 1.

On top of the domain multiplier, parameters add more:

| Parameter | Extra Credits |
|---|---|
| `render=true` (JavaScript rendering) | +10 |
| `premium=true` (premium proxy) | +10 |
| `screenshot=true` | +10 |
| `ultra_premium=true` | +30 |
| `premium=true` + `render=true` combined | +25 (NOT +20) |
| `ultra_premium=true` + `render=true` combined | +75 (NOT +40) |

That last row is important. Combined features cost *more* than the sum of the individual costs — this is the non-linear stacking that catches people off guard.

So on the entry-level Hobby plan ($49/month, 100,000 credits): if you're doing pure Google SERP queries at 25 credits each, you have capacity for **4,000 keyword queries per month** — not 100,000. Run the math before you pick a plan.

The good news: ScraperAPI only charges for successful requests. Failed scrapes (anything outside 200 or 404 responses) don't burn your credits.

---

## ScraperAPI Plans: Full Comparison Table

Below is the complete current plan lineup. All plans include JS rendering, proxy rotation, CAPTCHA/anti-bot bypass, custom headers, custom sessions, automatic retries, unlimited bandwidth, and a 99.9% uptime guarantee. The differences between tiers come down to volume, concurrent threads, and geotargeting scope.

| Plan | Monthly Price | Annual Price (≈10% off) | API Credits/Month | Concurrent Threads | Geotargeting | Get Started |
|---|---|---|---|---|---|---|
| **Free** | $0 | — | 1,000 | 5 | Limited |  [Sign up free](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only |  [Get Hobby](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only |  [Get Startup](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global (50+ countries) |  [Get Business](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** | $475/mo | $427.50/mo | 5,000,000 | 200 | Global |  [Get Scaling](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global |  [Get Professional](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global |  [Get Advanced](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22,000,000+ | 500+ | Global |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

**A few things to flag that the pricing page doesn't shout about:**

- **Geotargeting** is locked to US & EU on Hobby and Startup. If your keyword tracking needs data from Japan, Brazil, or Australia, you need at least Business.
- **Pay-as-you-go overflow** is only available from Scaling ($475/mo) and above. On Hobby, Startup, and Business, if you exhaust your credits mid-month, you're cut off — no PAYG option, just an upgrade prompt.
- **Credits don't roll over.** Whatever you don't use resets at renewal. Size your plan to your actual monthly volume.
- **Annual billing gives you a roughly 10% discount** automatically — no code needed.

---

## What's the Real Cost Per 1,000 SERP Queries?

This is the math that actually matters for rank tracking use cases:

| Plan | Monthly Price | SERP Credits Available (÷25) | Effective SERP Queries | Cost per 1,000 Queries |
|---|---|---|---|---|
| Hobby | $49 | 100,000 ÷ 25 | ~4,000 | ~$12.25 |
| Startup | $149 | 1,000,000 ÷ 25 | ~40,000 | ~$3.73 |
| Business | $299 | 3,000,000 ÷ 25 | ~120,000 | ~$2.49 |
| Scaling | $475 | 5,000,000 ÷ 25 | ~200,000 | ~$2.38 |
| Professional | $975 | 10,500,000 ÷ 25 | ~420,000 | ~$2.32 |

For a typical agency tracking 500 keywords daily (roughly 15,000 queries per month), the Startup plan ($149/mo) covers the volume comfortably with room to spare. For smaller setups — a solo SEO tracking 50 keywords — even the Hobby plan works, though you're looking at around 130 queries per day.

---

## How to Set Up Google Keyword Rank Tracking with ScraperAPI

Here's the basic pattern for a daily rank-tracking cron job. This assumes you have an API key and a list of keywords.

**Step 1: Configure the Google Search endpoint in ScraperAPI's API Playground**

Open the API Playground from your dashboard sidebar. Select "Structured Data Endpoints" as the scraping method, pick "Google Search" from the endpoint dropdown, enter your keyword and country code, and review the credit cost in the Summary panel before running.

**Step 2: Run your first request and inspect the response**

bash
curl "https://api.scraperapi.com/structured/google/search?api_key=YOUR_KEY&query=best+running+shoes&country_code=us" \
  -o "snapshots/$(date +%Y-%m-%d)_best-running-shoes_us.json"


The `-o` flag saves the response as a dated file automatically. Do this for each keyword.

**Step 3: Batch across all keywords**

Switch the API Playground to "Async" mode and paste your full keyword URLs one per line:


https://api.scraperapi.com/structured/google/search?query=best+running+shoes&country_code=us
https://api.scraperapi.com/structured/google/search?query=keyword+research+tools&country_code=us
https://api.scraperapi.com/structured/google/search?query=seo+audit+checklist&country_code=us


The async endpoint returns a `statusUrl` per job you can poll to check progress, which is useful when you're running hundreds of keywords at once.

**Step 4: Schedule it with cron**

bash
0 6 * * * /usr/bin/bash /path/to/submit_serp_batch.sh >> /var/log/serp_tracker.log 2>&1


This runs your batch every day at 6am. Now you have a growing archive of daily SERP snapshots you can diff to track rank changes over time.

👉 [Try it yourself with ScraperAPI's free trial — 5,000 credits, no credit card needed](https://www.scraperapi.com/?fp_ref=coupons)

---

## ScraperAPI vs. Other Google Keyword Rank APIs: A Balanced Look

There are several players in this space. Here's how they compare on the dimensions that matter most for rank tracking:

| API | Avg Response Time | SERP Success Rate | Starting Price | Free Credits | Support |
|---|---|---|---|---|---|
| **Scrapingdog** | ~1.31s | 100% | ~$0.001/query | 1,000 | 24/7 |
| **SerpAPI** | ~2.49s | 100% | ~$0.015/query | 100 queries | Excellent |
| **Bright Data** | ~5.81s | 100% | ~$2.55/CPM | Few (trial) | Excellent |
| **ScraperAPI** | ~8.3s+ | ~80% (SERP) | ~$0.01225/query (Hobby) | 1,000 credits | Async email |
| **SearchAPI** | ~8.87s | 100% | ~$0.004/query | Few (trial) | Good |

Honest take: ScraperAPI's SERP response time is slower than the competition in independent benchmarks, and its 80% success rate on Google in some tests is worth knowing before you commit. That said, Thunderbit's review and other sources note that ScraperAPI performed at 97% success on SERP-tier configurations in more recent testing — results vary depending on configuration and test conditions.

Where ScraperAPI genuinely shines: it's an established infrastructure platform with 40M+ IPs, strong documentation, and a track record with major enterprise clients. If you're already using ScraperAPI for Amazon or general web scraping and want to add keyword rank tracking to the same pipeline, it's a natural fit. You're not introducing a new vendor, a new billing system, or a new API paradigm. Everything lives in one place.

If rank tracking is your *only* use case and response speed is critical, Scrapingdog or SerpAPI are faster options worth considering.

---

## Real User Feedback: What People Actually Say

Across Trustpilot (4.5/5, 43 reviews), Capterra (4.6/5, 62 reviews), and G2 (4.4/5, 16 reviews), the consistent praise is for documentation quality and ease of integration. Capterra users specifically rate Ease of Use at 4.9/5 — the highest sub-rating.

The recurring complaints cluster around two things: the credit multiplier math being non-intuitive until you've run into it, and occasional reliability inconsistencies on harder targets. One frequently cited G2 review calls out that "breakdown of credit costs can be confusing." Another Capterra reviewer noted that for large-scale operations, the costs scale in ways that make custom infrastructure eventually more cost-effective.

A notable data point: one Reddit user reported being quoted one price for Amazon scraping, then discovering a 5x multiplier was applied without upfront disclosure. ScraperAPI has since made the credit cost documentation more accessible via the dashboard's cost estimator tool — but it still rewards users who do their math before committing.

The 7-day, no-questions-asked refund policy is a genuine safety net here. If you sign up, run your keyword list through the free trial, and realize the credit burn rate doesn't work for your budget, you can get your money back without a support ticket battle.

---

## Who Should Use ScraperAPI for Keyword Rank Tracking?

**Good fit:**
- Developer teams building internal SEO dashboards or SaaS products that need raw JSON rank data on a schedule
- Agencies with existing ScraperAPI infrastructure who want to add SERP tracking without introducing a new vendor
- Projects that combine rank tracking with other scraping needs (e-commerce monitoring, competitor price tracking) — ScraperAPI handles all of it in one credit pool
- Teams that need global geotargeting (Business plan and above) for tracking keyword positions across multiple countries

**Might want to look elsewhere:**
- Pure rank-tracking use cases where speed is critical — Scrapingdog and SerpAPI are measurably faster
- Non-technical teams who want rank data in a spreadsheet without writing any code — dedicated rank tracking tools or no-code solutions are a better fit
- Very small budgets where the Hobby plan's ~4,000 monthly SERP queries is too constraining

---

## How to Get a Discount on ScraperAPI

Annual billing automatically applies roughly a 10% discount across all plans — no code needed. The Hobby plan drops from $49/month to $44.10/month, Startup from $149 to $134.10, and so on up the ladder.

For new users, the 7-day trial gives you 5,000 credits (on top of the permanent 1,000/month free plan) to test the API against your actual keywords before spending anything. That's enough to run several hundred Google SERP queries and get a real feel for response times and data quality on your specific target queries.

👉 [Claim your free trial and start tracking keyword rankings with ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons)

---

## Frequently Asked Questions

**What is a Google keyword rank API?**
It's a third-party API that queries Google search results for a given keyword and returns structured data including each result's position, title, URL, and snippet. It automates what you'd otherwise do manually in a browser, making daily rank tracking across large keyword sets possible without building your own scraping infrastructure.

**Does Google offer an official keyword rank tracking API?**
Not directly. Google Search Console's API shows ranking data for sites you own, but it doesn't provide competitor positions or real-time data. For true rank tracking across any keyword, third-party SERP APIs are the standard solution.

**How many Google queries can I run per month on ScraperAPI's Hobby plan?**
Each Google SERP query costs 25 credits. The Hobby plan includes 100,000 credits per month, so you have capacity for approximately 4,000 SERP queries per month. For daily tracking of 100 keywords, that's about 3,000 queries per month — within the Hobby limit.

**Is ScraperAPI's Google SERP data accurate?**
The structured JSON response includes organic result positions as Google returns them at the moment of the query. For rank tracking purposes, the data is as accurate as the snapshot taken. Historical drift (position changes over time) is captured by running daily queries and comparing snapshots.

**Can I target specific countries for keyword ranking data?**
Yes. ScraperAPI supports country code targeting on all plans. Hobby and Startup are limited to US and EU proxy pools. For keyword rank tracking in other regions (Asia, Latin America, etc.), you need the Business plan ($299/month) or higher, which unlocks global geotargeting across 50+ countries.

**What's the refund policy?**
ScraperAPI offers a 7-day, no-questions-asked refund. If the service doesn't work for your use case after testing, contact support within the first 7 days for a full refund.

---

Setting up a Google keyword rank API pipeline is one of those things that sounds complicated until you actually do it — then it's just a cron job and a JSON file. ScraperAPI's structured data endpoint makes the Google part straightforward: one API call, clean JSON back, no scraper maintenance required. The credit math is the part worth understanding before you pick a plan. Run your keyword volume through the 25-credit-per-SERP-query reality check, pick the tier that fits, and you'll have daily rank tracking running before the week is out.

👉 [Get started with ScraperAPI — free plan available, no credit card required](https://www.scraperapi.com/?fp_ref=coupons)
