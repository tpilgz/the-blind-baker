# The Blind Baker

Website for The Blind Baker, New Lambton NSW. Plain HTML, no build step.

## Files
- `index.html`: the whole site (pages switch with #links, e.g. `/#contact`)
- `images/`: photos and logo
- `robots.txt`, `sitemap.xml`: help Google find the site at https://theblindbaker.com.au/

## Before going live, check
- Menu prices (they are placeholders)
- Opening hours and phone numbers

## Publishing on Cloudflare Pages
This repo is already linked to the Cloudflare Pages project `the-blind-baker`.
- Every branch gets a preview address on `the-blind-baker.pages.dev`.
- Merging into `main` publishes to `the-blind-baker.pages.dev`, and to the custom domain once one is added.
- To add the domain: Cloudflare → Workers & Pages → `the-blind-baker` → Custom domains → add `theblindbaker.com.au`.
