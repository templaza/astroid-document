---
sidebar_position: 11
---

# Marquee

The **Marquee Widget** in Astroid displays a running line of texts, icons or logos. It is useful for announcements, partner and client logos, or a scrolling strip of short highlights.

:::info[Pro Feature]
This widget is available in the **Astroid Pro** version only. If you are using the free version, consider [upgrading to access this feature](https://astroidframe.work/pricing).
:::

:::note
**Available since Astroid Pro 1.3.2.**
:::

---

## ➕ How to Add the Marquee Widget

### 📍 Step 1: Open the Layout Builder

1. Go to your Joomla **Administrator Panel**
2. Navigate to: `System` → `Site Template Styles` → Click on your **Astroid template**
3. Click the **“Template Options”** button
4. Open the **Layout** tab
5. Launch the **Layout Builder**

---

### 🧱 Step 2: Add the Widget
1. Open the **Astroid Layout Builder**.
2. Add a new **Widget** to your desired section.
3. Select **Marquee Widget** from the widget list.

![add-element.jpeg](../../../static/img/widgets/add-element.jpeg)

<!-- TODO: screenshot of the Marquee Widget in the widget list -->

---

## ➕ How to Add Items

The content of the marquee is built from **items**. Each item is one entry in the running line: a text, an icon or a logo.

1. Open the **General Settings** tab of the Marquee Widget.
2. In the items list, click the button to add a new item.
3. Fill in the item settings (see [Item Settings](#-item-settings) below).
4. Repeat for every text, icon or logo you want to show in the line.
5. Save the widget and check the result on the front end.

<!-- TODO: screenshot of the Marquee Widget items list -->

---

## ⚙️ Main Configuration Settings

<!-- TODO: screenshot of the Marquee Widget settings -->

### 🗂 General Settings

#### ↔️ Item Gap
- **Description**: Sets the space between the items in the running line.

<!-- TODO: confirm the exact range, unit and default of the gap option, and whether speed, direction and pause on hover options exist, from marquee.xml. Document them here only if they are present in the XML. -->

---

### 🔗 Item Settings

Each item in the marquee has its own settings.

#### 🧩 Item Content
- **Description**: The content of the item. A marquee can show texts, icons or logos.

#### 🔗 Link
- **Description**: Optional link for the item. When a link is set, the item opens that address when a visitor clicks it.

#### 🪟 Open in new tab
- **Description**: When enabled, the item's link opens in a new browser tab instead of the current one.

<!-- TODO: list the remaining item fields (labels and options) exactly as defined in marquee_item.xml. -->

---

## 🧪 Usage Example: Client Logo Strip

This example builds a running line of client logos where each logo links to the client's website.

1. Add a **Marquee Widget** to a section, for example just above the footer.
2. Add one item for each client logo.
3. For each item, set the **Link** to the client's website and enable **Open in new tab**, so visitors stay on your site.
4. Adjust **Item Gap** until the logos have comfortable spacing.
5. Save and review the section on the front end.

---

## ✅ Final Notes

The Marquee Widget is a compact way to show many short items in a small area. Because the line keeps moving, keep the text of each item short so it stays readable.

---

### 💡 Tips

- Use logos of a similar height so the line looks even.
- Keep texts short; long sentences are hard to read while they move.
- Enable **Open in new tab** for links that lead to external websites.
- After updating to Astroid Pro 1.3.2, click **Clear Cache** in Template Options so the new styles are compiled.
