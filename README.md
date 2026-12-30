# Moqaysa (المقايسة)

A bill-of-quantities and cost calculator for construction work in Egypt, built as a single HTML file. You enter the building and its dimensions, and the page turns them into quantities per item, unit prices, a cost total and a sale view, then exports the whole thing to a spreadsheet or prints it.

**Live:** https://moqaysa.emadabanoup0.workers.dev

## What it does

- Quantities for the structural and finishing items that make up an Egyptian BOQ: reinforced concrete, steel, cement, bricks, plaster, plumbing, electrical, paint, insulation and finishing.
- Item-by-item costing with an editable unit price per item, a running total, and a sale view on top of the cost.
- Export to Excel through SpreadsheetML generated in the page (no library), and a print stylesheet for a paper or PDF copy.
- Reference prices: the page links to published Egyptian market guides for concrete, plaster, brick and roof insulation, so a price can be checked against a source.
- Arabic interface, right to left, with the working state kept in `localStorage` so a session survives a refresh.

## How it is built

One file: `index.html`. All markup, CSS and JavaScript are inline, in a single script block. No framework, no bundler, no `package.json`, no dependencies to install.

```
index.html      the whole application
wrangler.jsonc  Cloudflare Worker config: copies index.html into ./public and serves it as static assets
```

## Deployment

`wrangler.jsonc` runs a build step that copies `index.html` into `public/`, then serves that folder as static assets from a Cloudflare Worker:

```
npx wrangler deploy
```

Any static host also works, since the page has no server dependency.
