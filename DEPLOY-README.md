# Yanis Crowe author site — deploy notes (local build, not published)

Static site generated from `../catalog.json` (68 books) by `../build_site.py`.
Nothing has been deployed and no accounts were created.

## Before deploying
1. Replace every occurrence of `https://elkaitouniyouness-wq.github.io/yanis-crowe-books` with the real domain
   (canonical links, Open Graph URLs, `sitemap.xml`, `robots.txt`).
   Search-and-replace across this folder does it in one pass.
2. Upload the *contents* of this folder to any static host
   (GitHub Pages, Netlify, Cloudflare Pages, or a free blog host that accepts HTML).
3. Submit `sitemap.xml` in Google Search Console to measure visits and clicks —
   the statistics Lulu does not provide.
4. Articles under `articles/` are marked as drafts for a final read before publication.
5. Book links carry UTM parameters (`utm_source=yanis-crowe-site`) so outbound
   clicks can be told apart by page via `utm_content`.

## Anglophone targeting (USA, UK, Canada, Australia, New Zealand, Ireland)
- Priority order: USA, then UK, Canada, Australia, New Zealand, Ireland.
- One English site, American English primary; British/Canadian/Australian spelling
  variants (favourite, organised) appear naturally in copy for search matching.
- hreflang: en, en-us, en-gb, en-ca, en-au, en-nz, en-ie and x-default all point to
  the same canonical page — no duplicate thin country pages. If real localized
  editions are ever created, split the alternates then.
- Prices/shipping: Lulu lists USD, GBP, CAD, AUD and EUR; always send readers to
  Lulu checkout for the delivered total in their country. Never promise delivery
  times or shipping costs on this site.
- UTM plan: keep utm_source=yanis-crowe-site, utm_medium=referral,
  utm_campaign=author-site, utm_content=<page>; for country-specific social posts
  use utm_campaign=author-site-us / -uk / -ca / -au / -nz / -ie so clicks can be
  compared by market without changing book URLs.
- Search Console: submit the sitemap, then read Performance filtered by country
  (United States, United Kingdom, Canada, Australia, New Zealand, Ireland) and by
  query spelling variant. There is no manual country-target switch to set for a
  generic domain — targeting comes from language, hreflang, content and links;
  do not create country subfolders with duplicated text. Bing Webmaster Tools can
  be added the same way for UK/CA/AU visibility.

AI disclosure (footer of every page): Yanis Crowe's books are created with AI assistance under the author's direction and review; the stories, settings and characters are original works of fiction.
