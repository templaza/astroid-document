---
sidebar_position: 19
---

# Horizontal Timeline

:::info Astroid Pro
The **Horizontal Timeline** widget is a Pro widget available in Astroid Pro.
:::

The **Horizontal Timeline Widget** displays your milestones on a horizontal line of dates and shows the content of the selected milestone in a sliding carousel below it. It is ideal for presenting company history, project roadmaps, product releases, or any series of events in chronological order while keeping the page compact.

![horizontal-timeline-preview.png](img/horizontal-timeline-preview.png)

How it works on the frontend:

- Each timeline item is displayed as a date label with a dot on the horizontal line.
- Clicking a date (or its dot) slides the carousel to that item. The active dot is highlighted with the **Active Dot Color**.
- Visitors can also use the **Previous / Next** arrows, or the **Left / Right** arrow keys when a date label is focused.
- When there are many items, the date bar scrolls horizontally and automatically keeps the active date centered.

The widget settings are organized into the following tabs: **General**, **Settings**, **Animation**, **Advanced**, and **Assignment**. This article focuses on the **General** tab, which contains all options specific to the Horizontal Timeline.

## General

The General section is where you create and manage the timeline content and control how the carousel behaves.

![horizontal-timeline-general.png](img/horizontal-timeline-general.png)

### Element Title

Defines the name of the widget element in the layout builder. Enter a descriptive name, for example: Company History, Product Roadmap, or Our Journey.

### Timeline Items

> Allows you to create and manage the events or milestones displayed in the timeline.

Click **Add Item** to create a new timeline entry. Each item in the list provides the following actions:

- **Drag handle** (↑↓): drag to reorder items. The order in the list is the order displayed on the timeline.
- **Edit** (gear icon): open the item configuration panel.
- **Duplicate**: create a copy of the item.
- **Delete**: remove the item.

![horizontal-timeline-add-item.png](img/horizontal-timeline-add-item.png)

The item configuration panel contains two tabs:

- **General** — Controls the item's content and appearance.
- **Advanced** — Configure the item content using dynamic content.

After editing an item, click **Apply Changes** to return to the item list.

#### Start Date

Sets the starting date and time of the item. The date is displayed as the item's label on the horizontal timeline, formatted according to the **Date Format** option in [Time Options](#time-options).

Available since 1.3.4: the start date can also come from Dynamic Content, so you do not have to enter it by hand.

If the value cannot be read as a date, it is not formatted. It is shown as text instead (HTML tags are removed). For example, with an older version of Astroid, Dynamic Content may give a text such as `Published: 29 December 2026` for a date. This text is also used as the label in the date navigation bar.

#### End Date

Sets the ending date and time of the item. When both Start Date and End Date are set, the label is displayed as a range, for example: `August 2024 ▸ October 2024`.

Available since 1.3.4: like the start date, the end date can also come from Dynamic Content. An end date that cannot be read as a date is shown as text in the same way as described for [Start Date](#start-date).

> If an event is a single milestone, leave End Date empty. If Start Date is empty, the item's **Title** is used as the label on the timeline instead.

#### Media Type

Determines the type of media displayed with the item: **None**, **Icon**, or **Image**.

- **Icon**: choose an **Icon Type** (Font Awesome, Astroid Icons, or Custom) and then select an icon from the library, or enter a custom icon class.
- **Image**: click **Select Image** to browse and select an image from the Joomla Media Manager. Use **Change Image** or **Clear** to replace or remove it.

#### Title

Defines the heading of the item. Example: Company's establishment.

#### Enable Animation

When the Title is a number (for example `2024` or `500`), enabling this option displays it as an animated counter. The following options appear when it is enabled:

- **Prefix**: a short text added to the number, such as `$`, `+`, or `K`.
- **Prefix Position**: displays the prefix **Before** or **After** the number.
- **Animation Speed**: the duration of the counting animation (1–10 seconds).

#### Meta

Adds short supplementary information to the item, such as a category, label, phase, or location. Examples: Phase 01, Product Launch, Headquarters.

#### Description

Provides detailed information about the item. The field includes a rich-text editor:

- **Editor**: provides a visual editing interface.
- **View Source**: allows you to view or edit the underlying HTML.

#### Link, Link Text, and Link Target

- **Link**: the destination URL of the item, for example `https://astroidframe.work`.
- **Link Text**: the text of the Read More button. The button is only displayed when both **Link** and **Link Text** are filled in.
- **Link Target**: determines where the link opens (Default, New Window, Parent Frame, or Full body of the window).

:::note
For security, item links with an unsafe scheme, such as `javascript:`, are not output. This also applies to a link that comes from a text custom field in Dynamic Content. Use a normal URL, for example one starting with `https://`.
:::

#### Enable Background Image

Enables a background image for the individual item. When enabled, the following options appear:

- **Background Image**: select an image from the Joomla Media Manager.
- **Background Repeat**: Inherit, No Repeat, Repeat Horizontally, or Repeat Vertically.
- **Background Size**: Inherit, Cover, or Contain.
- **Background Attachment**: Inherit, Scroll, or Fixed.
- **Background Position**: Inherit, Left Top, Left Center, Left Bottom, Right Top, Right Center, Right Bottom, Center Top, Center Center, or Center Bottom.

> Recommendation: Use **No Repeat**, **Cover**, and **Center Center** for most photographic backgrounds.

### Default Item

Sets the position of the item displayed when the page loads (1 = first item). For example, set it to `3` to open the timeline on the third milestone. If the value is greater than the number of items, the last item is displayed.

### Transition Speed

Sets the duration of the slide animation when switching between items, in milliseconds (100–2000 ms). The default value is `500` ms.

### Show Previous/Next Arrows

Shows or hides the Previous and Next arrow buttons on both sides of the carousel. The Previous arrow is disabled on the first item, and the Next arrow is disabled on the last item.

## Card Options

The Card Options section controls the appearance and layout of the content card of each item.

![horizontal-timeline-card.png](img/horizontal-timeline-card.png)

### Card Style

Sets the visual style of the card: Default, Primary, Secondary, Success, Danger, Warning, Info, Light, Dark, None, or Custom. When **Custom** is selected, you can set the **Text Color**, **Background Color**, and **Border** of the card.

### Card Size

Adjusts the inner spacing of the card: None, Default, Small, Large, or Custom. When **Custom** is selected, you can set your own **Padding**.

### Card Border Radius

Controls the shape of the card's corners: Rounded, Square, Circle, or Pill.

### Rounded Size

Sets the amount of rounding when **Rounded** is selected: X-Small, Small, Medium, Large, or X-Large.

### Media Position

Sets the placement of the media (icon or image) inside the card: Top, Left, Bottom, Right, or Inside.

### Media Width

Available when Media Position is **Left** or **Right**. Use the device switcher to select a screen size (from extra-extra-large to extra-small), then choose the width of the media column for that screen size: Inherit, 1/1, 1/2, 1/3, 2/3, 1/4, 3/4, 1/6, 5/12, 7/12, 1/12, or auto.

> Recommendation: Use `1/1` on small screens so the media stacks above the content on mobile devices.

### Vertical Align Middle

When enabled, the media and content are vertically centered against each other.

### Enable Grid Match

When enabled, the media and content columns are stretched to the same height.

### Hover Transition

Adds a transition effect to the card when a visitor hovers over it, such as Scale Up, Scale Down, Bob, Pulse, Push, Pop, Bounce In, Bounce Out, Rotate, Float, or Sink.

### Box Shadow and Hover Box Shadow

- **Box Shadow**: the shadow of the card in its normal state (Default, None, Small, Regular, or Large).
- **Hover Box Shadow**: the shadow of the card when hovered (Default, None, Small, Regular, Large, or Popup).

## Time Options

The Time Options section controls the appearance of the horizontal date bar.

![horizontal-timeline-time.png](img/horizontal-timeline-time.png)

- **Active Dot Color**: the color of the dot of the active item. You can set separate colors for **Light** and **Dark** mode.
- **Date Format**: the format of the date labels. Choose a predefined format, such as `Y` (2025), `F Y` (January 2025), `Y-m` (2025-01), or one of the Joomla date formats. Choose **Custom** to enter your own format using [PHP date format characters](https://www.php.net/manual/en/datetime.format.php), for example `Y-m-d` displays `2023-06-15`.
- **Font Styles**: customize the font family, font size, line height, font weight, letter spacing, text transform, and color of the date labels.
- **Time Style**: the color style of the date labels: Primary, Secondary, Success, Danger, Warning, Info, Light, Dark, None, or Custom. When **Custom** is selected, you can set the **Text Color** and **Background Color**.

## Icon Options

Available when items use the **Icon** media type.

- **Icon Size**: the size of the icon in pixels (1–300).
- **Color** / **Color Hover**: the icon color in normal and hover states.
- **Enable Icon Link**: when enabled, the icon links to the item's **Link**.

## Image Options

Available when items use the **Image** media type.

- **Choose Layout**: Classic or Image Overlay.
- **Image Fullwidth?**: stretches the image to the full width of its column.
- **Enable Image Cover**: the image fills its area and is cropped as needed. When enabled, the following options appear:
  - **Min Height**: the minimum height of the image area (1–600 px).
  - **Overlay**: the overlay type over the image: None, Color, or Gradient.
- **Border Radius** and **Rounded Size**: the corner style of the image.
- **Hover Effect**: the effect applied when hovering over the image (Default, Light Up, Flash, or Unveil).
- **Hover Transition**: the transition applied to the image on hover.

## Title Options

![horizontal-timeline-title-meta.png](img/horizontal-timeline-title-meta.png)

- **HTML Element**: the HTML tag of the item title (h1–h6 or div). The default is `h3`.
- **Font Styles**: customize the font family, font size, font weight, letter spacing, text transform, and line height of the title.
- **Margin**: the spacing around the title (Top, Right, Bottom, Left), configurable per device.

## Meta Options

- **Font Styles**: customize the typography of the meta text.
- **Margin**: the spacing around the meta text (Top, Right, Bottom, Left).
- **Meta Position**: displays the meta text **Before Title** or **After Title**.

## Content Options

- **Font Styles**: customize the font family, font size, font weight, line height, letter spacing, text transform, and color of the description.

## Read More Options

These options style the Read More button, which is displayed when an item has both a **Link** and a **Link Text**.

- **Styles**: Primary, Secondary, Success, Danger, Warning, Info, Light, Dark, Link, or Text.
- **Outline Style?**: displays the button with an outline instead of a solid background.
- **Button Size**: Default, Large, or Small.
- **Border Radius**: Rounded, Square, or Circle.
- **Button Margin Top**: the spacing between the button and the content above it (None, 1–5).
