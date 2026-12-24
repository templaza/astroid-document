---
sidebar_position: 22
sidebar_class_name: badge-astroid-5
description: "Astroid 5 only. How to use the Counter widget."
---

# Counter

The **Counter** widget shows numbers that count up when they scroll into view, for example customers, projects or years of experience.

:::warning[Astroid 5 only]
This widget works only with **Astroid 5** or newer. If you use Astroid 4 or older, you will not find it in the Layout Builder.
:::

![Three numbers with icons and titles](/img/widgets/v5/counter.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Counter** in the **Utility** category.

## Counter Items

| Setting | Default | What it does |
| --- | --- | --- |
| **Value** | 100 | The number to count to, without a thousands separator. Use a point for decimals, for example `4.9`. |
| **Start Value** | 0 | The number to start from. Use a number higher than the value to count down. |
| **Prefix**, **Suffix** | | Text before and after the number, for example `$` or `%`. |
| **Icon**, **Title**, **Description** | | Shown with the number. |

## General settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Duration** | 2000ms | How long the numbers count. With `0` they appear at once. |
| **Thousands Separator** | On | Writes 1250 as 1,250, with the separator of the site language. |
| **Grid Options** | 3 columns on large screens | Columns and gutters for each screen size. |

The final number is always in the page, for search engines and screen readers. Visitors who ask their device for less motion see it without counting.

To show a value as a part of a whole, use [Progress](./progress.md) or [Pie Progress](./pie-progress.md).
