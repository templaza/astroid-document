---
sidebar_position: 1
---

# Create a Widget

Widget is part of Astroid's Element system and is used to create display elements in Layout Builder or Article Builder. The structure of a widget includes an xml file and a php file.

* The XML file is used to declare fields like a Joomla Extension
* The PHP file is used to query, execute and display results

![widget-local.png](../../static/img/developer-guilds/widget-local.png)

The system will scan widgets from folders with the following priority order:

1. media/templates/site/`{YOUR_TEMPLATE_NAME}`/astroid/elements
2. plugins/astroid/`{YOUR_PLUGIN_NAME}`/elements
3. libraries/astroid/framework/elements

## Create a Widget 

### Using Joomla Template

To create or override a widget you need to create a folder `{WIDGET_NAME}` in the JROOT/media/templates/site/`{YOUR_TEMPLATE_NAME}`/astroid/elements/ folder with an xml file and a php file

* `{WIDGET_NAME}.xml`
* `{WIDGET_NAME}.php`

![widget-files.png](../../static/img/developer-guilds/widget-files.png)
:::tip[Note]
I created a test_widget and located it at `JROOT/media/templates/site/{template-name}/astroid/elements/test_widget`
:::

### Using Joomla Plugin

You are a Joomla extension developer and want to create widgets for Astroid so that you can easily include them in your templates or 3rd party templates without having to use template override. So using Astroid element plugin is the easiest way.

You can download Example plugin below → extract ZIP file and try with it. This is a Joomla plugin, so you can install it via administrator → System → Install Extensions → Upload package file

:::info[Download Example Plugin]
[💾 plg_elements_example.zip](../../static/files/plg_elements_example.zip)
:::

When you upload plugin successfully. Go to Template Options → Layout → Add Element → You can see it

![select-example-widget.png](../../static/img/developer-guilds/select-example-widget.png)
> Select Example filter you can see Example Widget

Go to `ROOT/plugins/astroid/plg_elements_example/elements` You can see the structure

![plg_element_structure.png](../../static/img/developer-guilds/plg_element_structure.png)

> You can create your own widget element by this way. Just copy your widget to "elements" folder

## The XML structure

I am taking an example of a simple xml structure of Icons Widget below

* title (required): Declare the name of the Widget you want to create.
* description: Declare the description of the Widget
* icon (required): Either a Font Awesome class (you can find them at https://fontawesome.com/) or, since Astroid 4.0.0, inline SVG code. See [Choosing an icon](#choosing-an-icon) and [Using an SVG icon](#using-an-svg-icon).
* category (required): Declare the category of the Widget
* element_type (required): There are 3 types of widget_type: `system, widget, article`. You can only choose 1 of the 3.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<element>
    <title>Example Widget</title>
    <description>Example Widget</description>
    <icon>fa-solid fa-snowflake</icon>
    <category>Example</category>
    <element_type>widget</element_type>
    <form>
        <fields>
            <fieldset name="general-settings" label="TPL_ASTROID_GENERAL_SETTINGS_LABEL" addfieldprefix="Astroid\Field">
                <field astroidgroup="general" type="astroidtext" label="Say Hi" name="statement"/>
            </fieldset>
            <fieldset name="assignment-settings" label="TPL_ASTROID_ASSIGNMENT_SETTINGS_LABEL" addfieldprefix="Astroid\Field" articleData="false">
                <field type="astroidlist" name="assignment_type" label="ASTROID_WIDGET_ASSIGN" list-type="assignment_types" default="1"/>
                <field ngShow="[assignment_type]==2 || [assignment_type]==3" type="astroidassignment" label="ASTROID_ASSIGN_TO_MENU_ITEM" name="assignment"/>
            </fieldset>
        </fields>
    </form>
</element>
```

### Choosing an icon

The `<icon>` tag accepts two forms:

* **An icon font class**, such as a Font Awesome class.
* **Inline SVG code** (available since Astroid 4.0.0).

The icon font form is a class name written directly inside the tag:

```xml
<icon>fa-solid fa-snowflake</icon>
```

The inline SVG form holds the `<svg>` markup instead of a class name:

```xml
<icon><![CDATA[<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/></svg>]]></icon>
```

The next section gives more details about the SVG form.

### Using an SVG icon

*Available since 4.0.0.*

Instead of a Font Awesome class, the `<icon>` tag can hold inline SVG code. Astroid shows it in the Layout Builder, the element picker and the element settings popup, at the same size as a font icon. You can write the `<svg>` directly inside `<icon>`:

```xml
<icon>
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <circle cx="12" cy="12" r="9"/>
        <path d="M12 7v5l3 3"/>
    </svg>
</icon>
```

Or wrap it in a CDATA block:

```xml
<icon><![CDATA[<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/></svg>]]></icon>
```

Use `currentColor` for strokes and fills so the icon follows the text color of the admin interface. For safety, Astroid removes scripts, event handlers and links from the SVG before drawing it.

The `<form>` part is built with **Astroid Fields**. To learn how fieldsets, groups and conditions work, and which field types you can use, read [Astroid Fields](./astroid-fields/overview.md).

:::note[Valid names and ids]
Since Astroid 4.0.0, template, layout and preset names, element ids and media folders that come from a request are validated before they are used in a file path. Custom elements should therefore use valid names and ids, such as the simple `test_widget` folder name used in the example above, so that they keep loading correctly.
:::

## The PHP Structure

In PHP file you simply display what you want with widget. You can use `$params->get()` to read the widget params defined in the XML file. Each field type saves its value in its own format; see [Astroid Fields](./astroid-fields/overview.md#reading-values-in-the-widget-php-file). Let's see the example below.

```php
<?php
// No direct access.
defined('_JEXEC') or die;

extract($displayData);
$statement  = $params->get('statement', 'Hello World!');
echo '<h2>'. $statement .'</h2>';
```

## How to Use

### Step 1: Open the Layout Builder
1. Go to your Joomla **Administrator Panel**
2. Navigate to: `System` → `Site Template Styles` → Click on your **Astroid template**
3. Click the **“Template Options”** button
4. Open the **Layout** tab
5. Launch the **Layout Builder**

### Step 2: Add the Widget
Create a block and Add Element. In the Element selection section, you will see your Widget as shown in the example image below.

![select-example-widget.png](../../static/img/developer-guilds/select-example-widget.png)
