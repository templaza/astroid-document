---
sidebar_position: 2
---

# Animated Heading

*Available since Astroid Pro 1.3.2.*

The **Animated Heading Widget** displays a heading in which one or more words rotate automatically. Use it to highlight several benefits, services or keywords inside a single sentence.  
**Example:** _“We build **websites**”_, where the highlighted word changes to _online stores_, then _brands_, and so on.

---

## 🛠 How to Add an Animated Heading Widget

1. Open the **Astroid Layout Builder** in your Joomla administrator panel.
2. Find the section (like Header, Main, Sidebar, or Footer) where you want to add the heading.
3. Click **Add Item** → choose **Animated Heading** (in the **Typography** group).

<!-- TODO: screenshot of the Add Item dialog with Animated Heading selected -->

---

## ⚙️ How to Configure It

<!-- TODO: screenshot of the Animated Heading widget settings -->

### 1. **Enter the Text**

The heading is built from three parts: the text before, the rotating words and the text after.

- **Text before** – the text shown before the rotating word.  
  _Example: “We build”_
- **Rotating words** – the words that rotate. Enter **one word or phrase per line**.  
  _Example:_
  ```
  websites
  online stores
  brands
  ```
- **Text after** – the text shown after the rotating word.  
  _Example: “that grow.”_
- **Put words on a new line** – turn this on to show the rotating words on their own line, below the text before.

---

### 2. **Choose the Animation**

- **Effect** – how the words change from one to the next:
    - `typewriter` → the word is typed out letter by letter
    - `slide` → the word slides in
    - `fade` → the word fades in and out
    - `blur` → the word blurs out and the next word comes into focus
- **Delay** – the pause between one word and the next.
- **Typing speed** – how fast the letters are typed. Available only with the **typewriter** effect.
- **Cursor** – shows or hides the typing cursor. Available only with the **typewriter** effect.
- **Loop** – turn this on to start again from the first word after the last one. If it is off, the animation does not repeat.

---

### 3. **Choose the Heading Level (HTML Element)**

In the **HTML element** field, choose which HTML tag the heading will use:

- `h1` → Largest (used for main headings)
- `h2` to `h6` → Smaller headings
- `div` → A regular block, not treated as a heading by search engines
- `p` → A regular paragraph

⚠️ _Recommendation: Use only one `h1` per page for SEO. Use `h2`, `h3`, etc., for subheadings._

---

### 4. **Style the Text**

- **Font styles** – set typography for the heading, such as font family, size, weight and spacing.
- **Highlight** – emphasize the rotating words with an **underline** or a **marker** effect.
- **Margin** – set the space around the heading.
- **Words style** – set the style of the rotating words separately from the text before and after them.

---

## ♿ Accessibility and SEO

Screen readers and search engines do not read the animation. They receive a **plain sentence that contains the first word** of your list.

_Example: with “We build”, the words `websites`, `online stores`, `brands`, and “that grow.”, they read “We build websites that grow.”_

Because of this, put the most important word **first** in the **Rotating words** list.

---

## ✅ Tips for Better Use

- Put the most important word first in the list, because it is the one search engines and screen readers get.
- Keep the words short and similar in length so the heading does not jump around.
- Use **Put words on a new line** if the rotating words are long.
- Use **h1** for your main page heading only.

---

## 📷 Example Setup

Let’s say you want this heading:

> **We build** _websites_ / _online stores_ / _brands_ **that grow.**

### Setup:

| Setting                    | Value                                   |
|----------------------------|-----------------------------------------|
| **Text before**            | We build                                |
| **Rotating words**         | websites, online stores, brands (one per line) |
| **Text after**             | that grow.                              |
| **Put words on a new line**| OFF                                     |
| **Effect**                 | typewriter                              |
| **Loop**                   | ON                                      |
| **HTML element**           | `h2`                                    |
