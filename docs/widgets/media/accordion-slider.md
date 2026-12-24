---
sidebar_position: 30
---

# Accordion Slider

The **Accordion Slider Widget** displays a row of image panels that works partly as a carousel and partly as an accordion. One panel is open at a time and shows its full content. The other panels stay narrow. On phones, the panels stack.

:::info[Pro Feature]
This widget is available in the **Astroid Pro** version only. If you are using the free version, consider [upgrading to access this feature](https://astroidframe.work/pricing).
:::

**Available since Astroid Pro 1.3.2.**

<!-- TODO: screenshot -->

---

## 🚀 How to Add the Widget

1. Open your **Template Layout** in the Astroid backend.
2. Click **Add Widget** where you want the slider to appear.
3. Choose **Accordion Slider** from the widget list.
4. Add your panels in the items list (see [Panel Items](#-panel-items)).
5. Save the layout and adjust the widget settings.

:::note
If the widget has no items, nothing is displayed on the page.
:::

---

## 🖼 Panel Items

Click **Add Item** to insert a new panel. Each item has the following fields:

| Field | Description |
|-------|-------------|
| **Title** | Main heading of the panel |
| **Meta** | Small text, such as a category or a date |
| **Subtitle** | A secondary line of text for the panel |
| **Bar label** | Short label for the panel |
| **Status** | A short status text for the panel |
| **Image** | The image shown in the panel |
| **Description** | A short summary or introduction |
| **Stats** | Key figures, one per line, in the format `Label \| Value` |
| **Link** | URL the panel links to |
| **Link text** | Text of the link button (for example, "Read More") |
| **Open in new tab** | Open the link in a new browser tab |

Example for the **Stats** field:

```text
Area | 120 m²
Rooms | 4
Year | 2024
```

### Dynamic Content

The item fields support **Dynamic Content**. You can fill the fields, such as the title, image or link, with values from your Joomla content, for example an article title.

:::note
Links that start with `javascript:`, `data:` or `vbscript:` are not accepted. The panel is then shown without a link.
:::

---

## 📐 Layout Options

| Option | Description | Range / Default |
|--------|-------------|-----------------|
| **Height** | Height of the panel row, in pixels. | 300–1200 px, default 640 |
| **Visible panels** | Number of panels shown in the row at the same time. If you add more items than this, the extra panels are reached with the navigation. | 2–8, default 3 |
| **Open panel width (%)** | How much of the row the open panel takes. The other panels share the remaining space. | 30–90 %, default 62 |
| **Gap** | Space between the panels. | 0–60 px, default 16 |
| **Start panel** | The panel that is open when the page loads, counted from 1. | 1–20, default 1 |

:::tip
The number of visible panels and the start panel cannot be higher than the number of items you added.
:::

---

## ⚙️ Behavior Options

| Option | Description | Range / Default |
|--------|-------------|-----------------|
| **Trigger** | How a visitor opens a panel: **Click** or **Hover**. | Click |
| **Speed** | Duration of the open/close animation, in milliseconds. | 200–2000 ms, default 700 |
| **Autoplay** | Switch panels automatically. | Off |
| **Interval** | Time between automatic changes, in seconds. Only shown when **Autoplay** is on. | 2–20 seconds, default 6 |
| **Navigation** | Show or hide the navigation controls. | On |
| **Numbering** | Show or hide the numbering of the panels. | On |

<!-- TODO: screenshot -->

---

## 🎨 Panel Style

- **Panel dim**: Controls how much the panel images are dimmed. Use a value from 0 to 100 (default 45).
- **Panel radius**: Rounds the corners of the panels, in pixels (default 0, which means square corners).

---

## 📝 Text Style

- **Title HTML element**: The HTML element used for the panel titles. Choose `h2`, `h3`, `h4`, `h5`, `h6` or `div`. The default is `h3`. Choose the level that fits the heading structure of your page.

---

## 🔗 Button Style

The link button of each panel can be styled with these options:

- **Button style**: Choose one of `primary`, `secondary`, `light`, `dark`, `outline-primary`, `outline-light` or `link`. If you leave it empty, the widget's default button style is used.
- **Button icon**: Set an icon for the button.

---

## 📍 Display Rules

Under **Assignment Settings**:

- Show the widget on **all pages**
- Show on **specific menu items**
- **Hide on all pages** if not in use

---

## ✅ Save & Preview

1. Click **Save** in the Layout editor.
2. Open your website frontend to see the Accordion Slider in action.
3. Resize the browser window or use a phone to check that the panels stack on small screens.

---

## 💡 Pro Tips

- Use **high-quality images** with a similar aspect ratio for all panels.
- Keep titles short, and use **Stats** for key figures instead of long descriptions.
- Use **Hover** as the trigger on desktop-focused sites. **Click** is the safer choice for touch devices.
- If the text is hard to read on bright images, raise the **Panel dim** value.
