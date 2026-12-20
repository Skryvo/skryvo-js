# Changelog

## 0.2.0

- Removed the email, product listing and ad copy actions: Skryvo no longer writes them.
- `emails`, `listings` and `ads` are gone from the SDK and the `skryvo` command, with their types; `content.find`
  finds articles and posts.
- New: `today` (briefing, what waits for a yes, approve, a brand's week), `inbox` (read, draft and send replies),
  `photos.add` and `jobs.cancel`.

## 0.1.2

- `posts.schedule` takes `draft`, which saves a post on the calendar without posting it; `skryvo posts
  schedule --draft` does the same.
- A post's `status` can be `needs_account`: it was scheduled before its channel was connected, and goes out once
  the account is there.
- YouTube settings take `category` and `paid_promotion`, and a channel says the most pictures a post may carry.
- Adding a brand uses no monthly allowance.

## 0.1.1

- Published from GitHub Actions through npm trusted publishing, with signed provenance; no npm token is stored.

## 0.1.0

- First release: a typed client for every route of the Skryvo agent API, generated from its OpenAPI
  description, with ESM and CommonJS builds and no runtime dependencies.
- The `skryvo` command line: `login` and `logout`, and commands for accounts, brands, channels, posts,
  pictures, articles, emails, listings, ads, the calendar, earlier work, videos, results and webhooks. JSON by
  default, `--readable` for text, `--help` everywhere.
- `verifyWebhook` checks a delivery's `Skryvo-Signature` header.
- Long calls (`posts.write`, `pictures.design`, `articles.plan`) take `callback_url` and answer with a job;
  `jobs.get`, `jobs.wait` (backing off from 2 to 30 seconds) and `verifyJobCallback`; the CLI's `--callback-url`,
  `--wait` and `jobs` commands.
- Retries a rate limit after `Retry-After`, and a dropped connection or a 502 to 504 on reads only.
