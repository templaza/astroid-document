---
sidebar_position: 1
---

# How Widget Forms Work

Every widget has an XML file that describes its settings. When you add the widget in the **Layout Builder** (or the Article Builder), Astroid reads that XML and builds the settings dialog from it. The fields you put in the XML are **Astroid Fields**: field types whose names start with `astroid`, such as `astroidtext`, `astroidcolor` or `astroidsubform`.

This page explains how the XML turns into the dialog, how values are saved, and how you read them in your widget's PHP file. The other pages in this section document each field type.

:::info[Tested with]
All behaviour and screenshots in this section were checked on **Joomla 6.2**, **Astroid Framework 3.6.2** and the **Astroid Three** template, using a test widget placed in `media/templates/site/astroid_three/astroid/elements/`. If you have not created a widget yet, start with [Create a Widget](../create-a-widget.md).
:::

## A minimal widget form

```xml title="media/templates/site/{YOUR_TEMPLATE}/astroid/elements/my_widget/my_widget.xml"
<?xml version="1.0" encoding="UTF-8"?>
<element>
    <title>My Widget</title>
    <description>A short description</description>
    <icon>fa-solid fa-flask</icon>
    <category>My Widgets</category>
    <element_type>widget</element_type>
    <form>
        <fields>
            <fieldset name="general-settings" label="TPL_ASTROID_GENERAL_SETTINGS_LABEL" addfieldprefix="Astroid\Field">
                <field type="astroidgroup" name="content_options" title="Content"/>
                <field astroidgroup="content_options" type="astroidtext" name="heading" label="Heading" default="Hello"/>
                <field astroidgroup="content_options" type="astroidradio" astroid-switch="true" name="show_icon" label="Show icon" default="0"/>
                <field astroidgroup="content_options" type="astroidicons" name="icon" label="Icon" ngShow="[show_icon]==1"/>
            </fieldset>
            <fieldset name="assignment-settings" label="TPL_ASTROID_ASSIGNMENT_SETTINGS_LABEL" addfieldprefix="Astroid\Field" articleData="false">
                <field type="astroidlist" name="assignment_type" label="ASTROID_WIDGET_ASSIGN" list-type="assignment_types" default="1"/>
                <field ngShow="[assignment_type]==2 || [assignment_type]==3" type="astroidassignment" label="ASTROID_ASSIGN_TO_MENU_ITEM" name="assignment"/>
            </fieldset>
        </fields>
    </form>
</element>
```

```php title="my_widget.php"
<?php
defined('_JEXEC') or die;

extract($displayData); // gives you $params, $element and $options

$heading  = $params->get('heading', 'Hello');
$showIcon = (int) $params->get('show_icon', 0);
$icon     = $params->get('icon', '');

echo '<h3>' . ($showIcon && $icon ? '<i class="' . htmlspecialchars($icon) . ' me-2"></i>' : '')
    . htmlspecialchars($heading) . '</h3>';
```

A new widget appears in **Add Element** under its `<category>`:

![The element picker shows a custom "Lab" category](/img/developer-guide/astroid-fields/element-picker.png)

## How the XML becomes the settings dialog

![Settings dialog of a test widget](/img/developer-guide/astroid-fields/widget-modal.png)

### Every widget starts with the built-in settings

Before Astroid reads your XML, it loads `libraries/astroid/framework/elements/default.xml`. That file gives **every** widget these tabs:

| Tab | Fieldset name | What it contains |
| --- | --- | --- |
| General | `general-settings` | Element Title, Custom Class, Custom ID |
| Settings | `design-settings` | Visibility, HTML tag, spacing, background, border, colors, alignment, device visibility, custom CSS |
| Animation | `animation-settings` | Entrance animation and transform scenes |
| Advanced | `advanced-settings` | Dynamic Content (Astroid Pro) |

Astroid renders the wrapper of your widget (spacing, background, animation and so on) from these settings for you, so you only add the settings that are specific to your widget.

### Fieldsets become tabs

- Each `<fieldset>` becomes a tab. The `label` attribute is the tab title (a language string or plain text).
- A fieldset with the **same `name`** as a built-in one is merged into that tab. Use `name="general-settings"` to add your fields to the **General** tab.
- A fieldset with a new name becomes a new tab **after** the built-in tabs (General, Settings, Animation, Advanced, then your tabs in XML order).
- `articleData="false"` on a fieldset hides that tab when the widget is edited from an article (Article Builder). The assignment tab uses it.

### Groups organise fields inside a tab

Inside a tab, fields are shown in **groups**. A group is declared with an `astroidgroup` field, and a field joins a group with the `astroidgroup` attribute:

```xml
<field type="astroidgroup" name="grp_b" title="Group B (declared first)" description="Group description"/>
<field type="astroidgroup" name="grp_a" title="Group A"/>
<field astroidgroup="grp_a" type="astroidtext" name="in_a" label="Field in A"/>
<field astroidgroup="grp_b" type="astroidtext" name="in_b" label="Field in B"/>
<field type="astroidtext" name="no_group" label="Field without astroidgroup"/>
```

![Groups are shown in the order they are declared](/img/developer-guide/astroid-fields/groups.png)

What we observed:

- Groups are shown in the order of their `astroidgroup` declarations, **not** in the order of the fields.
- `title` is shown as the group heading and `description` as a small text under it. A group without `title` has no heading.
- Fields without an `astroidgroup` attribute, and fields that point to a group name that is not declared, are shown **at the end of the tab** without a heading.
- You can add fields to a built-in group. For example `astroidgroup="general"` in the `general-settings` fieldset puts your field right under **Element Title**.
- When a tab has more than three groups, a small navigation menu appears on the left of the dialog (on wide screens).
- A group heading is hidden automatically when all of its fields are hidden by `ngShow`.

### Field label, description and hint

| Attribute | Where it is shown |
| --- | --- |
| `label` | Bold label above the field |
| `description` | Small help text under the field |
| `hint` | Placeholder inside text inputs (`astroidtext`, `astroidlink`, `astroidtextarea`, `astroidmultiselect`) |
| `default` | Value used when the widget is added, and in the dialog for settings that were never saved |

`label`, `description`, `title` and option texts accept **language strings** (for example `ASTROID_WIDGET_LINK_LABEL`), which are translated with Joomla's `Text::_()`. Plain text works too.

## Show and hide fields with `ngShow`

`ngShow` shows a field only when a condition is true. Write other fields' names in square brackets:

```xml
<field type="astroidradio" astroid-switch="true" name="show_extra" label="Show extra" default="0"/>
<field type="astroidlist" name="mode" label="Mode" default="a">
    <option value="a">A</option>
    <option value="b">B</option>
    <option value="c">C</option>
</field>
<field type="astroidtext" name="when_switch" label="Visible when switch on" ngShow="[show_extra]==1"/>
<field type="astroidtext" name="when_b_or_c" label="Visible when mode b OR c" ngShow="[mode]=='b' OR [mode]=='c'"/>
<field type="astroidtext" name="when_both" label="Visible when switch on AND mode c" ngShow="[show_extra]==1 AND [mode]=='c'"/>
<field type="astroidtext" name="when_not_a" label="Visible when mode != a" ngShow="[mode]!='a' &amp;&amp; [show_extra]==1"/>
```

| Switch off, mode A | Switch on, mode C |
| --- | --- |
| ![ngShow hides the conditional fields](/img/developer-guide/astroid-fields/ngshow-off.png) | ![ngShow shows the conditional fields](/img/developer-guide/astroid-fields/ngshow-on.png) |

How it works:

- `[name]` is replaced by the current value of the field `name`, and the result is evaluated as a JavaScript expression every time a value changes.
- ` AND ` and ` OR ` (in capitals, with spaces around them) are converted to `&&` and `||`. You can also write `&&` / `||` directly; in XML you must escape `&` as `&amp;`.
- Compare text values with quotes: `[mode]=='b'`. Switches save `0` or `1`, so compare them with `==1` (not `===`), because the saved value can be the number `1` or the string `"1"`.
- You can use brackets for complex conditions: `([a]=='x' OR [a]=='y') AND [b]==1`.
- A field hidden by `ngShow` is still saved with its last value. Check the controlling value in PHP too.
- Inside an `astroidsubform`, `ngShow` refers to fields of the same subform item.

## Reading values in the widget PHP file

Your PHP file receives `$displayData`. After `extract($displayData)` you have:

| Variable | Type | What it is |
| --- | --- | --- |
| `$params` | `Joomla\Registry\Registry` | All settings of this widget instance (yours and the built-in ones) |
| `$element` | `Astroid\Element\Element` | The widget instance. `$element->id` is the HTML id of the wrapper, `$element->style` / `$element->style_dark` collect CSS for light and dark mode |
| `$options` | `array` | Extra render options |

Always pass a default to `$params->get()`. A widget that was placed before you added a new field has no saved value for it, so `get()` returns your default until the user opens and saves the widget again.

```php
$title = $params->get('heading', 'Hello');
```

### Value formats at a glance

Many fields save **JSON strings**, not arrays. Decode them before use. The detailed pages show the exact structure.

| Field | Saved value | Read it with |
| --- | --- | --- |
| `astroidtext`, `astroidlink`, `astroidtextarea`, `astroideditor`, `astroidlist`, `astroidradio`, `astroidhidden`, `astroidmodulesposition`, `astroidmodulesstyle`, `astroidanimations`, `astroidsql`, `astroidcalendar` | string | `$params->get('name', '')` |
| `astroidradio` with `astroid-switch` | `0` / `1` (string or integer) | `(int) $params->get('name', 0)` |
| `astroidrange` | number, or JSON string when `responsive="true"` | see [Number & Date Fields](./number-and-date-fields.md) |
| `astroidmoduleslist` | module id (integer) | `(int) $params->get('name', 0)` |
| `astroidmedia` | path relative to the Joomla images folder | `Astroid\Helper\Media::getMediaFullPath()` |
| `astroidicons` | icon class string, e.g. `fas fa-3` | `$params->get('name', '')` |
| `astroidcolor` | JSON string `{"light":"…","dark":"…"}` | `Astroid\Helper\Style::getColor()` |
| `astroidgradient`, `astroidspacing`, `astroidborder`, `astroidborderradius`, `astroidfromto`, `astroidassignment` | JSON string | `Style` helpers or `json_decode()` |
| `astroidmultiselect`, `astroidcategories`, `astroidtag` | JSON string of `[{"value":…,"text":…}]` | `json_decode()` |
| `astroidtypography` | object | `Style::renderTypography()` |
| `astroidsubform` | JSON string of items | `json_decode()` + `Style::getSubFormParams()` |

## Rules and pitfalls

These are things we ran into while testing every field. Following them saves a lot of debugging.

1. **Use Astroid field types only.** A core Joomla field such as `type="text"` is displayed in the dialog, but **changes to it are not saved**: the widget keeps the field's `default`. Use `astroidtext` instead of `text`, `astroidlist` instead of `list`, and so on.
2. **Add `addfieldprefix="Astroid\Field"` to every fieldset**, including the fieldsets inside an `astroidsubform`. In our tests the fields also loaded without it, because the built-in `default.xml` registers the prefix, but declaring it keeps your XML independent from that. The older `addfieldpath="/libraries/astroid/framework/fields"` is not needed in Astroid 3.
3. **Give list-like fields a JSON default.** `astroidmultiselect`, `astroidcategories` and `astroidtag` must have `default="[]"`. Without it, the dialog throws `SyntaxError: Unexpected end of JSON input` in the browser console.
4. **Do not use built-in names for your fields.** Your fields and the built-in fields share one set of names. Avoid `title`, `customclass`, `customid`, `margin`, `padding`, `background_*`, `border_style`, `border_radius`, `text_color`, `link_color`, `custom_css`, `hideonxs` … `hideonxxl`, `animation*`, `transform_*`, `dynamic_content_settings`, `assignment_type` (unless you add the assignment tab), and the group names `general`, `spacing_settings`, `colors_settings`, `alignment_settings`, `device_settings`, `custom_settings`, `animation_settings`. The same applies to fields inside an `astroidsubform`: a subform field named `title` broke the dialog in our test (it was replaced by the widget's Element Title). A prefix such as `mywidget_` is a safe habit.
5. **Group names are saved as settings too.** Every `astroidgroup` field is stored with an empty value, so group names must also be unique.
6. **Escape output.** Values come from the user. Use `htmlspecialchars()` for text you print in HTML, except for fields that are meant to contain HTML such as `astroideditor`.
7. **Clear the cache after changing XML.** If the dialog does not show your change, reload the Template Options page. Use **Clear Cache** in Template Options if the front end still shows old CSS.

## Next steps

- [Text & Choice Fields](./text-and-choice-fields.md)
- [Number & Date Fields](./number-and-date-fields.md)
- [Color & Style Fields](./color-and-style-fields.md)
- [Media & Icon Fields](./media-and-icon-fields.md)
- [Joomla Data Fields](./joomla-data-fields.md)
- [Layout Helper Fields](./layout-helper-fields.md)
- [Subform Field](./subform-field.md)
