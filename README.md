# Homepage

## Languages

Japanese pages are served at `/`, `/research/`, `/projects/`, and
`/activities/`, relative to the configured `baseurl`. English pages use the
same paths under `/en/`. The header switches between corresponding pages
without JavaScript. The previous `/products/` and `/en/products/` URLs
redirect to Projects in the same language.

When updating content, update both sets of data:

| Content | Japanese | English |
| --- | --- | --- |
| Profile, publications, activities | `_data/home/*.yml` | `_data/en/home/*.yml` |
| Products | `_data/products.yml` | `_data/en/products.yml` |
| Interface labels | `_data/locales.yml` → `ja` | `_data/locales.yml` → `en` |

Images and external links are shared. English translations of Japanese
publication titles are provided for readability. The linked papers remain
in their original language.
Product periods begin with the four-digit year to support the year summary.

New translated page pairs need matching `translation_key` values and their own
`lang`, `locale`, and permalink in front matter. To verify both versions locally:

```sh
bundle exec jekyll serve
# Open http://localhost:4000/homepage/ and http://localhost:4000/homepage/en/
```

## Home overview

Home shows short publication citations and highlights from the activity
records. Use `short_venue` for a compact citation and the optional
`short_title`, `short_description`, `short_period`, and `short_award` fields
when an activity needs shorter wording. Hackathons with an `award` appear
on Home. Research and Activities show the full records.

Conference attendance is stored in the Tech Events section's `attendance`
list in both activity data files. It has its own section on Activities.

## OSS contributions

Both Activities pages render `_includes/oss.html` from the shared
`_data/oss.yml`. Projects appear in data order between Hackathons & Contests
and Tech Events.
Japanese and English summaries and item titles live together in this file.
Interface labels are under `oss` in `_data/locales.yml`.

Add contributions to `items` with `type: issue` or `type: pr`, `number`,
`status: open`, `merged`, or `closed`, and translated `title` values. Keep the
original GitHub title in `github_title` for link tooltips. Counts and GitHub
links are derived from these items. The disclosure for each project lists
all of its issues and PRs. Repository links use the shared
`portfolio-links.html` include and each project’s `links` data.
The Pages workflow refreshes stars, statuses, original GitHub titles, merge
timestamps, and check dates before **every** production build. It runs on pushes
to `main`, manually, and at 03:17 UTC (12:17 JST) on odd-numbered days: usually
48 hours apart, with a 24-hour gap from the 31st (or February 29th) to the
next month's 1st.
The updated YAML exists only in the runner; no OSS update commits are created.
API or validation failures stop deployment and preserve the published site.
The browser receives static HTML and makes no GitHub API calls.

Translated summaries/titles, project order, links, and custom fields stay
hand-edited. Write summaries without changing state claims; the existing
localized badges show current status. New contributions still need manual
registration. Tracked metadata is a fallback for offline local builds; dates
remain internal and are not displayed on the site.

Setup requires **Settings → Pages → Build and deployment → Source → GitHub
Actions**, replacing the previous `main` branch publishing mode. Then run
**Actions → Deploy Pages with fresh OSS metadata → Run workflow → main**.
See [OSS maintenance and deployment](docs/oss-contributions.md) for tests,
failure handling, and contribution registration.

## Cosmos page

Cosmos and the legacy `/ascii/` routes are temporarily excluded from the build in
`_config.yml`. To restore them, remove those exclusions and add `cosmos.html`
back to `minima.nav_pages`.

`/cosmos/` and `/en/cosmos/` (the header's **Cosmos** tab) show the Home and
Products data as a cross-media-bar menu, like a handheld game console's home
screen:

- **Horizontal row: categories** – Profile, Research, Publications, each
  activity section, OSS, Products, and Site (back to the standard site and the
  other language). The selected category stays in a fixed column; its colour
  tints the animated light waves behind the menu.
- **Vertical column: items** of the selected category. The selected item sits
  just below the category icon; earlier items move above the row and fade out.
- **Detail sheet** – choosing an item slides its full details in from the right.
  Link items (GitHub, Site, …) open their link directly.

Controls: ←/→ category, ↑/↓ item (Home/End, PageUp/PageDown), Enter to open,
Esc or ← to close the sheet. The mouse wheel moves through items (horizontal or
Shift+wheel through categories); a first click selects an item and a second
opens it. On touch screens, swipe horizontally for categories and vertically for
items. The URL hash follows the category (`/cosmos/#publications`), and item ids
such as `#product-3` open with that item selected.

| Part | File |
| --- | --- |
| Markup | `_includes/cosmos.html`, `cosmos-items.html`, `cosmos-icon.html` |
| Category colours and icons | `_data/cosmos.yml` |
| Layout | `_layouts/cosmos.html` |
| Positioning, input and animated background (vanilla JS, Canvas 2D) | `assets/js/cosmos.js` |
| Styles | `_sass/portfolio/_cosmos.scss` |
| Labels | `_data/locales.yml` → `cosmos` |

A new activity section appears automatically as a category; give it an entry in
`_data/cosmos.yml` to choose its colour and icon, otherwise it gets a colour
from `fallback` and a generic icon. Nothing needs building.

Without JavaScript, every category, item and detail is shown as one readable
page. With `prefers-reduced-motion`, the background is a still image and
movement is instant. The old `/ascii/` URLs redirect to the Cosmos pages.

## Language Globe

The Language Globe data and renderer are retained alongside the word cloud
generator. The globe uses the same Japanese corpus and TF-IDF weights.

| Part | File |
| --- | --- |
| Data generator | `scripts/generate_language_globe.py` → `_data/language_globe.json` |
| Multilingual expressions and concepts | `scripts/language_globe_lexicon.yml` |
| Renderer | `assets/js/language-globe.js` |

To regenerate the globe data locally, run the following command.

```sh
.venv/bin/python scripts/generate_language_globe.py
```

## TF-IDF word cloud

The image at `assets/images/wordcloud/tfidf-wordcloud.png` is generated from the
Home page's data in `_data/home/` (`profile.yml`, `publications.yml`,
`activities.yml`). Each section is treated as a document, Japanese nouns are
extracted with Janome, and the terms are weighted with TF-IDF before rendering.
The maximum section-level TF-IDF is used as each word's final weight, so summing
sections does not undo IDF's suppression of broadly repeated terms. From
publications, only titles are used; author and venue metadata never enters the
tokenizer. Profile facts marked `private: true` are excluded as well.

GitHub Actions regenerates and commits the image and `_data/language_globe.json`
whenever the Home data, the products, the lexicon, or a generator changes. To regenerate it locally:

```sh
python3 -m venv .venv
.venv/bin/pip install -r requirements-wordcloud.txt
curl --fail --location \
  --output /tmp/LINESeedJP-Bold.ttf \
  https://raw.githubusercontent.com/google/fonts/main/ofl/lineseedjp/LINESeedJP-Bold.ttf
.venv/bin/python scripts/generate_wordcloud.py --font /tmp/LINESeedJP-Bold.ttf
```

The workflow downloads LINE Seed JP from the Google Fonts repository and uses
it for the word cloud. You can also set `WORDCLOUD_FONT_PATH` instead of
passing `--font`. LINE Seed JP is distributed under the SIL Open Font License 1.1.
