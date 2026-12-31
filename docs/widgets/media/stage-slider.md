---
sidebar_position: 17
---

# Stage Slider

The **Stage Slider** widget is a full-width hero made of photo panels. The open panel shows its headline, text, facts and a button. The other panels stand next to it as tall photo tabs with an upright label, and a click opens them. Use it at the top of a page for seasons, destinations, rooms, services or projects.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md). Available since version 1.3.4. It works with **Astroid 4 and Astroid 5**.
:::

![Four panels, the first one is open with a headline, a text, a button and three figures](/img/widgets/v5/stage-slider.jpg)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Stage Slider** in the **Media** or **Utility** category.

The widget fills the width of its column. For a hero from edge to edge, put it in a section with the **Section Layout** set to **Without Container**.

## General

| Setting | What it does |
| --- | --- |
| **Accessible Name** | A short name of the slider for screen readers, for example `Our four seasons`. It is not shown on the page. |
| **Use as Page Heading** | Also outputs the name as a hidden `h1` for search engines. Turn it on when the slider is the hero of the page and nothing else is the `h1`. The switch appears when the name is filled in. |
| **Panels** | One item for each panel, see below. |

## Panels

Add one item to **Panels** for each photo. Two to six panels look best. Fields that you leave empty are not shown.

| Setting | What it does |
| --- | --- |
| **Title** | The headline of the open panel. |
| **Tab Label** | The short name on the closed panel, for example `Spring`. Without it the title is used. |
| **Meta** | A small line above the title. |
| **Select Image** | The photo of the panel. Use a wide photo, it is cut to the shape of the panel. |
| **Image Description** | Alternative text of the photo. Leave it empty when the photo is only decoration. |
| **Image Focus** | The part of the photo that stays in view when it is cut: **Center**, **Top**, **Bottom**, **Left** or **Right**. |
| **Description** | The text below the title. |
| **Facts** | Key figures next to the text, one per line, as `Label \| Value`. Three or four read best. |
| **Link**, **Link Text**, **Open in New Tab** | A button below the text. Without a link text it says **View More**. |

Facts look like this:

```text
a night | From €96
lambs last year | 41
sunrise in April | 6:10
```

The panels can also be filled with [Dynamic Content](../../astroid-pro/dynamic-content.md), for example one panel for each article of a category. Set the source in the **Advanced** tab of a panel.

:::note
Links in the panels are checked before they are output. A link with an unsafe scheme such as `javascript:`, `data:` or `vbscript:` is not output. This also applies to links that come from Dynamic Content, for example from a text custom field.
:::

## Layout

| Setting | Default | What it does |
| --- | --- | --- |
| **Height** | 760px | Height of the stage on wide screens. |
| **Fit the Screen Height** | On | Makes the stage as tall as the screen, less the **Screen Offset**. It never gets taller than the **Height**. |
| **Screen Offset** | 80px | Space to leave free on the screen, usually the height of your header. |
| **Open Panel Width** | 76% | Share of the width for the open panel. The closed panels share the rest and always keep room for their label. |
| **Gap** | 0px | Space between the panels. |
| **Border Radius** | 0px | Rounds the corners of the panels. |
| **Open at Start** | 1 | Number of the panel that is open when the page loads. |
| **Tab Label Position** | Bottom | Where the upright label sits on a closed panel: **Top** or **Bottom**. |
| **Number the Tabs** | Off | Shows 01, 02, 03 and so on next to each label. |

![Six panels with a gap, round corners, numbers and labels at the top](/img/widgets/v5/stage-slider-autoplay.jpg)

## Behavior

| Setting | Default | What it does |
| --- | --- | --- |
| **Open Panel On** | Click | **Click** or **Hover**. Hover works with a mouse only. On touch screens a tap always opens the panel. |
| **Animation Duration** | 900ms | How long a panel takes to open. |
| **Zoom the Photo** | On | The photo settles from a slight zoom while its panel opens. |
| **Autoplay** | Off | Opens the next panel by itself and shows a pause button. It waits while the mouse or the keyboard focus is on the slider. |
| **Interval** | 7 seconds | Time between two panels, with **Autoplay**. |
| **Progress Line** | On | A thin line at the bottom of the open panel that fills until the next panel opens, with **Autoplay**. |

## Styles

- **Stage Style** has the **Background Color**, **Text Color**, **Accent Color** and **Overlay Color**, each for the light and the dark color mode. The background shows while the photos load and behind the text on narrow screens. The accent is used for the progress line and for the mark of the open tab on narrow screens. **Dim Closed Panels** (40%) sets how strongly the overlay covers a closed photo, **Shade Behind the Text** (75%) how strongly it rises from the bottom of the open panel.
- **Text Style** has the **HTML Element** of the title (`h2` by default) and the fonts of the title, the description, the labels and the figures.
- **Button Style** has the style of the button and its **Icon**. The first style, **Solid (widget colors)**, uses the text and background colors of the stage.

## Good to know

![On a tablet the facts are below the text. On a phone the photo is on top, then a row of tabs, then the text](/img/widgets/v5/stage-slider-responsive.jpg)

- Below 1100px of width the facts move from the side to a row under the text.
- When the widget has less than 768px of width, on a phone or in a narrow column, the photo is on top, the tabs are a row below it and the text comes last. From six panels on, the tabs take two rows.
- Visitors can use the arrow keys, **Home** and **End** when a tab has the keyboard focus, and swipe on a phone.
- Visitors who ask their device for less motion see no animation and no autoplay.
- Links in the panels are checked, and links with unsafe schemes such as `javascript:` are not output (see [Panels](#panels)).
- The widget differs from the [Accordion Slider](./accordion-slider.md): that one is a row of cards with a top bar, this one is a hero without borders where the closed panels are the navigation.
- For developers: when another panel opens, the widget fires the event `astroid:stage-slider:change` on its root element `.as-stage-slider`. `event.detail.index` is the number of the panel, counted from 0. A template can use it, for example, to change colors with the panel.
