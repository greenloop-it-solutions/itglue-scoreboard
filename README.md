# IT Glue Engagement Scoreboard

**A better version of IT Glue's built-in Engagement screen.**

IT Glue's Engagement feature ranks your team by a reputation score, but that score is cumulative for the entire life of the account and built on fixed point values. You can't ask it "who documented the most *last month*", or "who's actually writing documents rather than just reading them", or "show me my own staff and not the client logins".

This does. Same underlying data — IT Glue's own user metrics — with a date range, filters, weights you control, and a CSV export.

No build step, no server, no dependencies, no stored secrets. Download one `.html` file, open it in a browser, paste a token.

![The scoreboard, showing filters, stat tiles, a ranked leaderboard, and daily activity charts](docs/screenshot.png)

<sub>All names and data shown are fictional.</sub>

## Compared to built-in Engagement

|  | IT Glue Engagement | This scoreboard |
|---|---|---|
| **Time period** | All-time, for as long as the account has existed | Any range — 7 / 30 / 90-day presets or explicit dates |
| **Scoring** | Fixed: created ×10, updated ×5, viewed ×1 | The same values by default, fully editable — including negative weights |
| **Actions** | Rolled into one reputation number | Created / viewed / edited / deleted broken out as columns, each independently toggleable |
| **Resource type** | Not broken out | Filter to `Document`, `Configuration`, `Password`, or any type your tenant returns |
| **People** | Everyone with a login | Per-member checkboxes, plus a one-click email-domain filter to drop client and vendor accounts |
| **Trend** | — | Daily activity charts per action |
| **Export** | — | CSV of the current view |
| **Freshness** | Recalculated hourly | Live, on every load |

<sub>Engagement's behaviour above reflects the reputation model described in IT Glue's API documentation.</sub>

Because the scores here are derived from the raw metrics rather than read from the reputation field, a scoreboard filtered to "documents created in the last 30 days" is a genuinely different measure to the all-time reputation number — the two aren't expected to match, and shouldn't.

## Quick start

1. Download [`itglue-scoreboard.html`](itglue-scoreboard.html) (**Raw** → save as).
2. Open it in any modern browser — double-clicking the local file works; it does not need to be served.
3. Paste an IT Glue token, pick your region, and choose **Load data**.

That's it. There is nothing to install and nothing to configure.

## Getting a token

Either credential works, and the page detects which you pasted:

**Browser JWT** — sent as `Authorization: Bearer`.

1. Sign in to IT Glue in your browser.
2. Open DevTools → **Network**.
3. Click any request to `itg-api-*.itglue.com`.
4. Copy the value of the `Authorization: Bearer <token>` request header — the `<token>` part is your JWT.

JWTs expire after roughly two hours. When calls start failing you'll be told to paste a fresh one.

**Account API key** — any token starting with `ITG.` is sent as `x-api-key` instead. These don't expire, so they're the better choice if you'll use the page regularly. Note that an API key is account-wide; a JWT carries only your own user's access.

## Security model

- **The token is never stored.** It lives in a JavaScript variable in the open tab — not `localStorage`, not `sessionStorage`, not a cookie, not the URL. Reloading the page clears it, and there's a **Forget token** button.
- **Nothing is sent anywhere except IT Glue.** The page has no analytics, no CDN, no external fonts, no telemetry. The only hosts it contacts are `api.itglue.com`, `api.eu.itglue.com`, and `api.au.itglue.com`, and it only ever issues `GET` requests — it cannot modify anything in IT Glue.
- **It works from `file://`** because the IT Glue API responds with `Access-Control-Allow-Origin: *` and permits the `Authorization` header on preflight. No proxy is required.
- **Exported CSVs contain real member names and activity.** `.gitignore` excludes `itglue-scoreboard-*.csv` so they don't get committed by accident.

## What it does

**Filters** — all applied client-side after the fetch, so toggling is instant:

- **Date range** with 7 / 30 / 90-day presets (default 30) or explicit start and end dates.
- **Resource type** — `Document`, `Configuration`, `Password`, and so on. The list is built from the data actually returned by your tenant, plus an unfiltered "All resource types".
- **Email domain** — narrows the member pool to one domain, sorted by member count so your own tenant is normally the first entry. Useful when the account contains client or vendor logins.
- **Actions counted** — independent created / viewed / edited / deleted toggles.
- **Members** — per-person checkboxes with a search box, and All / None scoped to the current domain.

**Scoring** — either a raw count of the selected actions, or weighted. Weights default to IT Glue's documented reputation values (created ×10, edited ×5, viewed ×1) and are editable in the **⚙ Weights** dialog. Negative weights are allowed if you want an action to cost points.

**A member's score and rank are properties of the member**, not of the current selection. Unticking someone hides their row without changing their number, their rank, or anyone else's — so ranks keep their gaps (`1, 3, 5`) rather than silently renumbering. Aggregates like the totals and the charts do follow the selection, since that's the point of the checkbox.

**Charts** — daily activity as small multiples, one panel per selected action plus a combined total. Each panel keeps its own scale deliberately: views typically outnumber edits by an order of magnitude, so a shared axis would flatten everything else into invisible slivers.

**Export** — CSV of the current view, with the active filters recorded in a header comment.

## How the data is fetched

Two endpoints, both read-only:

| Endpoint | Used for |
|---|---|
| `GET /user_metrics` | The activity rows: one per user × organization × resource type × day |
| `GET /users` | Member names, emails, and roles |

Details worth knowing:

- **Ranges are split into 7-day windows.** The API documents that `filter[date]` ranges longer than a week may be rejected for performance reasons, so a 30-day request becomes 5 calls and a 90-day request becomes 13. Windows are fetched 3 at a time to stay well under the rate limit, with exponential backoff on `429` and `5xx`.
- **Pagination** uses `page[size]=1000` and follows `meta.total-pages`.
- **Narrowing the range re-filters in memory** rather than re-fetching. Widening past what's loaded triggers a fetch automatically.
- **Metrics cover every organization** in the account. There is no per-organization filter in this page; figures are totals across all of them.
- **Dates are UTC**, matching the API's own bucketing.
- If `/users` is unavailable to your token, metrics still load and members are labelled `User #<id>`.

## What persists

Everything except the token, in `localStorage` under `itg-scoreboard-v1`: region, date preset, resource type, domain, action toggles, scoring mode and custom weights, sort column, theme, and which members you've unticked.

Members are stored as an *exclusion* list, so people added to your tenant later appear by default instead of being silently omitted. Date presets are re-anchored to the current date on load, so "last 30 days" stays the last 30 days.

## Requirements

Any current version of Chrome, Edge, Firefox, or Safari. The page uses `<dialog>`, `fetch`, and CSS custom properties — all baseline for several years. Light and dark themes are both hand-tuned, with an Auto option that follows the OS.

## Limitations

- Read-only. It cannot change anything in IT Glue.
- No per-organization breakdown — figures aggregate the whole account.
- A 90-day range on a large tenant is a lot of rows; the initial load can take a while, and there's a progress bar for that reason.
- Browser JWTs expire in about two hours. Use an API key for longer sessions.
- Member identity comes from `/users`; users deleted from the account may appear as `User #<id>` if they still have metric rows in range.

## Credits

Built on the `user_metrics` and `users` resources of the [IT Glue API](https://api.itglue.com/developer/) — the same metrics that feed IT Glue's own Engagement reputation scores.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>An independent tool. Not affiliated with, endorsed by, or supported by IT Glue or Kaseya. "IT Glue" is a trademark of its respective owner.</sub>
