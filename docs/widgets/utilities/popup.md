---
sidebar_position: 27
---

# Popup

The **Popup** widget opens a window on a click, after some time, while scrolling or when the visitor is about to leave. Use it for a newsletter, an offer or a form.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.1. It works with **Astroid 4 and Astroid 5**.
:::

![A popup with an image and a text](/img/widgets/v5/popup.jpg)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Popup** in the **Utility** category.

## Content

| Setting | What it does |
| --- | --- |
| **Popup Title**, **Show Title** | Screen readers announce the title, also when it is not shown. |
| **Image** | Shown above the content or beside it. |
| **Content Type** | **Text**, or **Sub-Layout** to show a saved sub-layout, for example with a [Form Builder](./formbuilder.md) widget. |

## Opening

| Setting | What it does |
| --- | --- |
| **Open the Popup** | **On a click**, **After a time**, **While scrolling** or **When the visitor is about to leave**. |
| **Name for Links** | A word such as `offer`. Every link to `#offer`, in a menu, a button or an article, then opens this popup. |
| **Button Text**, **Button Style** | The button that opens the popup. Leave the text empty if only your own links open it. |
| **Wait**, **Part of the Page** | When the popup opens by itself. |

"About to leave" is noticed when the mouse moves out of the top of the page, so it does not work on phones.

## Frequency and Dates

| Setting | Default | What it does |
| --- | --- | --- |
| **Show Again** | After some days | After some days, on the next visit or on every page view. The browser of the visitor remembers it. No data is sent. |
| **Days** | 7 | |
| **Show from** | | Before this time the popup does not open by itself. |
| **Show until** | | After this time the popup and its button are not on the page. |

## Widget Styles

Choose the **Position** (center, full screen, a bottom corner or a bar at the bottom), the **Width**, the **Padding** and the colors. In the center and on the full screen the page behind waits until the popup is closed. In the other positions it stays usable.
