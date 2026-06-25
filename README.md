[Google Advertiser Ads Scraper](https://apify.com/burbn/google-advertiser-ads-scraper?fpr=data)

# Google Advertiser Ads Scraper - Search Ads by Advertiser ID | Google Ads Library API

Scrape Google Ads Transparency Center by advertiser ID. Extract all ads from a specific Google Ads advertiser including ad creatives, display ads, text ads, video ads, image ads, ad format types, ad start dates, last seen dates, and Google Ads transparency URLs. The best Google Ads advertiser scraper for competitor ad analysis, Google Ads monitoring, ad intelligence, and marketing research.

## ❓ What is Google Advertiser Ads Scraper?

**Google Advertiser Ads Scraper** is a powerful Apify actor that lets you search and extract all ads from a specific advertiser on the **Google Ads Transparency Center** (Google Ads Library) using their advertiser ID. Whether you want to monitor a competitor's full ad portfolio, analyze brand advertising strategies, or collect ad creative data for research — this Google Ads advertiser scraper does it all automatically.

With this Google Ads advertiser tool, you can:

- 🔍 **Search Google Ads by advertiser ID** — Enter any advertiser ID to find all their Google Ads
- 🌍 **Filter Google Ads by country** — Target ads by specific country/region (US, UK, India, Germany, etc.)
- 🎨 **Filter ads by format** — Search for Image ads, Text ads, Video ads, or all ad formats
- 📅 **Filter by date range** — Set start and end period to get ads from a specific time frame
- 📊 **Extract comprehensive ad data** — Get advertiser name, creative ID, ad images, format type, dates, and more
- 📄 **Automatic pagination** — Scrape thousands of Google Ads automatically with pagination support

## 🆔 How to Get an Advertiser ID?

You can get the advertiser ID by running our **[Google Ads Search](https://apify.com/burbn/google-ads-search)** actor first. Search any domain and each result will include an `advertiserId` field (e.g., `AR14188379519798214657`). Use that ID as input for this actor to get all ads from that specific advertiser.

## 🎯 What Data Can You Extract from Google Ads?

This Google Ads advertiser scraper extracts the following data for each advertisement:

| Field | Description |
| --- | --- |
| `advertiserId` | Unique Google Ads advertiser identifier |
| `advertiserName` | Name of the Google Ads advertiser |
| `creativeId` | Unique ad creative identifier |
| `originalUrl` | Direct link to Google Ads Transparency Center page |
| `variantContent` | Ad creative content (HTML or URL) |
| `imageUrl` | Direct image URL of the ad creative |
| `variantFormat` | Ad variant format — Image, Text/Other, Video |
| `variants` | Array of all ad creative variants |
| `variantCount` | Total number of ad variants |
| `startDate` | Date when the Google Ad started running |
| `lastSeen` | Date when the Google Ad was last seen active |
| `formatType` | Overall ad format type — Image, Text/Other, Video |

## 🚀 How to Use Google Advertiser Ads Scraper

### Step 1: Get the Advertiser ID

Run the **[Google Ads Search](https://apify.com/burbn/google-ads-search)** actor with any domain to get advertiser IDs. Each result includes an `advertiserId` field — copy that value.

### Step 2: Configure Your Search

Enter the advertiser ID and set optional filters like country, ad format, and date range.

| Input | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `advertiser_id` | String | ✅ Yes | — | Google Ads advertiser ID (e.g., `AR14188379519798214657`) |
| `country_code` | String | ❌ No | `US` | Country code — US, GB, IN, DE, FR, CA, AU, etc. |
| `format` | String | ❌ No | `ALL` | Ad format filter — ALL, IMAGE, TEXT, VIDEO |
| `start_period` | String | ❌ No | — | Start date filter (YYYY-MM-DD) |
| `end_period` | String | ❌ No | — | End date filter (YYYY-MM-DD) |
| `maxResults` | Integer | ❌ No | `40` | Maximum number of Google Ads to scrape (1–100) |

### Step 3: Run and Download Results

Click **Start** to run the Google Ads advertiser scraper. Results are available in JSON, CSV, Excel, XML, and RSS formats.

## 📋 Example Input

```
{
  "advertiser_id": "AR12508163402792697857",
  "country_code": "US",
  "format": "ALL",
  "maxResults": 40
}
```

## 📋 Example Output

```
{
  "advertiserId": "AR12508163402792697857",
  "advertiserName": "Google LLC",
  "creativeId": "CR14844389921191362561",
  "originalUrl": "https://adstransparency.google.com/advertiser/AR12508163402792697857/creative/CR14844389921191362561?region=US",
  "variantContent": "<img src=\"https://tpc.googlesyndication.com/archive/simgad/2084202696746803113\" height=\"444\" width=\"348\">",
  "imageUrl": "https://tpc.googlesyndication.com/archive/simgad/2084202696746803113",
  "variantFormat": "Image",
  "variants": [
    {
      "content": "<img src=\"https://tpc.googlesyndication.com/archive/simgad/2084202696746803113\" height=\"444\" width=\"348\">",
      "image": "https://tpc.googlesyndication.com/archive/simgad/2084202696746803113",
      "format": "Image"
    }
  ],
  "variantCount": 1,
  "startDate": "2025-12-17",
  "lastSeen": "2026-03-31",
  "formatType": "Image"
}
```

## 🎨 Dataset Views

The Google Ads advertiser scraper provides 3 organized dataset views for easy analysis:

| View | Description |
| --- | --- |
| 📊 **Ads Overview** | Advertiser name, creative ID, format type, dates, transparency URL |
| 🎨 **Ad Creatives** | Ad images, format details, variant content, creative information |
| 👤 **Advertisers** | Advertiser IDs, names, ad formats, and activity dates |

## 💡 Use Cases for Google Advertiser Ads Scraper

- **Full Advertiser Portfolio Analysis** — Get every single ad from a specific advertiser to understand their complete advertising strategy
- **Competitor Google Ads Monitoring** — Track all ads from competitor advertisers over time
- **Brand Monitoring** — Monitor all Google Ads associated with a specific advertiser ID
- **Ad Intelligence & Marketing Research** — Understand Google Ads trends, advertising strategies, and creative patterns by advertiser
- **Compliance & Transparency Monitoring** — Monitor ad transparency data and advertiser activity on Google Ads
- **Ad Creative Inspiration** — Browse all ad creatives from top advertisers for design and copywriting inspiration
- **Digital Marketing Audits** — Analyze the full Google Ads presence of any advertiser for client reports

## 🔧 Tips for Best Results

1. **Get the advertiser ID first** — Run the [Google Ads Search](https://apify.com/burbn/google-ads-search) actor with any domain to find advertiser IDs
2. **Use country filter** — Filter by country code to get region-specific Google Ads data
3. **Filter by ad format** — Use IMAGE, TEXT, or VIDEO filter to get specific ad types
4. **Use date filters** — Set start and end period to narrow down ads to a specific time frame
5. **Export in your preferred format** — Download Google Ads data in JSON, CSV, or Excel

## 🏷️ Tags

`google ads` `google ads scraper` `google ads transparency` `google ads library` `google ads advertiser` `google ads api` `google ads crawler` `google ads extractor` `ad scraper` `ad spy tool` `competitor ads` `ad intelligence` `ad research` `google ads monitor` `ad creative scraper` `display ads scraper` `text ads scraper` `video ads scraper` `google ads data` `ad transparency center` `google advertising` `advertiser ads` `advertiser id` `ad campaign analysis` `marketing intelligence` `brand monitoring` `ad tracking` `google ads by advertiser`

## 🎁 Get $5 Free Apify Credits

New to Apify? [Sign up using this link](https://apify.com/?fpr=free-credits) and get **$5 free credits** to start scraping Google Ads right away! No credit card required.

## 📞 Support

For questions, feedback, or issues with this Google Ads advertiser scraper, please contact us through Apify or open an issue.

---

**Happy scraping Google Ads! 📊✨**