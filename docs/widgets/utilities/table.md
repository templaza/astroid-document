---
sidebar_position: 23
sidebar_class_name: badge-astroid-5
description: "Astroid 5 only. How to use the Table widget."
---

# Table

The **Table** widget turns cells copied from Excel or Google Sheets, or CSV text, into a table that stays readable on phones.

:::warning[Astroid 5 only]
This widget works only with **Astroid 5** or newer. If you use Astroid 4 or older, you will not find it in the Layout Builder.
:::

![A table of plans with a highlighted column](/img/widgets/v5/table.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Table** in the **Utility** category.

## Fill the table

Copy the cells in Excel or Google Sheets and paste them into **Table Data**. You can also write CSV, with one row per line:

```csv
Plan,Starter,Team,Business
Users,1,10,Unlimited
Support,Email,"Email, chat",Phone
```

Put a cell that has a comma in it in quotes. Simple HTML, such as links, bold text and icons, is allowed in cells. Scripts are removed.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Caption** | | A short text below the table that says what it shows. |
| **First Row is a Heading** | On | |
| **First Column is a Heading** | Off | |
| **On Phones** | Scroll sideways | On screens narrower than 768px, **Show each row as a card** puts the cells below each other. |
| **Lines** | Between rows | Between rows, around all cells or none. |
| **Striped**, **Highlight Row on Hover**, **Compact** | Off | |
| **Cell Alignment** | Start | Alignment of all columns after the first one. |
| **Highlighted Column** | 0 | Number of the column to highlight, for example the recommended plan. |
