# Coupon Coach

A single-page app that builds CVS ExtraBucks "rolls" and coaches you through them in the store.

You pick categories, a cash limit and how many ExtraBucks you already have. It plans a chain of
transactions where each one is paid for by the ExtraBucks earned in the one before, then walks you
through each transaction step by step.

**Live app:** https://fifiteklemedhin.github.io/coupon-coach/ (GitHub Pages, deployed from `main`).

Want something specific (say, a Conair curling wand)? Search for it or paste its CVS.com link under
"Something specific?" and type its shelf price. The roll is built around it for the least cash:
it uses the item's ExtraBucks deal when that's cheaper (topping up a "spend $X" deal if needed), and it adds
deals from your chosen categories only when they pay for themselves.

Each planned item links to CVS.com. Deals that cover a range of products show an expandable list of
eligible items, each with its own link.

## Files

- `index.html` - the whole app (HTML, CSS and JS, no build step). Open it in a browser.
- `tools/` - the weekly refresh scripts (`scrape-ad.mjs`, `convert.mjs`, `check-engine.mjs`).

## Deal data

Each store's deals live in `deals/store-<CVS store number>.json`, and `deals/stores.json` lists the
stores that have deals. The app loads them on start. The deals built into `index.html` are only a
fallback for when those files can't load (e.g. opening the file directly).

**From the app (phone):** open **Store** under the header.
- Pick a store you already have deals for, or tap **Get deals** next to a nearby store.
- Or type a ZIP code and press **Get deals for the CVS nearest …**.
- **Refresh deals** re-reads the current store's ad.

A refresh runs the GitHub Action `.github/workflows/weekly-refresh.yml`. It opens CVS's weekly ad in
a real Chrome on GitHub's servers, chooses that store, rebuilds the deals, runs the engine checks, and
commits the store's file. The app follows the run and loads the new deals when it finishes, usually
in 2-4 minutes. The first time, the app asks for a GitHub key (a fine-grained token limited to this
repo with **Actions: Read and write**), and shows the steps. The key is saved only in that phone's
browser.

**Every Sunday** at 14:00 UTC the Action refreshes the saved store: the last store refreshed from the
app (marked "Sunday auto-refresh" in the list). The run summary on GitHub lists anything uncertain,
which the app also shows as "Heads up" notes on the deals.

To refresh by hand on your Mac instead:

```bash
npm install          # first time only
npm run refresh      # scrape the ad, rewrite the deals in index.html, run the engine check
```

`npm run refresh` opens Google Chrome in a visible window, loads the weekly ad, and saves what the
page loads to `data/raw-<week>-<store>.json`. It then rewrites `DEALS`, `GROUPS` and `AD` in `index.html` (the fallback) and
prints a short "Please check" list (also saved to `data/review-<week>.md`). Review that list and
`git diff index.html`, fix anything by hand, then push. It never signs in to CVS. If CVS asks you to
pick a store or do a check, do it in the Chrome window and the script carries on. Keep it to an
occasional personal run: scraping may conflict with CVS's terms of use. `data/` stays local.

- `npm run refresh -- --week "Nov. 29"` picks a specific week from CVS's dropdown (default: this week).
- `node tools/scrape-ad.mjs --zip 02139 [--store 1002]` picks the CVS nearest a ZIP (or that store
  number from the nearby list); `node tools/convert.mjs --publish` then writes `deals/` like the Action.
- `npm run convert -- --fresh --dry` re-parses without reusing last week's names and search terms.

## Known limits

- Deals with no shelf price in the ad only join a plan after you type a price in the app.
- Your personal coupons and ExtraBucks balance live in your CVS account and are not read by the app.
