---
title: Search
description: Filter every space as you type, and open Omarchy actions, apps, and saved commands with >.
---

Type anywhere in the menu. Megamenu filters bookmarks and commands across **all spaces**. Matches from another space show up in their own column, next to Omarchy system actions and installed `.desktop` applications.

The same query also matches [notes](/notes/) by title, file name, or badge. Choosing a match opens that note. Use `#` mode to search note contents.

Actions use the names you already see in Omarchy, such as `Style › Theme`, `Style › Background`, `System › Lock`, `Trigger › Capture › Screenshot`, and `Setup › Monitors`.

## The `>` view

Start the query with `>` to open a full-width list of Omarchy actions, applications, and saved commands:

```text
> theme
> ghostty
> restic
```

From that list, launch with `Enter`, or pin an action or app into a Megamenu category.

## Search note contents

Start a query with `#` to show only notes. Titles, filenames, and badges are searchable immediately. Enable **Search note contents with #** in **Settings** to build a local index of Markdown files in your configured folders. Try `# insulation` or `# "roof insulation"`. You can rebuild or delete the index in Settings.

## Web search

Press `Enter` on `? linux omarchy` to open the default search engine, initially DuckDuckGo. Use `?gh quickshell` for GitHub or `?aw bluetooth` for ArchWiki. Type `?` on its own to list available services. In **Settings → Web search**, choose a default service and browser or add your own service. Its HTTPS URL needs one `{query}` placeholder after the hostname.

## Ranking

Search settings let you enable fuzzy matches and local learning from selected results. You can clear the learned selections. Web queries stay out of that history.

## Frequent

Open Megamenu with an empty search field and a **Frequent** strip lists the bookmarks, apps, and commands you launch most often, ranked by launch count. Slots `1`–`6` still launch the orbit while that field is empty.
