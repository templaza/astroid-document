---
sidebar_position: 7
---

# The Astroid component

The **Astroid** component is new in **Astroid 5**. You find it in the administrator menu under **Components → Astroid**. It is the place where you manage the layouts and the widgets of all your Astroid templates.

The component has five pages: **Dashboard**, **Page Layouts**, **Sub Layouts**, **Article Layouts** and **Widgets**.

:::info[Requirements]
The component is installed with the Astroid 5 package. See [Upgrading to Astroid 5](../getting-started/upgrading-to-astroid-5.md).
:::

## Dashboard

The dashboard gives you an overview:

- **Astroid templates**: your template styles, with a link to **Template Options** and a **Page Layouts** button that opens the layouts of that template.
- **Layout storage**: how many layouts are in the database and how many are saved as files. See [Upgrading to Astroid 5](../getting-started/upgrading-to-astroid-5.md).
- **System**: a few checks of the installation.
- **Layouts being edited**: the layouts that are checked out at the moment.

## Page Layouts, Sub Layouts and Article Layouts

Each of the three pages is a list, like the list of articles in Joomla.

- **Page Layouts** lists the layout of every template style and the named layouts of [Multi Layouts](./multi-layouts.md).
- **Sub Layouts** lists the [sub layouts](./sub-layouts.md).
- **Article Layouts** lists the layouts of the [Article Layout Builder](./article-layout-builder.md).

The **Used by** column tells you what uses a layout: template styles, menu items or other layouts. A layout nobody uses is marked **Not used**.

### Find a layout

- Type in the search box to search by title, description or name.
- Choose a template in the template filter when your site has several Astroid templates. The three lists share this choice.
- Click a column heading to sort the list.

### Edit a layout

Click the title of a layout. It opens in the [Front-end Builder](./front-end-builder.md).

### Create, rename, duplicate and delete

1. Click **New** in the toolbar.
2. Choose the template (if there is more than one), and enter a title and a description.
3. Click **Save**. The layout is created and opened in the Front-end Builder.

To rename, duplicate or delete, select layouts with their checkboxes and use **Rename**, **Duplicate** or **Delete** in the toolbar.

:::note
A layout marked **Shipped with the template** is a file of the template. You can edit it, but you cannot rename it. A layout that is in use, or that somebody is editing, is not deleted: a message tells you why.
:::

### Check a layout in

A layout is checked out while somebody edits it. The list shows the name of the editor next to the title.

If a layout stays checked out, for example because the browser was closed, click the button with the name of the editor to check the layout in. You need the permission to use Joomla's **Global Check-in**, or the **Configure** permission of the component.

## Widgets

On the **Widgets** page you turn off the widgets (elements) you do not use, so the lists of elements stay short.

![The Widgets page](../../static/img/layout-builder/astroid-component-widgets.png)

The page lists the widgets of Astroid, of Astroid Pro and of your Astroid templates. Use the search box, the status filter and the source filter to find a widget.

To turn a widget off or on:

- Click the icon in the **Status** column of the widget, or
- select several widgets and click **Disable** or **Enable** in the toolbar.

What happens when a widget is turned off:

- It is no longer offered when you add an element, in the Layout Builder of Template Options and in the Front-end Builder.
- Layouts that already use the widget are not changed. The widget still shows on your site, and you can still edit or remove it in the builders.

The **Used in** column tells you how many saved layouts hold a widget and names the first of them, so you can check before you turn a widget off. Layouts with changes that are not saved yet are not counted.

**Component Area**, **Messages** and **Module Position** are always on, because page layouts need them.

:::note
The setting is for the whole site, not for one template. To turn widgets on or off you need the **Configure** or the **Options** permission of the component.
:::
