---
sidebar_position: 32
---

# Marquee

The **Marquee** widget shows an endless running line of texts, icons or logos. Use it for the logos of your clients, an announcement or a few short highlights.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), since version 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

![A running line of texts with icons, faded out at both edges](/img/widgets/v5/marquee.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Marquee** in the **Media** or **Utility** category.

## Items

| Setting | What it does |
| --- | --- |
| **Text** | The text of the item. With an image, the text is not shown: it becomes the description of the image for screen readers. |
| **Media Type** | **None**, **Icon** or **Image**. An icon is shown before the text. |
| **Icon**, **Select Image** | The icon or the image, for example a logo. |
| **Link**, **Open in New Tab** | Optional. |

A few items are enough. The widget repeats them to fill the line.

## Motion

| Setting | Default | What it does |
| --- | --- | --- |
| **Loop Duration** | 40s | Time for all items to pass once. A higher number is slower. |
| **Direction** | Left | **Left** or **Right**. |
| **Pause on Hover** | On | Also pauses while a link in the line has the keyboard focus. |
| **Fade Edges** | On | Fades the items out at the left and right edges. |
| **Rotate** | 0deg | Tilts the whole line, for a ribbon look. |

## Item Style

| Setting | Default | What it does |
| --- | --- | --- |
| **Gap** | 48px | Space between the items. |
| **Separator Icon** | | Optional icon between the items. |
| **Font Styles**, **Color** | | |
| **Color Hover** | | For items with a link. |
| **Icon size** | 24px | |
| **Image Height** | 40px | All images get this height, so that logos line up. |
| **Grayscale Images** | Off | Shows images in gray, and in color when the mouse is over them. |

## Example: a line with logos

1. Add one item for each logo. Set **Media Type** to **Image** and choose the logo.
2. Write the name of the client in **Text**.
3. Turn on **Grayscale Images** and set the **Image Height**.

## Good to know

- Leave **Pause on Hover** on when the items have links, so that they are easy to click.
- Visitors who ask their device for less motion see all items standing still, on more than one line if needed.
