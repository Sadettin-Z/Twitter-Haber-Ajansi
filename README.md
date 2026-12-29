# Twitter Haber Ajansı

Fetches the recent posts of every X (Twitter) account that `@SadettinZ_` follows. The posts are the raw material of a Turkish report built like the news report: irrelevant posts are left out, posts about the same news become one topic with a title, a summary and its sources, the rest is listed by subject. Everything of the priority accounts is listed. This repo only fetches: no AI and no Discord.

## Run
In the [Youtube-Haber-Ajansi](https://github.com/Sadettin-Z/Youtube-Haber-Ajansi) repo, where the Apify key is stored: Actions → "Twitter Fetch" → Run workflow. No schedule. It runs the code of this repo and puts the result in `twitter/fetched/` there. The result is copied to `data/` here when a report is made.
- `hours`: how far back to look (24 = daily, 168 = weekly).
- `accounts`: only these accounts, comma separated. Empty = everyone followed.
- `refresh_accounts`: fetch the following list again now, for example after following somebody new. Otherwise it is refreshed every 30 days.

## Priority accounts
`priority_accounts.txt` lists the most important accounts, one per line, followed or not. For these everything is fetched: posts, replies to anybody, quotes and retweets, each with the text of the post it answers or quotes. `complete: false` means some items may be missing. A private account cannot be read; `problems` then says so.

## Output
- `data/accounts.json`: the following list.
- `data/tweets.json`: the posts. Replaced by each run.
  - `priority`: the priority accounts, every item with its `kind` (post, reply, quote, retweet), `reply_to` and `quoted`. `text: null` there means the other post is deleted or hidden.
  - `tweets`: everybody else, by account and then by time.
  - `accounts_without_posts`: followed accounts with nothing in the window.
  - `problems`: anything that makes the result incomplete. Empty when all went well.
- `manual/Twitter Gündem Raporu YYYY-MM-DD.md`: the finished reports.

## What is included for the other accounts
- Original posts, and an account's replies to itself, joined into one entry (`thread_parts`).
- Not included: retweets and replies to other people.
- `is_quote` marks a post that quotes another one. The quoted text is not available.

For all accounts:
- Text inside images and videos is not available; `media` says what was attached.

If no posts come back at all, the run fails and the previous `data/tweets.json` stays.

## Setup
- Secret `APIFY_API_KEY` in the Youtube-Haber-Ajansi repo. This repo's own workflow "Twitter Haber Ajansı" does the same fetch and saves straight to `data/`, but needs the secret here too.
- Optional variable `X_HANDLE`: another account whose following list should be used.

## Cost (Apify, measured in December 2026 on the free plan)
- 24 hours of posts from 35 accounts: about $0.06 ($0.40 per 1,000 posts).
- The three priority accounts: about $0.02 per run.
- One refresh of the following list: about $0.19.

The free plan gives $5 a month, shared with the YouTube pipeline. The posts come from `gentle_cloud~twitter-tweets-scraper`, the priority accounts from `simoit~x-twitter-search-tweets-scrapper` (50 runs a month on the free plan, and sometimes refused there at busy times) and the posts they answer from `panix~x-tweets-scraper`. Backups: `altimis~scweet` (1,000 posts in total on the free plan) and, for the priority accounts, `scrape.badger~twitter-tweets-scraper`.
