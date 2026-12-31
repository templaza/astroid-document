---
sidebar_position: 25
description: "How to use the Steps widget: layouts, step markers, marker styles and the connecting line with scroll progress. Available from Astroid 4.0.3."
---

# Steps

The **Steps** widget explains how something works in numbered steps, for example how an order or a project goes. The steps can be shown in a row, in a column, or alternating on the two sides of a line.

:::note[Available since Astroid 4.0.3]
The Steps widget is available from **Astroid 4.0.3**. If you use an older version, you will not find it in the Layout Builder. After updating, click **Clear Cache** in Template Options.
:::

![Three numbered steps in a row](/img/widgets/v5/steps.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Steps** in the **Utility** category.

## Steps

Each step is one item of the widget. A step has:

- **Marker:** a number, a label, or an image. The marker is the circle at the start of the step.
- **Title:** the heading of the step.
- **Text:** a short description of the step.

An image marker is cropped to a circle and fills the whole marker.

<!-- TODO: screenshot of the step items in the widget editor -->

## Layouts

The layout sets how the steps are placed on the page:

| Layout | What it looks like |
| --- | --- |
| **In a row** | The steps stand next to each other, with the same width. On small screens they are shown below each other. |
| **Below each other** (column) | The steps are shown below each other on every screen. |
| **Alternating** | The steps are placed alternately on the two sides of a line. |

Three to five steps fit best in a row. Use a column for more.

<!-- TODO: screenshot of the alternating layout -->

## Marker styles

The number style sets how the marker looks:

| Style | What it looks like |
| --- | --- |
| **Filled** | A circle filled with the step color, with the number in the number color. This is the default. |
| **Outline** | A circle with a border in the step color and a transparent inside. The number uses the step color. |
| **Plain** | No circle and no border, only the number (or label) in a larger size, in the step color. |

## Connecting line and progress

When the line is on, a thin line connects the end of one marker to the start of the next one. There is no line after the last step.

The line can also show progress while the visitor scrolls:

- The part of the line that the page has scrolled past is filled with the step color.
- Steps that are not reached yet look dimmed: the marker has a border in the line color and no fill, and an image marker is shown in gray with less opacity.
- When the visitor scrolls on, each step changes to its normal look as it is reached.

:::note
The progress fill is off for visitors who ask for reduced motion in their system settings. It is also off when JavaScript does not run. In both cases the line is not filled and every step looks reached.
:::

## Widget Styles

| Setting | Default | What it does |
| --- | --- | --- |
| **Layout** | In a row | In a row, below each other, or alternating on a line. See [Layouts](#layouts). |
| **Alignment** | Start | Start or center, for steps in a row. |
| **Number Style** | Filled circle | Filled, outline or plain. See [Marker styles](#marker-styles). |
| **Number Size** | 48px | The size of the marker. |
| **First Number** | 1 | Use another number to continue the steps of a widget above. |
| **Line between the Steps** | On | Shows the connecting line. See [Connecting line and progress](#connecting-line-and-progress). |
| **Circle Color**, **Number Color**, **Line Color** | | The colors of the marker, of the number or label in it, and of the line. |
