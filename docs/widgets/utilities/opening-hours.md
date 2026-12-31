---
sidebar_position: 20
---

# Opening Hours

The **Opening Hours Widget** in Astroid shows the opening hours of a business, shop, clinic, office or any place with fixed hours. It lists the hours for each day of the week, can list days with other hours (special days), and can show a status line that tells visitors whether you are open right now and when you open next.

:::info[Available since 4.0.3]
The Opening Hours widget was added in **Astroid Framework 4.0.3**. After updating, click **Clear Cache** in Template Options so the new widget styles are loaded.
:::

---

## ➕ How to Add the Opening Hours Widget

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
3. Select **Opening Hours Widget** from the widget list.

![add-element.jpeg](../../../static/img/widgets/add-element.jpeg)

![select-utilities.jpg](../../../static/img/widgets/select-utilities.jpg)

<!-- TODO: screenshot of the Opening Hours widget settings -->

---

## 🧩 What the Widget Displays

The widget output is made of up to three parts:

1. **Status line** – a colored dot and a word that tell whether you are open or closed now, followed by the next opening time.
2. **Hours per day** – one row per day, with the day on one side and the opening times on the other.
3. **Special days** – days with other hours than the regular week, shown in their own block below the regular hours.

---

## ⚙️ Main Configuration Settings

<!-- TODO: Verify every option name, label and default below against opening_hours.xml and the widget language file before publishing. Add the exact option keys in the same `option_name` format as the other widget pages. -->

### 🗂 Hours per Day

Set the opening times for each day of the week.

- Each day is shown as its own row: the day name on one side and the times on the other.
- A day can be marked as closed. Its times are then shown in a muted color.
- A row can carry a short note, which is displayed in smaller, muted text under the day name.
- A day can have more than one time range, for example a morning and an afternoon opening. The ranges are stacked and aligned to the end of the row.

---

### 📅 Days with Other Hours (Special Days)

Use this list for days that differ from your regular week, such as holidays or special events.

- Special days are displayed in a separate block below the regular hours. A thin line separates the two blocks.
- Special days use the same row layout as the regular days, so they look consistent.

---

### 🟢 Status Line (Open Now)

The status line tells visitors whether you are open at this moment.

- **Open**: the dot and the state word use the *open* color.
- **Closed**: the dot and the state word use the *closed* color.
- Next to the state, the widget shows the **next opening time**.

:::note
The status line is calculated from the hours you enter in the widget. Keep the regular and special days up to date so that the status stays correct.
:::

---

### 🎨 Color Options

#### Open color
- Color used for the dot and the state word when you are open.
- If you do not choose a color, the widget uses the **success** color of your theme.

#### Closed color
- Color used for the dot and the state word when you are closed.
- If you do not choose a color, the widget uses the **danger** color of your theme.

#### Today highlight
- Background color of the row for the current day. The day name of that row is shown in bold.
- If you do not choose a color, the widget uses the tertiary background color of your theme.

:::tip
The words of the status keep enough contrast in both light and dark color mode when you use the default colors. If you choose your own colors, check that they remain readable in both modes.
:::

---

### ➖ Divider Style

The divider option draws a thin line between the day rows.

- With the divider on, each row is separated from the next by a 1px line in the theme border color.
- The line next to the highlighted row for today is hidden, so the highlight looks clean.
- With the divider off, the rows are listed without lines.

---

## ✅ Final Notes

The Opening Hours Widget gives visitors the information they need in one place: the weekly hours, the exceptions, and a clear answer to “Are you open now?”.

---

### 💡 Tips

- Place the widget in a footer, a sidebar or a contact page section so visitors can find your hours quickly.
- Combine it with the **Map** or **Contact** content of your page to build a complete “Visit us” section.
- Add your holidays to the special days before they start, so the hours are already correct.
- If you use your own open and closed colors, choose colors with good contrast against your page background.
