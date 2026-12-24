---
sidebar_position: 16
---

# Accordion Slider

The **Accordion Slider** widget shows a row of image panels. One panel is open with its details, the others wait as narrow columns. Use it for projects, services, places or a team.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), since version 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

![Three panels, the first one is open](/img/widgets/v5/accordion-slider.jpg)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Accordion Slider** in the **Media** or **Utility** category.

## Panels

Add one item to **Panels** for each image. Fields that you leave empty are not shown.

| Setting | What it does |
| --- | --- |
| **Title** | The heading of the panel, on the image. |
| **Meta**, **Subtitle** | A small line above and below the title. |
| **Bar Label** | Text on the left of the top bar, for example `Station`. |
| **Bar Status** | Text on the right of the top bar. It is hidden while the panel is narrow. |
| **Select Image** | The picture of the panel. |
| **Description** | Text below the image, only visible in the open panel. |
| **Stats** | Key figures, one per line, as `Label \| Value`. |
| **Link**, **Link Text**, **Open in New Tab** | A button in the open panel. Without a link text it says **View More**. |

Stats look like this:

```text
Forest age | 410 y
Protected area | 31 km²
```

The panels can also be filled with [Dynamic Content](../../astroid-pro/dynamic-content.md), for example one panel for each article of a category. Set the source in the **Advanced** tab of a panel.

## Layout

| Setting | Default | What it does |
| --- | --- | --- |
| **Height** | 640px | Height of the panels on wide screens. |
| **Visible Panels** | 3 | How many panels are shown at once. With more panels than this, the widget slides to reach the others. |
| **Open Panel Width** | 62% | Share of the width for the open panel. The closed panels share the rest. |
| **Gap** | 16px | Space between the panels. |
| **Open at Start** | 1 | Number of the panel that is open when the page loads. |

## Behavior

| Setting | Default | What it does |
| --- | --- | --- |
| **Open Panel On** | Click | **Click** or **Hover**. On touch screens a tap always opens the panel. |
| **Animation Duration** | 700ms | |
| **Autoplay** | Off | Opens the next panel by itself. It pauses while the mouse or the keyboard focus is on the widget. |
| **Interval** | 6 seconds | Time between two panels, with **Autoplay**. |
| **Navigation** | On | The previous and next buttons and the counter below the panels. |
| **Number the Panels** | On | Adds 01, 02, 03 and so on after the **Bar Label**. |

## Styles

- **Panel Style** has the **Background Color**, **Text Color**, **Line Color** and **Overlay Color**, the shade behind the title. **Dim Closed Panels** (45%) sets how much a closed image fades into the background color. **Border Radius** rounds the corners.
- **Text Style** has the **HTML Element** of the title (`h3` by default) and the fonts of the title, the labels and the description.
- **Button Style** has the style of the button and its **Icon**.

## Good to know

- When the widget has less than 768px of width, on a phone or in a narrow column, the panels are stacked like a normal accordion. A tap on the bar of the open panel closes it.
- Visitors can also swipe, or use the arrow keys when a panel has the keyboard focus.
- Screen readers skip the images, so write what matters in the title or the description.
- Visitors who ask their device for less motion see no animation and no autoplay.
