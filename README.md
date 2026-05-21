[AI Search Volume Insights From Paa](https://apify.com/opspilot.cc/ai-search-volume-insights-from-paa?fpr=data)

# AI Search Volume Insights

Discover keyword search volumes, monthly trends, and related questions from AI optimization platforms.

## Features

- **Search Volume** - Get accurate monthly search volumes
- **Trends** - 12-month trend data for each keyword
- **Related Questions** - Extract People Also Ask data
- **AI Platforms** - Data from ChatGPT, Gemini, and Perplexity
- **Bulk Analysis** - Analyze multiple keywords at once

## How It Works

1. Enter your target keywords
2. Select location and language
3. Get comprehensive keyword data including volumes and trends

## Input

```
{
  "keywords": "coffee shops\nbest restaurants",
  "location": "United States",
  "language": "English"
}
```

| Field | Required | Description |
| --- | --- | --- |
| Keywords | Yes | One per line or comma-separated |
| Location | No | Default: United States |
| Language | No | Default: English |

## Output

```
{
  "keyword": "coffee shops",
  "searchVolume": 120000,
  "monthlySearches": [
    {"month": "2024-01", "searches": 115000}
  ],
  "trends": ["rising", "stable", "falling"]
}
```

Each result includes search volume, 12-month trends, competition metrics, and related questions.

## How to Run

**On Apify:**

1. Go to the actor page
2. Fill in the input fields
3. Click "Start"

**Locally:**

```
npm install
APIFY_API_KEY=your_key node src/main.js
```

## Use Cases

- SEO keyword research
- Content planning
- Market analysis
- Competitive research
- PPC campaign optimization

## Limitations & Notes

- Rate limits apply (check your plan)
- Some fields may be null if data unavailable
- Monthly search volumes are approximate

## License

MIT License - Free to use and modify.