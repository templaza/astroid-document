---
sidebar_position: 4
---

# Animated Heading

The **Animated Heading** widget shows a heading in which one part changes: "We build **websites**", then "**online stores**", then "**brands**".

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), since version 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

![A heading with a colored, underlined word that changes](/img/widgets/v5/animated-heading.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Animated Heading** in the **Typography** category.

## Text

| Setting | What it does |
| --- | --- |
| **Text Before** | Text before the animated words, which does not change. |
| **Animated Words** | One word or phrase per line. They are shown one after another. |
| **Text After** | Text after the animated words, which does not change. |
| **Words on a New Line** | Starts the animated words on their own line. Useful when they are long. |

Animated words look like this:

```text
websites
online stores
brands
```

## Animation

| Setting | Default | What it does |
| --- | --- | --- |
| **Effect** | Typewriter | **Typewriter**, **Slide Up**, **Fade** or **Blur**. |
| **Word Duration** | 2500ms | How long each word stays on screen. |
| **Typing Speed** | 70ms | Time to type one character. A higher number is slower. Only for **Typewriter**. |
| **Show Cursor** | On | Only for **Typewriter**. |
| **Animation Loop** | On | Starts again from the first word. When it is off, the animation stops on the last word. |

## Widget Styles

Choose the **HTML Element** (`h2` by default), the **Font Styles** and the **Margin** of the heading. Use only one `h1` on a page.

## Animated Words Style

| Setting | What it does |
| --- | --- |
| **Words Color** | One **Color**, or a **Gradient**. |
| **Font Styles** | A font for the animated words only. |
| **Highlight** | **None**, **Underline** or **Marker**. |
| **Highlight Color** | Without a color, the primary color of your template is used. |

## Good to know

- Screen readers and search engines get one plain sentence with the **first** word, for example "We build websites". Put the most important word first.
- An animated phrase never breaks over two lines. Keep the phrases short, so that they fit on a phone.
- The animation starts when the heading comes into view.
- Visitors who ask their device for less motion see the first word, without animation.
