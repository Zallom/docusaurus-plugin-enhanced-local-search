---
title: "Ranking"
sidebar_position: 9
---

A search of one word is ranked criterion after criterion, like Algolia, rather than by a single additive score:

1. category priority, when set (the [current category](./contextual-priority.md) first);
2. number of query words found;
3. words found without typos;
4. `priority` of [custom entries](./custom-entries.md);
5. where they are found: page title or sidebar label, then section heading, then text;
6. exact words before prefixes and typos (synonyms count as exact);
7. precision: a title fully covered by the query ranks above a longer one;
8. a BM25 relevance score, only to break ties.

A search of several words ("someone deleted all my channels") is ranked by page:

- a rare word counts more than a common one, so "deleted" outweighs "all";
- a page adds up what its sections find, and its best section counts most;
- titles, sidebar labels, keywords and headings weigh more than the text;
- category priority and `pageBoosts` become weights: they favor a page, but a page that answers the question better still comes first;
- a custom entry only shows up when it matches every word.

When no section contains every word, the search says so. When nothing matches, it suggests the closest spelling found in your site.

## Words your readers use

The search is lexical: a page about moderation is not found with "mute" if the word is not in it. Add the words your readers would type to the page's front matter. They are searched like a title and never shown:

```md
---
title: Server backups
keywords: [restore, deleted channel, rollback, undo]
---
```
