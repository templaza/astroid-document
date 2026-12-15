---
sidebar_position: 2
---

# Transform (Advanced)

**Transform (Advanced)** builds scroll-driven animations with [GSAP](https://gsap.com/) and its ScrollTrigger plugin. An element can move, fade, rotate, scale, skew or change its filters **while the visitor scrolls**, or play a sequence once when it reaches a point on the screen.

You can use it on any **section**, **row**, **column** or **widget** in the Layout Builder. Open the item's settings, go to the **Animation** tab, and use the **Transform (Advanced)** group.

![Transform (Advanced) settings](/img/layout-builder/animation/transform-settings.png)

:::info Free and Pro
Transform works in the free version with **Move**, **Opacity**, the **Tween Settings**, and all **Timeline** and **Scroll** settings. **Rotate**, **Scale**, **Skew** and **Filter** need **Astroid Pro**. In the free version they show an upgrade notice.
:::

## How it works

1. A transform is a list of **scenes**. Each scene animates some properties **from** one value **to** another.
2. The scenes play **one after another**, like the steps of a timeline.
3. The **Scroll Settings** decide when the timeline runs: either linked to the scroll position (**Scrub**), or played once when the element reaches the **Start** point.

:::note
When an item has at least one transform scene, its **Animation (Basic)** effect is not used.
:::

## Create a scene

1. In **Transform Scenes**, click **Add Item**. A new scene, **Scene #1**, is created and its settings open.
2. Fill in the **from** and/or **to** value of the properties you want to animate. Leave the others empty.
3. Click **Apply Changes** to keep the scene.
4. Add more scenes if you need more steps. Drag a scene by the arrows icon to change the order; use the gear icon to edit it, the copy icon to duplicate it and the bin icon to delete it.
5. Click **Save changes**, then **Save** in Template Options.

![Editing a transform scene](/img/layout-builder/animation/transform-scene.png)

### Scene properties

Every property has a **from** and a **to** input.

| Group | Property | Unit / values | Free or Pro |
| --- | --- | --- | --- |
| Move | **TranslateX**, **TranslateY** | px (horizontal / vertical offset) | Free |
| Opacity | **Opacity** | `0` (transparent) to `1` (opaque) | Free |
| Rotate | **RotateX**, **RotateY**, **RotateZ** | deg | Pro |
| Scale | **ScaleX**, **ScaleY** | `1` = original size, `0.5` = half, `2` = double | Pro |
| Skew | **SkewX**, **SkewY** | deg | Pro |
| Filter | **Blur** | px, `0` = no blur | Pro |
| Filter | **Brightness**, **Contrast** | `1` = original, lower is less, higher is more | Pro |
| Filter | **Grayscale** | `0` = original colors, `1` = fully gray | Pro |
| Tween Settings | **Duration** | seconds the scene takes. Default `0.5` | Free |
| Tween Settings | **Stagger Time** | seconds between elements when **Animation Element** matches several elements. Default `0` | Free |

- Fill **from** and **to** to animate between two values (for example TranslateY from `120` to `0`).
- Fill only **from** to animate from that value to the element's normal state.
- Fill only **to** to animate from the element's current state to that value.

![Rotate, Scale, Skew and Filter in the free version](/img/layout-builder/animation/transform-scene-free.png)

## Timeline Settings

These settings appear after you add the first scene.

| Setting | Description |
| --- | --- |
| **Animation Element** | A CSS selector such as `.card`. The scenes are applied to the matching elements inside the item instead of to the item itself. Use it with **Stagger Time** to animate a list of cards one after another. |
| **Repeat** | How many extra times the timeline plays. `-1` repeats forever. Default `0`. Use it with **Scrub** set to `0`; with a scrubbed animation the scroll position decides the progress. |

## Scroll Settings

| Setting | Description |
| --- | --- |
| **Start** | When the animation starts, written as `<element edge> <screen edge>`. `top 80%` means: when the **top** of the element reaches **80%** of the screen height (measured from the top). You can use `top`, `center`, `bottom`, percentages or pixels, for example `center center` or `top 100px`. |
| **End** | When the animation ends, in the same format, for example `top 40%`. You can add an offset with `+=`, for example `top 80% +=500` ends 500px of scrolling after that point. |
| **Scrub** | Links the animation to the scroll position. The value is the time in seconds the animation takes to "catch up" with the scrollbar; higher values feel smoother. Set it to `0` to turn scrubbing off: the timeline then plays on its own when **Start** is reached. Default `2`. |
| **Pin** | Keeps the element fixed on the screen between **Start** and **End** while the animation runs. |
| **Pin Spacing** | Shown when **Pin** is on. Adds space below the pinned element so the following content does not scroll underneath it. On by default. |
| **Markers** | Shows the **start**, **end**, **scroller-start** and **scroller-end** lines on the page. Use it while you set up **Start** and **End**, and turn it off before publishing. |
| **Toggle Actions** | What happens when the element enters, leaves, enters back and leaves back the scroll range, as four words, for example `play none none reverse`. Possible words: `play`, `pause`, `resume`, `reverse`, `restart`, `reset`, `complete`, `none`. Only used when **Scrub** is `0`. |

The scroll values are passed to GSAP ScrollTrigger; see the [ScrollTrigger documentation](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) for all accepted formats.

![Markers on the page](/img/layout-builder/animation/transform-markers.png)

## Examples

### Slide up and fade in while scrolling

One scene, linked to the scroll position:

- Scene: **TranslateY** from `120` to `0`, **Opacity** from `0` to `1`, **Duration** `1`
- **Start** `top 90%`, **End** `top 40%`, **Scrub** `1`

The element is 120px lower and invisible when its top reaches 90% of the screen, and reaches its normal position and full opacity when its top reaches 40%. Scrolling back up reverses it.

### Play a two-step entrance once (Pro)

- Scene 1: **RotateZ** from `-20` to `0`, **ScaleX** and **ScaleY** from `0.6` to `1`, **Blur** from `8` to `0`, **Duration** `1`
- Scene 2: **TranslateX** to `60`, **Duration** `0.5`
- **Start** `top 80%`, **Scrub** `0`, **Toggle Actions** `play none none reverse`

The element zooms and un-blurs, then moves 60px to the right. It plays when the element reaches 80% of the screen and reverses when you scroll back above that point.

### Cards one after another

- Scene: **TranslateY** from `80` to `0`, **Opacity** from `0` to `1`, **Duration** `0.6`, **Stagger Time** `0.2`
- **Animation Element** `.card`, **Start** `top 85%`, **Scrub** `0`

## Tips

- Turn on **Markers** while you tune **Start** and **End**.
- Animate `TranslateX/Y`, `Opacity`, `Scale` and `Rotate` for smooth results. Blur on large elements can be slow on mobile devices.
- **Pin** is best used on sections. Pinning small widgets inside a column can push the layout in unexpected ways.
