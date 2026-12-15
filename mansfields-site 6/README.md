# Mansfield's Propagation Nursery: website

One static website replacing five: Mansfield's, Austraflora, InStyle Succulents,
Rootstock Services and Tissue Culture Australia. Plain HTML + CSS, no build step,
no WordPress, no plugins.

## Structure

```
index.html                      Home
about.html  trials-week.html  charity-partners.html
biosecurity.html  stocklist.html  labels.html  employment.html  contact.html  thanks.html
austraflora.html  instyle-succulents.html  rootstock-services.html  tissue-culture-australia.html
404.html
css/site.css                    All styling. Brand colours at the top.
js/site.js                      Mobile menu only.
images/                         Photos (PLACEHOLDERS: see IMAGES-NEEDED.md)
images/logos/                   Logos (PLACEHOLDERS)
downloads/                      Stocklist PDF, order spreadsheet
_redirects                      Old URL -> new URL (301s)
_headers                        Security + caching headers
sitemap.xml  robots.txt
```

Every page is a single .html file in the top folder and all paths are relative, so the site
works on any static host or preview (CodeSandbox, Netlify, Cloudflare Pages). Netlify and
Cloudflare serve `stocklist.html` at the clean URL `/stocklist` automatically.
The header and footer are repeated in each page. When changing them, change every page
(ask Claude: "update the footer on every page").

## Deploying

**Cloudflare Pages or Netlify:** connect the Git repo, framework preset "None",
build command empty, output directory `/` (the repo root). That's it.

## Forms

The contact and employment forms use **Netlify Forms** (`data-netlify="true"`). They work
automatically on Netlify; set the notification email in Netlify > Forms.

On **Cloudflare Pages** Netlify Forms don't work. Either:
- sign up at formspree.io, then on each `<form>` change `action="/thanks/"` to your Formspree URL
  and remove `data-netlify="true"`; or
- use a Cloudflare Pages Function. Ask Claude to write one.

## Redirecting the old domains

Keep all old domains registered. Point them at the new site so search rankings and old links carry over.

- **Netlify:** add each old domain under Domain management > Domain aliases. The rules
  at the bottom of `_redirects` then send them to the right section.
- **Cloudflare:** move each domain's DNS to Cloudflare, then create a Bulk Redirect list
  (Rules > Redirect Rules > Bulk Redirects), e.g. `austraflora.com` -> `https://mansfields.net.au/austraflora/`,
  with "Preserve query string" off and "Include subdomains" on.

## Common changes (ask Claude to do these)

- **Monthly stocklist:** put the new PDF in `downloads/`, then in `stocklist.html`
  update the link and the month label (look for `UPDATE MONTHLY`).
- **Job ad:** in `employment.html` copy or delete the `<article>` block.
- **Trials Week dates:** `trials-week.html` (look for `TODO`).
- **Brand colours:** top of `css/site.css`.
- Search the code for `TODO` to find content still to confirm.

## Images

All images are placeholders with the right filename and size.
Replace each file with the real photo **using the same filename**. See `IMAGES-NEEDED.md`.
Keep photos under ~300 KB: export JPG at quality 75-80 at the listed size
(squoosh.app is free and easy).
