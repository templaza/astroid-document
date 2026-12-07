---
sidebar_position: 17
---

# Pie Progress

The **Pie Progress Widget** in Astroid displays one or more animated circular progress charts. Each chart shows a percentage value in its center, with an optional title and description below. It's ideal for showcasing skills, project completion, statistics, or goals.

![pie-progress-frontend.png](../../../static/img/widgets/utilities/pie-progress-frontend.png)

---

## ➕ How to Add the Pie Progress Widget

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
3. Select **Pie Progress** from the **Utilities** widget list.

![add-element.jpeg](../../../static/img/widgets/add-element.jpeg)

![select-utilities.jpg](../../../static/img/widgets/select-utilities.jpg)

---

## ⚙️ Main Configuration Settings

![pie-progress-general.png](../../../static/img/widgets/utilities/pie-progress-general.png)

### 🗂 General Settings

#### 📝 `Element Title`
- **Description**: The internal name of the widget, shown in the Layout Builder.

#### 📋 `Pie Progress Items`
- **Description**: The list of pie charts to display. Click **Add Item** to create a new chart.
- Each item can be reordered (drag the arrow icon), edited (⚙️), duplicated, or deleted.
- See **Pie Progress Item Settings** below.

#### 📏 `Chart Size`
- **Description**: The diameter of each pie progress chart.
- **Range**: `50` – `1000` px
- **Responsive**: Yes – set different values per device (Global, Large, Medium, Small...).
- **Example**: `150px` creates a chart with a diameter of 150 pixels.

#### 🔠 `Chart Label Size`
- **Description**: The width/height of the inner label circle that holds the percentage value. A larger value makes the ring thinner.
- **Range**: `50` – `1000` px
- **Default**: `100px`. The stylesheet falls back to `70%` of the Chart Size only when no `--apb-label-size` override is generated.
- **Responsive**: Yes
- **Tip**: Keep it smaller than the Chart Size so the progress ring stays visible.

#### 🎨 `Chart Background Color`
- **Description**: The color of the chart track (the unfilled part of the circle).
- Supports separate **Light** and **Dark** mode colors.
- **Example**: `#f0f0f0` (light gray).

#### 🎨 `Chart Fill Color`
- **Description**: The color of the filled portion that represents the percentage value.
- Supports **Light** and **Dark** mode colors.
- **Example**: `#3498db` (blue).

#### ✅ `Chart Done Color`
- **Description**: The color used when the chart reaches **100%** (completed).
- Supports **Light** and **Dark** mode colors.
- **Example**: `#2ecc71` (green).

#### 🏷 `Chart Label Background Color`
- **Description**: The background color of the inner circle behind the percentage label.
- Supports **Light** and **Dark** mode colors.
- **Example**: `#ffffff` (white).

#### 🖋 `Chart Label Color`
- **Description**: The text color of the percentage label.
- Supports **Light** and **Dark** mode colors.
- **Example**: `#000000` (black).

---

### 🧩 Pie Progress Item Settings

Click the ⚙️ icon on an item to edit it. Remember to click **Apply Changes** after editing.

![pie-progress-item.png](../../../static/img/widgets/utilities/pie-progress-item.png)

#### General Tab

##### 📊 `Percent`
- **Description**: How much of the pie is filled.
- **Range**: `0` – `100` %
- **Default**: `75`

##### ⏱ `Duration`
- **Description**: The animation duration in milliseconds.
- **Range**: `200` – `5000` ms
- **Default**: `1200`
- **Example**: `2000` animates the chart over 2 seconds.

##### 📝 `Title`
- **Description**: The title displayed below the chart. Supports dynamic content.

##### 📄 `Description`
- **Description**: Rich text content displayed below the title, edited with the WYSIWYG editor (or **View Source** for HTML). Supports dynamic content.

#### Advanced Tab

##### 🔗 `Dynamic Content`
- **Description**: Select a dynamic content source to populate the item's Title and Description automatically.

---

### 🔲 Grid Options

Controls how the pie charts are arranged in columns on different devices.

#### 📱 `column_responsive`
- Select the device to configure: `XXL`, `XL`, `LG` (default), `MD`, `SM`, `XS`.

#### 🧮 `Columns`
- Number of columns per row: `1` – `6` (or **Inherit**).
- **Defaults**: `LG: 3`, `MD: 1`, `SM: 1`, `XS: 1`.

#### ↕️ `Row Gutter` / ↔️ `Column Gutter`
- Spacing between rows and columns: `Collapse`, `X-Small`, `Small`, `Medium`, `Large`, `X-Large` (or **Inherit**, except on `XS`).
- **Defaults**: `XXL/XL: Inherit`, `LG: Large`, `MD/SM/XS: Medium`.

---

### 🏷 Title Options

#### `title_html_element`
- HTML tag for the item title: `h1` – `h6` or `div`.
- **Default**: `h3`

#### `title_font_style`
- Typography settings for the title (font family, size, weight, color, etc.).

#### `title_heading_margin`
- Margin around the title (Top, Right, Bottom, Left).

---

### 📄 Content Options

#### `content_font_style`
- Typography settings for the item description.

---

## 🎞 Animation & Advanced Settings

- **Animation**: Apply an entrance animation to the whole widget.
- **Advanced**: Configure spacing, background, border, custom CSS class/ID, and responsive visibility.

---

## 📄 Assignment Settings

### `assignment_type`
- Controls where the widget is shown:
    - `On All Pages`
    - `No Pages`
    - `Selected Pages`

### `assignment`
- If you choose `Selected Pages`, assign the widget to specific menu items.

---

## ✅ Final Notes

The Pie Progress Widget is a clean, visual way to present percentages and achievements. With responsive sizing, light/dark color support, and grid control, it fits seamlessly into any section of your site.

---

### 💡 Tips

- Use the **Chart Done Color** to highlight completed goals (100%) with a distinct color.
- Adjust the gap between **Chart Size** and **Chart Label Size** to control the ring thickness.
- Use **3 or 4 columns** on desktop and **1 column** on mobile for the best layout.
