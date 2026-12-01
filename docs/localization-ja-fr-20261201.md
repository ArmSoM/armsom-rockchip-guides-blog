# Japanese and French rollout — 2026-12-01

Status: validation passed; the user approved publication on 2026-12-01. Further language editing remains pending.

The user expanded the initial homepage, interface and NPU-guide phase to all remaining public article pages. Japanese and French now each contain 609 article topics: the previously completed NPU guide plus 608 additional translations per language. English, Russian and German each contain 607 articles; Chinese contains 609. The two Chinese-only RK3668/RK3688 outlook articles have Japanese and French counterparts, without invented English, Russian or German counterparts.

## Coverage

- Localized homepages, shared navigation, contact panels, product descriptions, article metadata labels, article TOCs and resource panels.
- All article-library pages, including 68 pagination pages per language, category/product filters, sorting and search.
- Five learning paths in each new language, linking to actual translated pages.
- Article text, titles, summaries, headings, tables and image descriptions. Code blocks and identifiers are preserved. Original-language technical figures and existing sharing artwork are retained; the NPU getting-started article has localized Japanese/French diagrams from the initial phase.
- Internal article links use the translated counterpart. Original heading IDs remain stable so section links continue to work.
- Explicit permalinks in 18 older source articles are rewritten to the corresponding language prefix, avoiding collisions with English output. A missing PLL editorial-note target is restored. An accidental one-row table caused by an unescaped shell pipe is corrected in the Japanese/French multicore guide.

## Translation quality and review boundary

The additional 1,216 files are machine-assisted translations, not a claim of complete human translation or paragraph-by-paragraph technical review. Their front matter records `translation_status: draft` and `translation_method: machine-assisted; editorial review pending`; these fields describe editorial review status, not page visibility. Targeted editorial corrections cover product introductions, compatibility limits, negative statements, engineering terminology and broken Markdown. The user approved publication after the preview and this review boundary were disclosed; further language editing remains pending.

Source code, source facts and existing qualification statements are carried forward. No new board tests, benchmarks or release-support guarantees were added. Automated negative-statement, artifact and structure checks are useful diagnostics; they cannot prove semantic correctness of every translated sentence.

## Routing, search and indexing

`_data/locales.yml` defines all six locales. Article language switching resolves an actual counterpart; if none exists, it links to that language's homepage. Canonical URLs are self-referencing. Hreflang lists only existing counterparts, with English as `x-default` where an English counterpart exists. The sitemap includes all generated public article and navigation pages.

The library fetches `/search-index/<language>.json` rather than the combined six-language index. The combined index remains available. Search normalizes full-width characters and French accents, including `œ`. Each localized index contains only its own language's articles.

The local preview binds to `127.0.0.1:4057` and sends `X-Robots-Tag: noindex, nofollow`. This header belongs only to the local preview server. Preview validation did not deploy production or request search-engine indexing; publication was subsequently authorized on 2026-12-01.

## Validation

- Full Jekyll build passed.
- Source comparison passed for 1,216 additional translations: 21,118 fenced code blocks, 72,874 Markdown table rows and 6,132 image references; original heading levels, inline code, product metadata and link destinations were checked.
- Rendered checks passed for 4,068 public page variants: language, canonical, counterpart hreflang, sitemap, localized search indexes, links, image paths and section anchors.
- Browser checks passed for 56 desktop/mobile page cases (1440 and 390 pixels), including search/reset, accented/full-width queries, pagination, language navigation, TOCs, image samples and contact panels.
- Product identity checks passed for all six article collections.

One unchanged French source line is intentionally a list of technical filenames and reference URLs. It is not untranslated prose. See `localization-ja-fr-20261201-validation.json` for the measured counts and results.

## Preview

- Japanese: http://127.0.0.1:4057/ja/
- French: http://127.0.0.1:4057/fr/
- Japanese library: http://127.0.0.1:4057/ja/library/
- French library: http://127.0.0.1:4057/fr/library/

The existing English, Chinese, Russian and German NPU-guide changes are preserved and included in the approved release.
