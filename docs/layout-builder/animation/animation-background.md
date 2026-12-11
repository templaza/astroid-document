---
sidebar_position: 3
---

# Animation Background

:::info Astroid Pro
**Animation Background** is available in **Astroid Pro**. In the free version the group shows an upgrade notice:

![Animation Background in the free version](/img/layout-builder/animation/animation-background-free.png)
:::

**Animation Background** draws an animated graphic behind the content of an item. It is mainly used on **sections**, for example a hero section, but it is available on rows, columns and widgets too. The graphic is placed behind the content and does not block clicks.

To add one, edit the section (pencil icon **Edit Section**), open the **Animation** tab and use the **Animation Background** group.

![Animation Background settings](/img/layout-builder/animation/animation-background-settings.png)

## Animation types

Choose the graphic in **Select an Animation Type**. The previews below use purple and cyan colors.

| Type | Preview | Colors used |
| --- | --- | --- |
| **Waves** | ![Waves](/img/layout-builder/animation/background-waves.png) | First, Second and Third Color. Fills the whole item. |
| **Physics** | ![Physics](/img/layout-builder/animation/background-physics.png) | First Color |
| **Hawking** | ![Hawking](/img/layout-builder/animation/background-hawking.png) | First and Second Color |
| **Quantum** | ![Quantum](/img/layout-builder/animation/background-quantum.png) | First Color |
| **Heuristics** | ![Heuristics](/img/layout-builder/animation/background-heuristics.png) | First Color |

## Settings

The settings shown depend on the type.

| Setting | Types | Description |
| --- | --- | --- |
| **Width**, **Height** | all except Waves | Size of the animation area, per device, in `px`, `vh`, `vw` or `%`. Empty means the full width and height of the item. |
| **First Color** | all | Main color of the animation. |
| **Second Color** | Hawking, Waves | Second color. |
| **Third Color** | Waves | Third wave color. |
| **Select a Background Position** | all except Waves | Where the animation area sits inside the item: left, center or right, combined with top, center or bottom. **Inherit** centers it. |

Each color has a **Light** and a **Dark** value when the template's color mode is enabled, so the background can match both modes.

With **Waves**, only the three colors are shown:

![Waves settings](/img/layout-builder/animation/animation-background-waves-settings.png)

## Tips

- If the animation area is bigger than the section, it is cut off at the section's edges. Give the section enough height (with padding or content) or reduce **Width** and **Height**.
- Use colors with some transparency, or a dark section background, so text stays readable.
- If a Waves background does not fill the section after you install Astroid Pro, click **Clear Cache** in Template Options so the template CSS is compiled again.
- Use one animated background per page. Several running at once cost performance on mobile devices.
