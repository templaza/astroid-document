---
sidebar_position: 2
---

# Text & Choice Fields

Fields for text input and for choosing one or more options: `astroidtext`, `astroidlink`, `astroidtextarea`, `astroideditor`, `astroidlist`, `astroidradio` and `astroidmultiselect`.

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

## astroidlink

A link. You type an address, or you click **Select** and pick a page of the site from a list. The list has a tab for each kind of page: **Menu item**, **Article** and **Category**. You can search by title.

:::warning[Astroid 5 only]
This field works only with **Astroid 5** or newer. Astroid 4 does not know the type, so use it only in a template or plugin that requires Astroid 5.
:::

![astroidlink](/img/developer-guide/astroid-fields/astroidlink.png)

![astroidlink with the list of pages open](/img/developer-guide/astroid-fields/astroidlink-open.png)

```xml
<field type="astroidlink" name="link" label="Link" dynamic="true"/>
<field type="astroidlink" name="more_link" label="Read more link" sources="menu,article"/>
```

| Attribute | Description |
| --- | --- |
| `hint` | Placeholder text shown while the input is empty. |
| `sources` | The tabs of the list, separated by commas: `menu`, `article`, `category`. Without it, all tabs are shown. |
| `dynamic="true"` | Lets the value come from Dynamic Content (Astroid Pro only). |

**Saved value:** a string, the same as `astroidtext`. A typed address is saved as it is. A picked page is saved as its Joomla address without SEF:

| Picked | Saved value |
| --- | --- |
| Menu item | `index.php?Itemid=109` |
| Article | `index.php?option=com_content&view=article&id=2&catid=10` |
| Category | `index.php?option=com_content&view=category&id=10` |

Under the input, Astroid shows the title of the page that a saved address opens.

Print the value in an `href`. Joomla's **System - SEF** plugin turns `index.php?…` into the real address of the page when it shows the page. If you need the address somewhere else, for example in JavaScript or in a redirect, convert it yourself with `Route::_()`.

```php
use Joomla\CMS\Router\Route;

$link = trim((string) $params->get('link', ''));
if ($link !== '') {
    echo '<a href="' . htmlspecialchars($link, ENT_QUOTES, 'UTF-8', false) . '">Read more</a>';
}

// Outside an href:
$url = str_starts_with($link, 'index.php?') ? Route::_($link, false) : $link;
```

Because the value is a string, you can change an existing `astroidtext` link field to `astroidlink`. The saved links stay, and conditions such as `ngShow="[link]!=''"` keep working.

### Add your own pages to the list

A plugin in the group `astroid` or `system` can add a tab with the pages of its own component. It listens to three events:

```php
// 1. Add the tab
public function onAstroidLinkSources(&$sources)
{
    $sources[] = ['name' => 'product', 'label' => 'Product', 'icon' => 'fa-solid fa-cart-shopping'];
}

// 2. Return the pages of the tab. $limit is the number of pages for one request.
public function onAstroidLinkItems($source, $search, $offset, $limit, &$result)
{
    if ($source !== 'product') {
        return;
    }
    $result = [
        'items' => [
            ['title' => 'Blue shirt', 'link' => 'index.php?option=com_shop&view=product&id=5', 'note' => 'Shirts'],
        ],
        'more' => false, // true when there are more pages after $offset + $limit
    ];
}

// 3. Optional: the title that is shown under the input for a saved link
public function onAstroidLinkTitle($link, $query, &$title)
{
    if (($query['option'] ?? '') === 'com_shop') {
        $title = ['title' => 'Blue shirt', 'label' => 'Product'];
    }
}
```

The `name` of a source has lowercase letters, digits and `_` only. `note` is a small text at the right of the title, for example the category.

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
