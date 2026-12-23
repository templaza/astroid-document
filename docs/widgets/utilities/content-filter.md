---
sidebar_position: 31
---

# Content Filter

The **Content Filter** widget adds buttons and a search field that filter an [Articles](../joomla/articles.md) or [Grid](./grid.md) widget without loading the page again.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.2.
:::

:::warning[Filter buttons: Astroid 5 only]
The buttons for tags, categories and filter labels work only with **Astroid 5** or newer. With Astroid 4 the widget shows only its search field, so turn on **Search Field** there.
:::

![Filter buttons and a search field above a grid](/img/widgets/v5/content-filter.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Content Filter** in the **Utility** category.

## Set it up

1. Put **Content Filter** above the Articles or Grid widget. It filters the next one on the page.
2. Give the items something to filter by (Astroid 5 only):
   - Articles use their Joomla **tags** or their **category**.
   - Grid items use their **Filter Labels**. Separate them with a comma, for example `Kitchen, New`.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Filter by** | Tags | **Tags** and **Category (articles only)** need Astroid 5. With Astroid 4 use **Search field only**. |
| **Text of the first Button** | | The button that shows everything. |
| **Show the Number of Items** | Off | |
| **Search Field** | Off | Filters by the text of the items. Accents do not matter. |
| **ID of the Widget** | | To filter another widget than the next one, enter its **Custom ID**. |

The filter works on the items that are on the page. It does not look at articles on other pages of a list.
