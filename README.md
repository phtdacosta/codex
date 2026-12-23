# teo's codex

A hand-built Jekyll theme for GitHub Pages, kept as small as it can be: one typeface, ink blue
on near-white, everything lined up on the left. The candle at the top right is the light/dark
switch. Plain CSS, no build step, and nothing on the page moves.

## Deploy

Push to `master`. GitHub Pages builds the site and serves it at the address in `CNAME`.

First time only: **Settings → Pages →** *Deploy from a branch* → `master` / `/ (root)`, then tick
**Enforce HTTPS** once the certificate is issued.

## Preview on your computer

```sh
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

Analytics only loads on the real site, so previews stay out of your numbers.

## Write an article

Create `_posts/YYYY-MM-DD-a-slug.md`:

```yaml
---
title: "Your Title Here"
date: 2026-10-20
description: "One or two sentences: under the title, on the home page, in search and previews."
tags: [engineering, robotics]         # the Topics after the text, and the /tags/ page
image: /assets/img/cover.jpg          # optional picture, 2000 × 800 (5:2)
image_width: 2000                     # its size in pixels, for link previews
image_height: 800
image_alt: "Describe the picture"     # for people who can't see it, and for image search
image_caption: "A caption"
# last_modified_at: 2026-11-02        # after a real revision: shows "Updated …"
# toc: false                          # never show "On this page" (true: always show it)
---
```

`##` headings are the sections and `###` headings go inside them. "On this page" appears by
itself when an article has three or more sections and takes about five minutes to read.

The home page, reading times, the Topics page, the newer/older links, RSS, the sitemap and
`llms.txt` all update themselves.

## Companion pages

References, a research program or an appendix can belong to an article instead of standing as
posts of their own. Put each one in `_annexes/<the-article's-slug>/<name>.md`:

```yaml
---
layout: annex
title: "Your Title Here: References"  # the full title (browser tab, search, previews)
short_title: "References"             # the name shown on the page
parent: a-slug                        # the article's file name without the date and .md
annex: A                              # sets their order: A, B, C
date: 2026-10-20                      # use the article's date
description: "One or two sentences."
# toc_style: index                    # for many short sections (a glossary, A to Z)
---
```

It's published at `/YYYY/MM/<the-article's-slug>/<name>/` and linked from the home page and
from the end of the article. It stays out of the home list, RSS and Topics. When an existing
post becomes a companion page, add its old address under `redirect_from:` (see the two Fate
ones): old links keep working, and keep their `#anchor`.

## Change the look or the words

- **Colors:** the first block of `assets/css/style.css`. The dark ones are written twice, once
  for the candle and once for readers whose device is set to dark.
- **Text size:** `font-size:100%` under `html` in the same file scales all the type at once: 95%
  is a bit smaller, 105% a bit bigger.
- **Candle size:** `--candle` in the same file, once for desktop (26px) and once for phones (23px).
- **The name, the menu and the candle** are in `_includes/header.html` and
  `_includes/candle.html`.
- **The line at the top of the home page** is `description` in `_config.yml`; the motto at the
  foot is `tagline` and `tagline_gloss`.
- **The email box** shows when `newsletter:` in `_config.yml` has the form's IDs. The `label` and
  `note` lines there change its words.
- **Ko-fi** is a plain link at the foot. For the floating button, put `{% include kofi.html %}`
  above `</body>` in `_layouts/default.html`.

## Worth keeping when you change something

- Text contrast of at least 7:1 in both modes, and underlined links in the text.
- Buttons, menus and the contents list at least 44 px tall.
- Lines of about 65 characters, sizes in `rem`, one `h1` a page.
- Nothing that moves, follows the scroll or covers the text.

## Fonts and pictures

- **Codex Serif** sets everything. It's Averia Serif Libre by Dan Sayers, made lighter and given
  the accented letters and arrows it lacked, and renamed because its license reserves the name
  for the original. Four files in `assets/fonts/`, about 30 KB each: a page loads regular and
  bold, and the italics when it uses them. Greek falls back to the reader's own serif font.
- **Codex Mono** is for code only. It's Monaspace Krypton trimmed to the Latin alphabet, and
  renamed for the same reason.
- Both are under the SIL Open Font License; the licenses are next to the fonts (`OFL-*.txt`).
- **WebP:** when `cover.webp` sits next to `cover.png`, browsers get the lighter file and social
  previews keep the original. To make one: [squoosh.app](https://squoosh.app), WebP, width 1440,
  quality 90 or more (soft gradients show bands below that). When you replace a picture, give
  both files a new name and change `image:`. Apps keep a preview picture by its address, so under
  the old name they would go on showing the old one.

## Search and AI answers

- `_includes/head.html` writes the description, canonical address, social cards, citation tags
  and structured data (the site, you, each article with its companion pages, breadcrumbs).
- `llms.txt` lists every article with its sections for AI search; `llms-full.txt` is the full
  text. Every section heading keeps a stable `#anchor`.
- Google Search Console and Bing Webmaster Tools: paste their codes under `webmaster_verify` in
  `_config.yml`, then submit `/sitemap.xml` there.

## What's where

- `_layouts/`: `default` (the frame), `post`, `annex` (companion pages), `page` (About),
  `redirect` (old addresses), `none` (plain text files).
- `_includes/`: `header`, `candle`, `footer`, `newsletter`, `meta` (the date line), `cover`,
  `plate-img` (a picture and its WebP), `toc` ("On this page"), `companions`, `head`,
  `analytics`, `plain-text` (for `llms-full.txt`), `kofi` (unused, see above).
- `index.html` is the home page, `tags/index.html` is Topics, `404.html` is "Page not found".
- `assets/favicon.svg` is the tab icon (it follows light and dark), `favicon.ico` the same for older
  browsers and `apple-touch-icon.png` the one for phone home screens.
- `assets/img/teos-codex.png` is the picture that shows when someone shares a page that has none of
  its own.

`theme: null` in `_config.yml` keeps GitHub's default theme out of the build; its stylesheet
would otherwise land on the same address as this one.
