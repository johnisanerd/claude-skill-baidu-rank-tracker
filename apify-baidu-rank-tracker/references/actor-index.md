# Actor index: Baidu rank tracker

The primary Actor for this skill, plus the Actors worth chaining for adjacent rank-tracking intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Baidu | Track keyword and domain rankings on Baidu over time | `johnvc/Baidu-Search-Scraper` | community | Pay per run start plus per page, pre-charged from `max_pagination`. Inputs: `query` (required), `device`, `localization` (2 Simplified, 3 Traditional), `num_results`, `max_pagination`. Score `organic_results` per page. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| One-off Baidu SERP export as JSON or CSV | `johnvc/Baidu-Search-Scraper` | Same Actor, extract workflow; see the apify-baidu-search-api skill. |
| Track rankings on Yandex (Russia and the CIS) | `johnvc/Scrape-Yandex` | Yandex equivalent; pair for cross-engine tracking. |
| Track rankings on Naver (Korea) | `johnvc/naver-search-api` | Web, news, image, video, shopping verticals. |
| Track rankings on DuckDuckGo | `johnvc/DuckDuckGo-Scraper-for-serp-rankings` | Privacy-focused Western markets. |

## How to extend

1. Search candidates: `apify actors search "baidu rank tracking" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/Baidu-Search-Scraper" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
