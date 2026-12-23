---
sidebar_position: 15
---

# Lottie

The **Lottie** widget plays a [Lottie](https://airbnb.io/lottie/) animation: small, sharp on every screen and made with tools such as Adobe After Effects.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Lottie** in the **Media** category.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Animation File** | | Path of a `.json` file on your site, for example `images/animation.json`, or a full `https` address. |
| **Description** | | What the animation shows, for screen readers. Leave it empty when it is only decoration. |
| **Play** | When it scrolls into view | Also while the mouse is over it, on click, or forward and back with the scroll position. |
| **Repeat** | On | |
| **Pause Button** | Off | Recommended when the animation repeats, so that visitors can stop it. |
| **Speed** | 1x | |
| **Link** | | Not available when the animation plays on click. |
| **Maximum Width**, **Alignment** | 400px, Center | |

## Good to know

- The newer `.lottie` format is not supported. Export the animation as **Lottie JSON**.
- The Joomla Media Manager may refuse `.json` files. Upload the file with FTP or the file manager of your host, or allow the extension in the options of the Media Manager.
- A file on another site only plays when that site allows it. If nothing appears, copy the file to your own site.
- Animations that use expressions do not play these parts.
- The player is loaded only when an animation comes near the visible part of the page.
- Visitors who ask their device for less motion see a still picture.
