---
sidebar_position: 2
---

# Text & Choice Fields

Fields for text input and for choosing one or more options: `astroidtext`, `astroidtextarea`, `astroideditor`, `astroidlist`, `astroidradio` and `astroidmultiselect`.

All examples assume the fieldset has `addfieldprefix="Astroid\Field"`. See [How Widget Forms Work](./overview.md) for the attributes every field shares (`name`, `label`, `description`, `default`, `astroidgroup`, `ngShow`).

## astroidtext

A one line text input.

![astroidtext](/img/developer-guide/astroid-fields/astroidtext.png)

```xml
<field type="astroidtext" name="heading" label="Heading" description="A one line text input" hint="Placeholder text" default="Hello"/>
```

| Attribute | Description |
| --- | --- |
| `hint` | Placeholder text shown while the input is empty. Accepts a language string. |
| `dynamic="true"` | Lets the value come from Dynamic Content (Astroid Pro only). |

**Saved value:** a string.

```php
$heading = $params->get('heading', '');
echo '<h3>' . htmlspecialchars($heading) . '</h3>';
```

## astroidtextarea

A multi line text input. With the `code` attribute it becomes a code editor with syntax highlighting.

![astroidtextarea](/img/developer-guide/astroid-fields/astroidtextarea.png)

```xml
<field type="astroidtextarea" name="intro" label="Intro" hint="Type here"/>
<field type="astroidtextarea" name="extra_css" label="Extra CSS" code="css"/>
```

![astroidtextarea with code="css"](/img/developer-guide/astroid-fields/astroidtextarea-code.png)

| Attribute | Description |
| --- | --- |
| `hint` | Placeholder text. |
| `code` | Turns the field into a code editor. Values used in Astroid: `css`, `scss`, `html`, `javascript`. The editor has a full screen button. |

The plain textarea is always 8 rows high. Joomla's `rows`, `cols` and `maxlength` attributes are accepted in the XML but have no effect in the Layout Builder.

**Saved value:** a string. Line breaks are kept as `\n`.

```php
$intro = $params->get('intro', '');
echo '<p>' . nl2br(htmlspecialchars($intro)) . '</p>';
```

## astroideditor

A WYSIWYG editor (TinyMCE) with an **Editor** and a **View Source** tab.

![astroideditor](/img/developer-guide/astroid-fields/astroideditor.png)

```xml
<field type="astroideditor" name="content" label="Content"/>
```

**Saved value:** an HTML string. This field is meant to contain HTML, so print it without escaping:

```php
echo '<div class="my-content">' . $params->get('content', '') . '</div>';
```

## astroidlist

A drop-down list. Add the choices as `<option>` children.

![astroidlist](/img/developer-guide/astroid-fields/astroidlist.png)

```xml
<field type="astroidlist" name="html_tag" label="HTML tag" default="h2">
    <option value="h1">H1</option>
    <option value="h2">H2</option>
    <option value="h3">H3</option>
</field>
```

| Attribute | Description |
| --- | --- |
| `list-type` | Loads a ready-made option list instead of `<option>` children. Available lists: `assignment_types` (no pages / all pages / selected pages / all except selected) and `bootstrap_colors` (Default, Blue, Indigo … Custom). |

Option texts accept language strings.

**Saved value:** the `value` of the selected option, as a string.

```php
$tag = $params->get('html_tag', 'h2');
// Only allow values you expect before using them in markup
if (!in_array($tag, ['h1', 'h2', 'h3'], true)) {
    $tag = 'h2';
}
echo "<{$tag}>…</{$tag}>";
```

## astroidradio

A radio button group. It has three display modes: **buttons** (default), **switch** and **images**.

### Buttons

![astroidradio](/img/developer-guide/astroid-fields/astroidradio.png)

```xml
<field type="astroidradio" name="text_align" label="Alignment" default="left">
    <option value="left">Left</option>
    <option value="center">Center</option>
    <option value="right">Right</option>
</field>
```

Add `width="full"` to stretch the buttons over the full width:

![astroidradio with width="full"](/img/developer-guide/astroid-fields/astroidradio-full.png)

Option texts are rendered as HTML, so you can use icons. Escape the HTML inside the XML:

```xml
<field type="astroidradio" name="icon_align" label="Alignment" default="l">
    <option value="l">&lt;i class=&quot;fa-solid fa-align-left&quot;&gt;&lt;/i&gt;</option>
    <option value="c">&lt;i class=&quot;fa-solid fa-align-center&quot;&gt;&lt;/i&gt;</option>
    <option value="r">&lt;i class=&quot;fa-solid fa-align-right&quot;&gt;&lt;/i&gt;</option>
</field>
```

### Switch

`astroid-switch="true"` turns the field into an on/off switch. It needs no options and saves `0` or `1`.

![astroidradio with astroid-switch](/img/developer-guide/astroid-fields/astroidradio-switch.png)

```xml
<field type="astroidradio" astroid-switch="true" name="show_icon" label="Show icon" default="0"/>
```

:::tip
A switch saves the string `"0"` while it keeps its default, but the number `1` or `0` after the user toggles it. Cast it in PHP (`(int) $params->get('show_icon', 0)`) and compare it with `==1` in `ngShow`.
:::

### Images

`radio-image="true"` shows each option as a picture. The option text is the image path, relative to the site root.

![astroidradio with radio-image](/img/developer-guide/astroid-fields/astroidradio-image.png)

```xml
<field type="astroidradio" radio-image="true" name="layout_style" label="Layout" default="horizontal">
    <option value="horizontal">media/astroid/assets/images/header/horizontal-left.svg</option>
    <option value="stacked">media/astroid/assets/images/header/stacked_style1.svg</option>
    <option value="sidebar">media/astroid/assets/images/header/sidebar-1.svg</option>
</field>
```

**Saved value:** the `value` of the selected option (buttons and images), or `0` / `1` (switch).

```php
$align    = $params->get('text_align', 'left');
$showIcon = (int) $params->get('show_icon', 0);
```

## astroidmultiselect

A searchable list where the user can pick several options. Selected options are shown as tags.

![astroidmultiselect](/img/developer-guide/astroid-fields/astroidmultiselect.png)

```xml
<field type="astroidmultiselect" name="colors" label="Colors" hint="Pick items" default="[]">
    <option value="red">Red</option>
    <option value="green">Green</option>
    <option value="blue">Blue</option>
</field>
```

:::warning[`default="[]"` is required]
Without `default="[]"` the dialog fails with `SyntaxError: Unexpected end of JSON input` in the browser console.
:::

**Saved value:** a JSON string with the selected options in the order they were picked:

```json
[{"value":"red","text":"Red"},{"value":"blue","text":"Blue"}]
```

```php
$colors = json_decode($params->get('colors', '[]'), true) ?: [];
$values = array_column($colors, 'value'); // ['red', 'blue']
```

Astroid also has a helper that returns the values: `Astroid\Component\Utility::getMultipleValues($colors)`.

## astroidhidden

A hidden input. It is not shown in the dialog, but its `default` is saved with the widget. Use it to store a fixed value, such as a version number for your widget's settings.

```xml
<field type="astroidhidden" name="settings_version" default="2"/>
```

**Saved value:** the `default`, as a string.
