---
sidebar_position: 4
---

# Color & Style Fields

Fields that describe how something looks: `astroidcolor`, `astroidgradient`, `astroidspacing`, `astroidborder`, `astroidborderradius` and `astroidtypography`.

Most of them save JSON, and Astroid has a helper class, `Astroid\Helper\Style`, that turns those values into CSS. This page shows both the saved value and the helper to use.

## Writing CSS from a widget

Every widget instance has two style collectors:

- `$element->style` for normal (light) mode
- `$element->style_dark` for dark mode (rules are prefixed with `[data-bs-theme=dark]`)

Both are scoped to the widget's wrapper, `#` + `$element->id`. Use `child()` to target an element inside your widget, and `addCss()` to add a property:

```php
use Astroid\Helper\Style;

extract($displayData);

$element->style->child('.my-title')->addCss('color', '#333');
$element->style->child('.my-title')->hover()->addCss('color', '#000');
```

Astroid collects these rules and writes them to the template's compiled CSS file, so you do not need inline `style` attributes. `addCss()` ignores empty values, so you can pass a setting directly even when the user left it empty.

## astroidcolor

A color picker with transparency (RGBA). When the template's **Color Mode** is enabled (as in Astroid Three), the field shows a **Light** and a **Dark** color, and the arrows copy one color to the other. Without color mode it shows a single color.

![astroidcolor](/img/developer-guide/astroid-fields/astroidcolor.png)

![The color picker](/img/developer-guide/astroid-fields/astroidcolor-picker.png)

```xml
<field type="astroidcolor" name="title_color" label="Title color"/>
```

**Saved value:** a JSON string. Colors are saved as `rgba()`.

```json
{"light":"rgba(255, 25, 0, 1)","dark":""}
```

Read it with `Style::getColor()`, which also accepts an old plain color string and returns the same array:

```php
use Astroid\Helper\Style;

$color = Style::getColor($params->get('title_color', ''));   // ['light' => '…', 'dark' => '…']
$element->style->child('.my-title')->addCss('color', $color['light']);
$element->style_dark->child('.my-title')->addCss('color', $color['dark']);
```

Output in our test: `#fl-… .my-title{color:rgba(255, 25, 0, 1);}`

## astroidgradient

A gradient editor with a start and a stop color, their positions, the type (linear or radial) and the angle.

![astroidgradient](/img/developer-guide/astroid-fields/astroidgradient.png)

```xml
<field type="astroidgradient" name="box_gradient" label="Background gradient"/>
```

**Saved value:** a JSON string:

```json
{"type":"linear","start":"","stop":"","start_pos":0,"stop_pos":100,"angle":0,"position":"at center center"}
```

`Style::getGradientValue()` returns a CSS gradient, or an empty string while a color is missing:

```php
$gradient = Style::getGradientValue($params->get('box_gradient', ''));
$element->style->child('.my-box')->addCss('background-image', $gradient);
```

## astroidspacing

Four inputs (top, right, bottom, left) with a unit selector, a lock button that applies one value to all sides, and a device selector.

![astroidspacing](/img/developer-guide/astroid-fields/astroidspacing.png)

```xml
<field type="astroidspacing" name="box_padding" label="Padding"/>
```

The unit list is `px`, `em`, `rem`, `pt`, `%` and `Custom` (with **Custom** the user types the unit, e.g. `1.5rem`).

**Saved value:** a JSON string with one entry per device (see [devices](./number-and-date-fields.md#responsive-values-and-devices)). Empty sides are `null`:

```json
{
  "global": {"top":"10","right":"20","bottom":"10","left":"20","lock":false,"unit":"px"},
  "larger_desktop": {"top":null,"right":null,"bottom":null,"left":null,"lock":false,"unit":"px"},
  "...": "large_desktop, desktop, tablet, landscape_mobile, mobile"
}
```

Use `Style::setSpacingStyle()`. The third argument is the CSS property: `padding`, `margin`, `radius` or `border`.

```php
Style::setSpacingStyle($element->style->child('.my-box'), $params->get('box_padding', ''), 'padding');
```

Output in our test: `#fl-… .my-box{padding:10px 20px 10px 20px}`

## astroidborderradius

The same control as `astroidspacing`, but the four inputs are the corners: **start-start**, **start-end**, **end-end** and **end-start** (logical corners, so they follow the text direction).

![astroidborderradius](/img/developer-guide/astroid-fields/astroidborderradius.png)

```xml
<field type="astroidborderradius" name="box_radius" label="Border radius"/>
```

**Saved value:** the same JSON structure as `astroidspacing`. `top` is the start-start corner, `right` start-end, `bottom` end-end and `left` end-start.

```php
Style::setSpacingStyle($element->style->child('.my-box'), $params->get('box_radius', ''), 'radius');
```

Output in our test (only the first corner set): `#fl-… .my-box{border-start-start-radius:8px}`

## astroidborder

Border width per side (with units, lock and devices), border style and a light/dark border color. The width and color controls appear when a style other than **None** is selected.

![astroidborder](/img/developer-guide/astroid-fields/astroidborder.png)

```xml
<field type="astroidborder" name="box_border" label="Border"/>
```

**Saved value:** a JSON string. Note that `border_width` is itself a JSON string with the `astroidspacing` structure:

```json
{
  "border_width": "{\"global\":{\"top\":\"2\",\"right\":null,\"bottom\":null,\"left\":null,\"lock\":false,\"unit\":\"px\"}, …}",
  "border_style": "solid",
  "border_color": {"light": "", "dark": ""}
}
```

Decode the outer JSON and pass the array to `Style::addBorderStyle()` with a full selector:

```php
$border = json_decode($params->get('box_border', ''), true);
if (!empty($border)) {
    Style::addBorderStyle('#' . $element->id . ' .my-box', $border, 'global', $element->isRoot);
}
```

Output in our test: `#fl-… .my-box{border-style:solid;border-width:0;border-top-width:2px}`

## astroidtypography

A complete typography control: font family (system or Google fonts), alternative font, weight, size, letter spacing, line height (each per device and with a unit), color, text transform and font style. It is shown collapsed; click it to open the panel.

![astroidtypography opened](/img/developer-guide/astroid-fields/astroidtypography.png)

```xml
<field type="astroidtypography" name="title_font" label="Title typography" columns="1" preview="false"/>
```

Built-in widgets use `columns="1" preview="false"`, which fits the width of the widget dialog better:

![astroidtypography with columns="1"](/img/developer-guide/astroid-fields/astroidtypography-one-column.png)

| Attribute | Description |
| --- | --- |
| `columns` | Number of columns of the opened panel. Default `3`. |
| `collapse="false"` | Shows the panel opened, without the collapsed summary. |
| `preview="false"` | Hides the live text preview (only shown together with `collapse="false"`). |
| `font-picker="false"` | Hides font family and alternative font. |
| `font-size-picker="false"` | Hides font size. |
| `letter-spacing-picker="false"` | Hides letter spacing. |
| `line-height-picker="false"` | Hides line height. |
| `font-weight-picker="false"` | Hides font weight. |
| `font-style-picker="false"` | Hides font style (bold, italic, underline). |
| `text-transform-picker="false"` | Hides text transform. |
| `color-picker="false"` | Hides font color. |
| `font-face`, `alt-font-face`, `font-size`, `font-size-unit`, `letter-spacing`, `letter-spacing-unit`, `line-height-unit`, `font-weight`, `text-transform`, `font-style` | Default values. |

:::note[About default values]
The size defaults (`font-size`, `letter-spacing`) are saved for the **desktop**, **tablet** and **mobile** devices, while the panel opens on **Global**, so they can look empty in the dialog. In Astroid 3.6.2 the `line-height` default is not applied. If your widget needs a default size, it is often simpler to set it in your widget's CSS and let the typography field override it.
:::

**Saved value:** unlike most fields, an **object** (not a JSON string). `$params->get()` returns a `stdClass`:

```json
{
  "font_face": "", "alt_font_face": "", "font_weight": "", "text_transform": "", "font_style": [],
  "font_color": "{\"light\":\"\",\"dark\":\"\"}",
  "font_size": {"global": "24", "desktop": "", "tablet": "", "mobile": ""},
  "font_size_unit": {"global": "px", "desktop": "px", "...": "px"},
  "letter_spacing": {"...": ""}, "letter_spacing_unit": {"...": "em"},
  "line_height": {"...": ""}, "line_height_unit": {"...": "px"}
}
```

Render it with `Style::renderTypography()`, which writes all properties, media queries and the Google font:

```php
$font = $params->get('title_font', null);
if (!empty($font)) {
    Style::renderTypography('#' . $element->id . ' .my-title', $font, null, $element->isRoot);
}
```

Output in our test (font size 24px on Global): `#fl-… .my-title{font-size:24px;}`
