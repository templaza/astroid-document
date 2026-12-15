---
sidebar_position: 5
---

# Media & Icon Fields

Fields for images, videos and icons: `astroidmedia` and `astroidicons`.

## astroidmedia

Selects an image or a video from the Joomla media folder. The user can also type a path or a full URL in the **Url** input.

![astroidmedia](/img/developer-guide/astroid-fields/astroidmedia.png)

```xml
<field type="astroidmedia" name="image" label="Image"/>
<field type="astroidmedia" name="video" label="Video" media="videos"/>
```

| Attribute | Description |
| --- | --- |
| `media` | `images` (default) or `videos`. Changes the button text (**Select Image** / **Select Video**) and the files shown in the browser. |
| `dynamic="true"` | Lets the value come from Dynamic Content (Astroid Pro only). |

**Select Image** opens Astroid's media browser. The user can open folders, upload files, create folders, and rename or delete files. Clicking a file selects it and shows a preview with **Change Image** and **Clear** buttons:

![astroidmedia after selecting an image](/img/developer-guide/astroid-fields/astroidmedia-selected.png)

With `media="videos"`:

![astroidmedia with media="videos"](/img/developer-guide/astroid-fields/astroidmedia-videos.png)

**Saved value:** a path **relative to the Joomla images folder** (the *Path to Images Folder* of the Media component, `images` by default). Selecting `images/joomla_black.png` saves:

```text
joomla_black.png
```

A file in a sub folder saves `headers/blue-flower.jpg`. If the user types a full URL (`https://…`), that URL is saved as it is.

Use the `Media` helper to build the URL. It leaves full URLs untouched:

```php
use Astroid\Helper\Media;

$image = $params->get('image', '');
if ($image !== '') {
    echo '<img src="' . htmlspecialchars(Media::getMediaFullPath($image)) . '" alt="">';
}
```

| Helper | Returns for `joomla_black.png` |
| --- | --- |
| `Media::getMediaFullPath($value)` | `/images/joomla_black.png` (starts at the site root; safe on any page URL) |
| `Media::getMediaPath($value)` | `images/joomla_black.png` (relative; used by the built-in Image widget) |

:::warning
Do not prepend `images/` yourself and do not use the value as it is: the saved value does not contain the images folder.
:::

## astroidicons

An icon picker with a search box. Clicking **Select Icon** opens the list; clicking an icon selects it.

![astroidicons](/img/developer-guide/astroid-fields/astroidicons.png)

![astroidicons opened](/img/developer-guide/astroid-fields/astroidicons-open.png)

```xml
<field type="astroidicons" name="icon" label="Icon"/>
<field type="astroidicons" name="as_icon" label="Astroid icon" source="astroid"/>
```

| Attribute | Description |
| --- | --- |
| `source` | `fontawesome` (default): Font Awesome icons. `astroid`: Astroid's own icon set (`as-icon …` classes). |
| `dynamic="true"` | Lets the value come from Dynamic Content (Astroid Pro only). |

**Saved value:** the icon's CSS class string, for example `fas fa-3`. An empty string means no icon (the **None** item).

```php
$icon = $params->get('icon', '');
if ($icon !== '') {
    echo '<i class="' . htmlspecialchars($icon) . '" aria-hidden="true"></i>';
}
```

Astroid templates load Font Awesome on the front end, so the class works without extra code.

:::tip
To let users choose between Font Awesome, Astroid icons and a custom class, do what the built-in **Grid** widget does: an `astroidlist` for the icon type, and one icon field per type shown with `ngShow`:

```xml
<field type="astroidlist" name="icon_type" label="Icon type" default="fontawesome">
    <option value="fontawesome">Font Awesome</option>
    <option value="astroid">Astroid Icons</option>
    <option value="custom">Custom class</option>
</field>
<field ngShow="[icon_type]=='fontawesome'" type="astroidicons" name="fa_icon" label="Icon"/>
<field ngShow="[icon_type]=='astroid'" type="astroidicons" source="astroid" name="as_icon" label="Icon"/>
<field ngShow="[icon_type]=='custom'" type="astroidtext" name="custom_icon" label="Icon class"/>
```
:::
