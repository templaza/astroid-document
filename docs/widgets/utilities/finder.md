---
sidebar_position: 29
---

# Finder

The **Finder** widget asks a few questions and suggests the product, service or plan that fits best.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.1. It works with **Astroid 4 and Astroid 5**.
:::

![The first question of a finder](/img/widgets/v5/finder.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Finder** in the **Utility** category.

## Set it up

1. Add the **Results** first. Give each one a **Short Name**, such as `basic`, `plus` or `premium`. Visitors do not see it.
2. Add the **Questions**. Write one answer per line, then a bar and the short names of the results it speaks for:

```text
Small garden | basic, plus
Large garden | plus
Swimming pool | premium:3
```

Each answer gives one point to its results. A number after the name makes the answer count more. The result with the most points is suggested. When two have the same points, the first one in your list wins.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Several Answers Possible** | Off | Set for each question. |
| **Number of Suggestions** | 1 | Up to 3. More than one is only shown when an answer speaks for it. |
| **Heading of the Result** | Our suggestion for you | |
| **Progress Bar** | On | |
| **Answers per Row** | 2 | On phones the answers are always below each other. |

Each result has a **Title**, a **Text**, an **Image** and a button. The **Link** of the button can be a page, or the name of a [Popup](./popup.md) with a form, such as `#quote`.

The answers stay in the browser of the visitor. In the front-end builder of Astroid 5 all questions and results are shown at once, so that you can see them while you edit.
