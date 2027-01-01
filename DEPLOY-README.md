# Yanis Crowe author site — deploy notes (local build, not published)

Static site generated from `../catalog.json` (349 books) by `../build_site.py`.
Live domain: https://elkaitouniyouness-wq.github.io/yanis-crowe-books/ (GitHub Pages, repo elkaitouniyouness-wq/yanis-crowe-books).
Nothing in this local build has been deployed by the generator.

## Before deploying
1. Upload the *contents* of this folder to the GitHub Pages repo root.
   Keep `google67ec02ef5421b4af.html` at the root — it is the Search Console
   ownership verification file and is included in this build.
2. After deploy, resubmit `sitemap.xml` in Google Search Console and check
   indexing of the new pages (picture-book shelf and flagships, bedtime/animal/values articles,
   Morocco at the Table flagship, cuisine shelf, cuisine articles).
3. Book links carry UTM parameters (`utm_source=yanis-crowe-site`) so outbound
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

AI disclosure (footer of every page): Yanis Crowe's books are created with AI assistance under the author's direction and review; the stories, settings and characters are original works of fiction, the cuisine histories are original works of food history with classic recipes, and the children's picture books are original illustrated stories for ages 3–7.
