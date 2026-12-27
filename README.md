# Twitter Haber Ajansı

Fetches the recent posts of every X (Twitter) account that `@SadettinZ_` follows. The posts are the raw material of a Turkish news report, written the same way as the YouTube report. This repo only fetches: no AI and no Discord.

## Run
Actions → "Twitter Haber Ajansı" → Run workflow. No schedule.
- `hours`: how far back to look (24 = daily, 168 = weekly).
- `accounts`: only these accounts, comma separated. Empty = everyone followed.
- `refresh_accounts`: fetch the following list again now, for example after following somebody new. Otherwise it is refreshed every 30 days.

## Output
- `data/accounts.json`: the following list.
- `data/tweets.json`: the posts, by account and then by time. Replaced by each run.
  - `accounts_without_posts`: followed accounts with nothing in the window.
  - `problems`: anything that makes the result incomplete. Empty when all went well.
- `manual/Twitter Gündem Raporu YYYY-MM-DD.md`: the finished reports.

## What is included
- Original posts, and an account's replies to itself, joined into one entry (`thread_parts`).
- Not included: retweets and replies to other people.
- `is_quote` marks a post that quotes another one. The quoted text is not available.
- Text inside images and videos is not available; `media` says what was attached.

If no posts come back at all, the run fails and the previous `data/tweets.json` stays.

## Setup
- Secret `APIFY_API_KEY` (Settings → Secrets and variables → Actions).
- Optional variable `X_HANDLE`: another account whose following list should be used.

## Cost (Apify, measured in December 2026 on the free plan)
- 24 hours of posts from 35 accounts: about $0.06 ($0.40 per 1,000 posts).
- One refresh of the following list: about $0.19.

The free plan gives $5 a month, shared with the YouTube pipeline. The posts come from `gentle_cloud~twitter-tweets-scraper`; `altimis~scweet` is the backup and allows 1,000 posts in total on the free plan.
