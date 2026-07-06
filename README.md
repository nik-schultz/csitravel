# Travel Manifest

A simple, self-contained travel calendar for tracking executive travel — no backend, no build step, one HTML file. Works the same in year 1 and year 5; nothing here needs to be reset annually.

## Views

- **List** — the simple view. Trips grouped by month, filterable by Upcoming / All / Past. Best for a quick "what's coming up" scan.
- **Month** — a full calendar grid with trips shown as bars across the days they span.
- **Year** — twelve mini-months at a glance, with trip days highlighted. Good for spotting gaps or clusters, or planning next year while this one's still running.

A running "Upcoming" list also sits in the sidebar regardless of which tab you're on.

## Hosting options (all free)

**Recommended: GitHub Pages, optionally with your own domain.**

1. Create a repo (e.g. `travel-manifest`), upload `index.html` to the root.
2. Repo **Settings → Pages** → Source: "Deploy from a branch" → `main` / `/ (root)` → Save.
3. You'll get `https://yourusername.github.io/travel-manifest/` within a minute or two.
4. **To use your own domain:** add a file named `CNAME` (no extension) to the repo root containing just your domain, e.g. `travel.yourdomain.com`. Then in your domain's DNS settings, add a `CNAME` record pointing `travel` (or whichever subdomain) to `yourusername.github.io`. GitHub Pages issues a free HTTPS certificate for it automatically once DNS resolves — usually within an hour.

**Why not Replit for this:** Replit's free tier is built around apps that run a live server, and those can spin down or sleep when idle. This calendar is a static file with no server, so it doesn't get any benefit from that model — GitHub Pages (or any static host) serves it faster and more reliably for free, and it comes with version history built in.

## Keeping trips up to date

The trip list lives directly inside `index.html`, near the top of the `<script>` tag, in an array called `trips`:

```js
let trips = [
  { city: "Denver, CO", start: "2026-07-14", end: "2026-07-16", purpose: "Branch performance review" },
  ...
];
```

Two ways to add a trip:

- **Quick/local:** Use the "Log a Trip" form on the page. This updates instantly in your browser but won't persist on reload — click "Copy trip data for GitHub" afterward and paste the result over the `trips` array in `index.html`, then commit and push.
- **Direct edit:** Edit the `trips` array straight in GitHub's web editor (press `.` on the repo page to open github.dev) and commit. Simplest for one or two trips at a time.

Dates are plain `YYYY-MM-DD` strings — no timezone weirdness, and no year-specific setup. Add trips for next year the same way you add trips for this one.

## Customizing

- Sample trips are placeholders — delete or replace them.
- Colors, fonts, and layout are all in the `<style>` block at the top of `index.html`.
