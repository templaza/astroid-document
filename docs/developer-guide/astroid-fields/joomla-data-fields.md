---
sidebar_position: 6
---

# Joomla Data Fields

Fields that list data from your Joomla site: `astroidcategories`, `astroidtag`, `astroidmodulesposition`, `astroidmoduleslist`, `astroidmodulesstyle`, `astroidsql`, `astroidanimations` and `astroidassignment`.

## astroidcategories

A searchable multi-select of the **published article categories** (plus an **All Categories** item with an empty value). The list is loaded from the site when the dialog opens.

![astroidcategories](/img/developer-guide/astroid-fields/astroidcategories.png)

```xml
<field type="astroidcategories" name="catids" label="Categories" default="[]"/>
```

:::warning[`default="[]"` is required]
Without it the dialog fails with `SyntaxError: Unexpected end of JSON input` in the browser console.
:::

**Saved value:** a JSON string with the selected categories, each with a `value` (the category id) and a `label`. Get the ids like the built-in **Articles** widget does:

```php
use Astroid\Component\Utility;

$catids = json_decode($params->get('catids', '[]'), true) ?: [];
$ids    = Utility::getMultipleValues($catids); // [2, 8, …]
```

## astroidtag

A searchable multi-select of **Joomla tags**, with nested tags indented.

![astroidtag](/img/developer-guide/astroid-fields/astroidtag.png)

```xml
<field type="astroidtag" name="tags" label="Tags" default="[]"/>
```

:::warning
- `default="[]"` is required, for the same reason as above.
- Do **not** add `multiple="true"`. The field is already multiple, and with that attribute the value is saved under the name `tags[]` instead of `tags`, so `$params->get('tags')` returns nothing.
:::

**Saved value:** a JSON string of the selected tags, each with a `value` (the tag id).

```php
$tags   = json_decode($params->get('tags', '[]'), true) ?: [];
$tagIds = Utility::getMultipleValues($tags);
```

## astroidmodulesposition

A drop-down of module positions: the positions already used by site modules, plus the positions declared in the active template's `templateDetails.xml`.

![astroidmodulesposition](/img/developer-guide/astroid-fields/astroidmodulesposition.png)

```xml
<field type="astroidmodulesposition" name="position" label="Module position"/>
```

**Saved value:** the position name, for example `top-a`.

Render the modules of the position the same way as the built-in **Module Position** widget:

```php
use Joomla\CMS\Helper\ModuleHelper;

$position = $params->get('position', '');
$style    = $params->get('module_style', 'astroidxhtml');
if ($position !== '' && count(ModuleHelper::getModules($position))) {
    echo '<jdoc:include type="modules" name="' . htmlspecialchars($position) . '" style="' . htmlspecialchars($style) . '" />';
}
```

## astroidmoduleslist

A drop-down of all **published site modules** (by title).

![astroidmoduleslist](/img/developer-guide/astroid-fields/astroidmoduleslist.png)

```xml
<field type="astroidmoduleslist" name="module_id" label="Module"/>
<field type="astroidmoduleslist" name="menu_module" label="Menu module" extension="mod_menu"/>
```

| Attribute | Description |
| --- | --- |
| `extension` | Only list modules of this type, e.g. `mod_menu`. |

**Saved value:** the module id (an integer).

```php
$moduleId = (int) $params->get('module_id', 0);
if ($moduleId) {
    echo Astroid\Framework::getDocument()->loadModule('{loadmoduleid ' . $moduleId . '}');
}
```

## astroidmodulesstyle

A drop-down of module chrome styles (`astroidxhtml`, `html5`, `none`, `outline`, `table`, plus the chromes in your template's `html/layouts/chromes` folder).

![astroidmodulesstyle](/img/developer-guide/astroid-fields/astroidmodulesstyle.png)

```xml
<field type="astroidmodulesstyle" name="module_style" label="Module style" default="astroidxhtml"/>
```

Set a `default`. Without it the drop-down is shown empty until the user picks a style.

**Saved value:** the style name, for example `html5`.

## astroidsql

A drop-down filled by an SQL query, like Joomla's `sql` field.

![astroidsql](/img/developer-guide/astroid-fields/astroidsql.png)

```xml
<field type="astroidsql" name="article_id" label="Article"
       query="SELECT id AS value, title AS text FROM #__content WHERE state = 1 ORDER BY title"
       header="- Select article -"/>
```

| Attribute | Description |
| --- | --- |
| `query` | The SQL query. Return the columns `value` and `text`, or use `key_field` / `value_field`. `#__` is replaced by the table prefix. |
| `key_field`, `value_field` | Column names for the option value and text, if they are not `value` / `text`. |
| `header` | First, empty option (for "nothing selected"). |

**Saved value:** the `value` of the selected row, as a string.

## astroidanimations

A drop-down of the entrance animations Astroid supports (`bounce`, `flash`, `pulse`, `fadeIn` …), with **None** first.

![astroidanimations](/img/developer-guide/astroid-fields/astroidanimations.png)

```xml
<field type="astroidanimations" name="item_animation" label="Item animation"/>
```

**Saved value:** the animation name, for example `pulse`, or an empty string for **None**.

:::tip
Every widget already has an entrance animation in its **Animation** tab. Use this field only for an extra animation, for example for the items inside your widget.
:::

## astroidassignment

The menu item tree used to show a widget only on some pages. Use it together with an `astroidlist` named `assignment_type`, exactly as below: Astroid reads these two names when it renders the widget and hides the widget on pages where it is not assigned. You do not need any PHP for it.

![astroidassignment](/img/developer-guide/astroid-fields/astroidassignment.png)

```xml
<fieldset name="assignment-settings" label="TPL_ASTROID_ASSIGNMENT_SETTINGS_LABEL" addfieldprefix="Astroid\Field" articleData="false">
    <field type="astroidlist" name="assignment_type" label="ASTROID_WIDGET_ASSIGN" list-type="assignment_types" default="1"/>
    <field ngShow="[assignment_type]==2 || [assignment_type]==3" type="astroidassignment" label="ASTROID_ASSIGN_TO_MENU_ITEM" name="assignment"/>
</fieldset>
```

| `assignment_type` | Meaning |
| --- | --- |
| `0` | No pages |
| `1` | On all pages |
| `2` | Only on the pages selected |
| `3` | On all pages except those selected |

**Saved value of `assignment`:** a JSON string of menu item ids, e.g. `{"101":true,"102":false}`. Each menu has **Select All** and **None** buttons.
