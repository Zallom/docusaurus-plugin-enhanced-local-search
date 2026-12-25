# Changelog

## Unreleased

- Searches of several words are ranked by page. Rare words count more than common ones and the sections of a page add up, so a question typed in plain language finds the page that answers it. Category priority becomes a weight in that case; it stays the first criterion for a single word.
- The sidebar label of a page (`sidebar_label`) is searched like its title. It is no longer repeated in the breadcrumbs of the result.
- The `keywords` of a page's front matter are searched like its title: use them for the words your readers type.
- New `pageBoosts` option to lower or raise some pages, such as a changelog.
- A custom entry no longer comes first when the search is only the beginning of one of its keywords ("ban" and "banner"), and only answers a sentence when it matches every word.
- More French and English stop words.
- Fixed: the blog archive page was indexed. Docusaurus gives it no specific class, so any blog page that is not a post is now treated as a listing and skipped.
- npm description and keywords reworded; the package homepage points to the live demo.

## 1.2.0

- Custom entries accept `standalone: true`: the entry stays a separate result even when its `url` is an indexed page, instead of giving its keywords to that page. Useful for a quick link on top of the results while the page itself is indexed in its own category.
- Fixed: a content selector matching several elements is now skipped. A page with feature cards in `<article>` tags was indexed from its first card only; its `<main>` is now used.
- Fixed: a `<br>` in a page title or a section heading now counts as a space ("a bot:<br>your partner" was indexed as "a bot:your partner").

## 1.1.3

- Fixed: recent searches were shared by every locale, so switching language listed pages (titles and links) of the previous one. They are now kept per locale; the lists saved by earlier versions are left aside.

## 1.1.2

- Fixed: `--lsearch-*` variables redefined on `:root` in a site's CSS were ignored, because the plugin's defaults were loaded after it with the same specificity. The defaults now use `:where(:root)`, so the site always wins.

## 1.1.1

- New `--lsearch-text-offset` CSS variable: moves the text of the search fields down, for fonts whose letters sit above the middle of their box (the text then looks higher than the magnifier icon).

## 1.1.0

- **Contextual priority**: the category of the page where the search is opened is listed first (`contextualPriority`, on by default). `SearchHero`, `SearchInput` and `openSearch()` accept a `context` to choose it.
- Categories accept an `id`, and `match` is now optional: a category without `match` groups custom entries and can keep them on top.
- Custom entries are found by their title and keywords only; their description is displayed but no longer matches queries.
- Fixed the published types of `tokenize`, `highlight` and `snippet` in `@theme/SearchEngine`.

## 1.0.0

First release: ⌘K modal, navbar and footer bar, hero search bar, search page, typo-tolerant ranking, custom entries, OpenSearch and `SearchAction`, UI in the 30 languages supported by Discord.
