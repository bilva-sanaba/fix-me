# DoorDash Cart Analytics

Small dashboard over the DoorDash group carts posted in #nyc-food-yum. Answers
things like who makes the most carts, which carts get the most reactions, which
restaurants get carted most, and which days of the week people order.

## Run it

```sh
bun install   # or npm install
bun dev       # or npm run dev
```

Opens on http://localhost:5173. Pushing to `main` builds and deploys to GitHub Pages.

## Data

Everything comes from `nyc_food_yum_doordash_carts.csv`, bundled at build time.
One row per top-level channel message that contains a DoorDash cart link
(`drd.sh/cart/...` or `doordash.com/cart/...`), oldest first:

| Column | What |
|---|---|
| `date`, `time` | When it was posted, Pacific time (`2026-12-16`, `08:43 PT`) |
| `ordered_by` | Poster's Slack name |
| `restaurant` | Place or food type named in the post, `Unknown` if it names neither |
| `cart_url` | First cart link in the post |
| `reactions_total`, `reaction_breakdown` | Emoji reactions, e.g. `3` and `fire:2 lock:1` |
| `thread_replies` | Replies in the post's thread |
| `slack_link` | Permalink; the app takes the exact post time from it |

Covers February 2022 (the channel's first cart) to December 16, 2026. Uber Eats
group orders and DoorDash Meal Manager posts are not included.

To refresh: read the channel history since the last row, append a row for each
new cart post, and rebuild. Spelling variants of a restaurant are merged in
`src/lib/restaurantNames.ts`, so rows can keep whatever name the post used.

## Layout

| Path | What |
|---|---|
| `src/lib/types.ts` | `Cart`, the normalized record everything else reads |
| `src/lib/csv.ts` | CSV -> `Cart[]` |
| `src/lib/restaurantNames.ts` | Restaurant spelling variants -> one display name |
| `src/lib/analytics.ts` | Pure aggregation helpers (by creator, by restaurant, by weekday, top reacted, summary) |
| `src/lib/*.ts` | One module per tab's calculations |
| `src/pages/` | One component per tab |
| `src/components/` | Stat tiles, ranked bar card (chart/table toggle), top carts table, month picker |

## Adding an analysis

1. Add a function in `src/lib/analytics.ts` that takes `Cart[]` and returns `RankedRow[]` (or whatever shape you need).
2. Render it in a page under `src/pages/` with `RankedBarCard` or a new component.
