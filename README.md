[Boattrader Scraper](https://apify.com/parseforge/boattrader-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# 🚢 BoatTrader Boat Listings Scraper

> 🚀 Collect boat listings with prices, specs, engine details, seller info, and images from the largest online boat marketplace. Filter by make, type, condition, price range, length, and location.

> 🕒 **Last updated:** 2026-04-21

Whether you are a boat dealer tracking competitor pricing, a marine industry analyst building market databases, or a buyer monitoring prices for a specific make and model, this tool makes it easy to collect structured boat listing data from BoatTrader.com.

Get titles, prices, full specifications, engine details, seller information, and complete photo galleries for thousands of boat listings. Filter by make, boat type, condition, price range, length, and location, or paste any BoatTrader search URL to collect exactly the listings you need.

| Target | BoatTrader.com boat listings |
| --- | --- |
| Use Cases | Dealer pricing intelligence, marine market analysis, yacht brokerage, inventory monitoring |

---

## 📋 What it does

- 🚢 Collects boat titles, years, makes, models, and listing prices from thousands of listings
- ⚙️ Extracts full specifications including length, beam, fuel type, hull material, and boat class
- 🔧 Returns engine make, model, type, total horsepower, and engine hours (with detail mode)
- 👤 Captures dealer name, seller type, and location (city, state, ZIP code)
- 📸 Gathers every listing photo when Include Full Details is enabled
- 🔍 Supports flexible search via make, type, condition, price, length filters, or any BoatTrader URL

Each listing includes structured data for easy analysis and comparison. Enable "Include Full Details" to fetch additional specifications, full descriptions, and complete image galleries from each listing's detail page.

💡 **Why it matters**: The marine market has thousands of new and used boats listed every day. Manually browsing and comparing listings is impractical for market analysis. This scraper automates the collection of boat data so you can focus on pricing strategy, market trends, and inventory decisions.

---

## 🎬 Full Demo

🚧 Coming soon

---

## ⚙️ Input

| Field | Type | Description |
| --- | --- | --- |
| Start URL | Text | Paste any BoatTrader search URL directly. Overrides all filter fields below. |
| Max Items | Number | Free users: limited to 10 items. Paid users: up to 1,000,000. |
| Make | Text | Boat manufacturer (e.g., Bayliner, Boston Whaler, Sea Ray) |
| Boat Type | Select | Power, Sail, PWC (Personal Watercraft), or Small Boats |
| Condition | Select | New or Used |
| Min Price / Max Price | Number | Price range filter in USD |
| Min Length / Max Length | Number | Length range filter in feet |
| Location | Text | City or state to search near |
| Include Full Details | Checkbox | Fetch detail pages for specs, description, engine info, and all images |

**Example 1: Used power boats by make**

```
{
  "make": "Bayliner",
  "boatType": "power",
  "condition": "used",
  "maxItems": 50,
  "includeDetails": true
}
```

**Example 2: Sailboats in a price range**

```
{
  "boatType": "sail",
  "minPrice": 50000,
  "maxPrice": 200000,
  "maxItems": 100
}
```

> ⚠️ **Good to Know**: Free users are limited to 10 items per run. Enabling "Include Full Details" adds engine specs, descriptions, and full image galleries but takes longer (about 0.5-1 second per listing). A Start URL overrides all filter fields.

---

## 📊 Output

### 🧾 Schema

| Emoji | Field | Type | Description |
| --- | --- | --- | --- |
| 🖼️ | imageUrl | String | Primary listing photo URL |
| 📋 | title | String | Full boat title (year, make, model) |
| 💰 | price | Number | Listing price in USD |
| 💳 | priceFormatted | String | Formatted price text |
| 💵 | monthlyPayment | String | Estimated monthly payment |
| 🔗 | url | String | Direct link to listing |
| 🆔 | listingId | String | Unique listing identifier |
| 🏭 | make | String | Boat manufacturer |
| 🚢 | model | String | Boat model name |
| 📅 | year | Number | Model year |
| ✅ | condition | String | New or Used |
| ⛵ | boatClass | String | Boat class (Bowrider, Center Console, etc.) |
| 📐 | length | String | Boat length display text |
| 📏 | lengthFt | Number | Boat length in feet (numeric) |
| ⛽ | fuelType | String | Fuel type (gasoline, diesel, etc.) |
| 🔧 | engineMake | String | Engine manufacturer |
| 🔧 | engineModel | String | Engine model name |
| ⚙️ | engineType | String | Engine type (inboard, outboard, etc.) |
| ⚡ | totalPower | String | Total engine horsepower |
| 🕐 | engineHours | Number | Total engine hours |
| 📍 | location | String | Seller city, state, ZIP |
| 🏙️ | city | String | Seller city |
| 🗺️ | state | String | Seller state |
| 📮 | zipCode | String | Seller ZIP code |
| 👤 | sellerName | String | Dealer or private seller name |
| 🏷️ | sellerType | String | Seller type (dealer, private) |
| 📝 | description | String | Full listing description text |
| 📸 | images | Array | All listing photos |
| 📅 | scrapedAt | String | Timestamp when data was collected |
| ⚠️ | error | String | Error message if extraction failed |

 
 
 

---

## ✨ Why choose BoatTrader Scraper

| Feature | Details |
| --- | --- |
| 🚢 Thousands of listings | Access new and used boats across all types and makes |
| 🔍 Flexible filtering | Filter by make, type, condition, price range, length, and location |
| ⚙️ Full engine specs | Engine make, model, horsepower, and hours with detail mode |
| 📸 Complete photo galleries | Collect every listing image when full details are enabled |
| 👤 Seller information | Dealer names, seller types, and full location data |
| ⚡ Two collection modes | Fast basic mode or enriched detail mode with specs and images |
| 📦 Multiple exports | Download as JSON, CSV, or Excel |

> 📊 **Collect hundreds of boat listings per minute in basic mode**

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares

| Feature | BoatTrader Scraper | Other Tools |
| --- | --- | --- |
| Batch collection (up to 1M) | Yes | Limited |
| Make, type, condition, price, length filters | Yes | Partial |
| Full engine specifications | Yes | Rarely |
| Complete image galleries | Yes | No |
| Structured output (JSON, CSV, Excel) | Yes | HTML only |
| Automated scheduling | Yes | No |
| Detail page enrichment | Yes | No |
| Monthly payment data | Yes | No |

---

## 🚀 How to use

1. **Sign up** - [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp)
2. **Find the tool** - Search for "BoatTrader Scraper" in the Apify Store
3. **Configure** - Set your make, type, condition, price, and length filters (or paste a BoatTrader URL)
4. **Run it** - Click "Start" and get structured boat data in seconds
5. **Export data** - Download as JSON, CSV, or Excel

---

## 💼 Business use cases

| 🚢 **Boat Dealers** Monitor competitor inventory and pricing across makes, models, and regions to stay competitive | 📊 **Marine Analysts** Build market databases and generate pricing reports by region, type, or manufacturer |
| --- | --- |
| ⚓ **Yacht Brokers** Find new listings matching client requirements and compare pricing across similar boats | 📈 **Manufacturers** Monitor market positioning and pricing for your models vs competitors across regions |

---

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20BoatTrader%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20BoatTrader%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20BoatTrader%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20BoatTrader%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Automating with code

**Node.js example:**

```
import { ApifyClient } from 'apify-client';
const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });
const run = await client.actor("parseforge/boattrader-scraper").call({
  make: "Bayliner",
  boatType: "power",
  maxItems: 50,
  includeDetails: true
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**Python example:**

```
from apify_client import ApifyClient
client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("parseforge/boattrader-scraper").call(run_input={
    "make": "Bayliner",
    "boatType": "power",
    "maxItems": 50,
    "includeDetails": True
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(items)
```

See the [Apify API docs](https://docs.apify.com/api/v2) for more integration options.

## 🔌 Integrate with your tools

- [Make](https://docs.apify.com/platform/integrations/make) - Automate boat market monitoring workflows
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Get alerts when new boats match your criteria
- [Slack](https://docs.apify.com/platform/integrations/slack) - Get notified in your team channel
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export boat data to spreadsheets
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Data pipeline integration
- [GitHub](https://docs.apify.com/platform/integrations/github) - Version control integration

---

## 🔌 Integrate with any app

BoatTrader Boat Listings Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 🔗 Recommended Actors

| Actor | Description |
| --- | --- |
| [YATCO Yacht Listing Scraper](https://apify.com/parseforge/yatco-scraper) | Collect yacht listing data from YATCO marketplace |
| [Click&Boat Scraper](https://apify.com/parseforge/click-boat-scraper) | Extract boat rental listings from Click&Boat |
| [Fraser Yachts Scraper](https://apify.com/parseforge/fraseryachts-scraper) | Collect luxury yacht listings from Fraser Yachts |
| [duPont Registry Scraper](https://apify.com/parseforge/dupont-registry-scraper) | Collect luxury vehicle and real estate listings |
| [Copart Public Search Scraper](https://apify.com/parseforge/copart-public-search-scraper) | Extract vehicle auction data from Copart |

Browse our complete collection of [data extraction tools](https://apify.com/parseforge) for more.

---

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify documentation](https://docs.apify.com) for platform guides
- Contact us to request a new scraper, propose a custom project, or report an issue at [Tally contact form](https://tally.so/r/BzdKgA)

---

> **Disclaimer**: This Actor is an independent tool and is not affiliated with, endorsed by, or connected to BoatTrader.com or any of its subsidiaries. It accesses only publicly available data.