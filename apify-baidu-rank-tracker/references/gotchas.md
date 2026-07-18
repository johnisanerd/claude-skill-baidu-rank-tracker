# Gotchas: Baidu rank tracker (johnvc/Baidu-Search-Scraper)

Cost guardrails, error recovery, and tracking quirks. The agent reads this on demand when building inputs, scheduling checks, or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: a one-time start fee of about $0.012 per run, plus about $0.02 per page of results processed on the free tier (volume discounts bring pages to $0.015 to $0.018), plus a negligible per-item fee. Confirm the live price on the Store card or with `apify actors info "johnvc/Baidu-Search-Scraper" --json --user-agent apify-awesome-skills/apify-baidu-rank-tracker 2>/dev/null` (look at `pricingInfo`).

Estimate before running: cost per check is about $0.012 + (`max_pagination` times the per-page price). Pages are pre-charged from `max_pagination` at the start of the run, so `max_pagination` is the number that matters, not the pages Baidu actually returns.

- One-page rank check (top 10): about $0.03.
- Three-page check (top 30): about $0.07.
- 10 keywords checked daily at 1 page: about $10 per month.
- 50 keywords checked weekly at 3 pages: about $15 per month.

Suggested confirmation thresholds:

- Rough estimate over $5 (per batch or per month): warn the user.
- Rough estimate over $20: get explicit confirmation before running or scheduling.
- Always present cost as "around $X", not a guarantee.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Tracked domain never matches | Organic `link` is a Baidu redirect URL | Match on `displayed_link` or `title`, or resolve redirects client-side. |
| Positions jump between checks | SERP variant not held constant | Keep `device` and `localization` identical across checks. |
| Empty `organic_results` | Keyword has no results on Baidu | Verify manually; try a Chinese-language phrasing. |
| Fewer pages than `max_pagination` | Baidu ran out of results | Expected; check `pagination_limit_reached` in `search_metadata`. |
| Run exits early, budget warning | Spending limit reached before all pages | Raise the run's budget limit or lower `max_pagination`. |

## Tracking-specific notes

- Output shape: one dataset item per SERP page with nested arrays; the ranking signal is `organic_results` (`position`, `title`, `link` on every row; `displayed_link`, `rich_snippet`, `sitelinks` only when Baidu shows them). There is no flat snippet field on every row.
- Position is per page: page 2 rows continue the numbering only if you compute absolute rank as (page - 1) times `num_results` plus the row position when scoring beyond page 1; check `page` on each item before scoring.
- `search_timestamp` on each item is the tracking timestamp; store it with every reading.
- One keyword per run: batch a keyword set as one Actor call per keyword, not one call with many keywords.
- Keep depth honest: a domain outside `max_pagination` pages reads as unranked, not as absent from Baidu.
- Recurring checks: wrap the same input in an Apify Schedule (one task per keyword) or an external cron; keep the input identical so the series stays comparable.
- `related_searches` and `people_also_search_for` on each item are free keyword-expansion candidates for widening the tracked set.
- One-off SERP exports and general Baidu data pulls belong to the apify-baidu-search-api skill, which wraps this same Actor.
