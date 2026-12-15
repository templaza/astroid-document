---
sidebar_position: 8
---

# Subform Field

`astroidsubform` is a repeatable list of items, where every item has its own set of fields. Built-in widgets use it for slides, grid items, list items, testimonials and so on.

![astroidsubform with one item](/img/developer-guide/astroid-fields/astroidsubform.png)

- **Add Item** adds an item and opens its form.
- Drag the arrows icon to reorder items.
- The gear icon edits an item, the copy icon duplicates it and the bin icon deletes it.
- An item's fields are edited inside the dialog. Click **Apply Changes** to keep the changes of that item. If you click **Save changes** while an item is still open, Astroid asks whether to save it too.

![Editing a subform item](/img/developer-guide/astroid-fields/astroidsubform-edit.png)

## Define the item fields

You can define the item form **inline** or in a **separate XML file**.

### Inline form

Put a `<form>` inside the field:

```xml
<field type="astroidsubform" name="slides" label="Slides" as-index="slide_title" count-label="Slide">
    <form>
        <fields>
            <fieldset name="general-settings" label="TPL_ASTROID_GENERAL_SETTINGS_LABEL" addfieldprefix="Astroid\Field">
                <field type="astroidtext" name="slide_title" label="Slide title"/>
                <field type="astroidmedia" name="slide_image" label="Image"/>
                <field type="astroidradio" astroid-switch="true" name="slide_link_on" label="Add link" default="0"/>
                <field type="astroidtext" name="slide_link" label="Link URL" ngShow="[slide_link_on]==1"/>
            </fieldset>
        </fields>
    </form>
</field>
```

:::warning[Use unique names in an inline form]
Field names in an inline subform must not repeat the names of the widget's own fields, including the built-in ones (`title`, `customclass` …). In our test an inline subform field named `title` replaced the widget's **Element Title** and disappeared from the item form. Use prefixed names such as `slide_title`, or use a separate file (below), where this conflict does not happen.
:::

### Separate XML file

Use `formsource` with a path **relative to the Joomla root**. This is how the built-in **Grid** widget is built (`formsource="libraries/astroid/framework/elements/grid/grid_item.xml"`). For a widget in your template:

```xml title="my_slider.xml"
<field type="astroidsubform" name="slides" label="Slides" count-label="Slide"
       formsource="media/templates/site/{YOUR_TEMPLATE}/astroid/elements/my_slider/my_slider_item.xml"/>
```

```xml title="my_slider_item.xml"
<?xml version="1.0" encoding="UTF-8"?>
<form>
    <fields>
        <fieldset name="general-settings" label="TPL_ASTROID_GENERAL_SETTINGS_LABEL" addfieldprefix="Astroid\Field">
            <field type="astroidtext" name="title" label="Item title"/>
            <field type="astroidmedia" name="image" label="Item image"/>
        </fieldset>
    </fields>
</form>
```

![A subform loaded from a file](/img/developer-guide/astroid-fields/astroidsubform-formsource.png)

### What you can use inside an item

- Any Astroid field, including `astroidgroup`, `ngShow` (it refers to fields of the same item) and style fields.
- Each `<fieldset>` becomes a tab inside the item form.
- The item form does **not** get the built-in General/Settings/Animation tabs; it contains only your fields.
- Add `addfieldprefix="Astroid\Field"` to the item fieldsets.

## Attributes

| Attribute | Description |
| --- | --- |
| `formsource` | Path of the item form XML, relative to the Joomla root. Not needed with an inline `<form>`. |
| `as-index` | Name of the item field whose value is shown as the item's name in the list. Default: `title`. |
| `count-label` | Name used for items whose `as-index` field is empty: `Slide #1`, `Slide #2` … Default: `Item`. Accepts a language string. |

## Saved value

A JSON string with one entry per item, in list order. Each item has a unique `id` and its settings as a list of `name` / `value` pairs, in the same format as the widget itself:

```json
[
  {
    "id": "6625b5cadd295075476076",
    "params": [
      {"name": "slide_title",   "value": "First slide"},
      {"name": "slide_image",   "value": "headers/maple.jpg"},
      {"name": "slide_link_on", "value": 1},
      {"name": "slide_link",    "value": "https://example.com"}
    ]
  }
]
```

## Reading the items in PHP

The easiest way is the `Astroid\Helper\SubForm` class used by the built-in widgets. It decodes the value and gives every item a `Registry`, so you read item settings with `get()` just like widget settings:

```php
use Astroid\Helper\Media;
use Astroid\Helper\SubForm;

extract($displayData);

$slides = new SubForm($params->get('slides', ''));
if (!count($slides->data)) {
    return;
}

echo '<div class="my-slider">';
foreach ($slides->data as $slide) {
    $title = $slide->params->get('slide_title', '');
    $image = $slide->params->get('slide_image', '');
    $link  = (int) $slide->params->get('slide_link_on', 0) ? $slide->params->get('slide_link', '') : '';

    echo '<div class="my-slide" id="slide-' . htmlspecialchars($slide->id) . '">';
    if ($image !== '') {
        echo '<img src="' . htmlspecialchars(Media::getMediaFullPath($image)) . '" alt="' . htmlspecialchars($title) . '">';
    }
    echo $link !== ''
        ? '<a href="' . htmlspecialchars($link) . '">' . htmlspecialchars($title) . '</a>'
        : '<h4>' . htmlspecialchars($title) . '</h4>';
    echo '</div>';
}
echo '</div>';
```

If you prefer plain PHP, decode the JSON and turn each item's `params` into an array with `Style::getSubFormParams()`:

```php
use Astroid\Helper\Style;

foreach (json_decode($params->get('slides', '[]')) ?: [] as $item) {
    $p = Style::getSubFormParams($item->params); // ['slide_title' => 'First slide', …]
}
```

With Astroid Pro, the `SubForm` class also expands items that use Dynamic Content, so prefer it when your item fields have `dynamic="true"`.
