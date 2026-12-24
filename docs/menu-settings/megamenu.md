---
sidebar_position: 1
---

# Mega Menu

Astroid Framework provides a powerful Mega Menu feature that allows you to create advanced navigation menus with multiple columns, images, and custom HTML content. This feature is particularly useful for websites with a lot of content or complex navigation structures.

## How to Create a Mega Menu

1. Log in to your Joomla Administrator Panel.
2. Go to: `Menus` → `Manage`.
3. Select the menu you want to edit or create a new one.
4. Click on the menu item you want to convert into a Mega Menu or create a new menu item.
5. In the menu item settings, look for the `Astroid Menu Options` tab and enable `Mega Menu` option.
![megamenu.jpg](../../static/img/menu-settings/megamenu.jpg)
6. Click on the `Add Row` button to add a new row for your Mega Menu.
7. Select a Grid Layout for the row. You can choose from various layouts like `1 Column`, `2 Columns`, `3 Columns`, etc.
![add-grid-layout.jpg](../../static/img/menu-settings/add-grid-layout.jpg)
8. For each column, you can add:
   - **Menu Items**: Select existing menu items to display in the column.
   - **Modules**: Load Joomla modules into the Mega Menu column.
![add-element.jpg](../../static/img/menu-settings/add-element.jpg)

Go to the frontend of your website to see the Mega Menu in action. You can hover over the menu item to reveal the Mega Menu with multiple columns and content.

![mega-menu.jpg](../../static/img/menu-settings/mega-menu.jpg)

## Dropdown Alignment

*Available since 4.0.1.*

The alignment of a menu item's dropdown is set in the menu item form. A menu item that has no saved Astroid options opens its dropdown aligned to the left, which is the same alignment the menu item form shows.

<!-- TODO: screenshot -->

:::note Upgrading from Astroid 4.0.0
In Astroid 4.0.0, a menu item without saved Astroid options could open its dropdown aligned to the right, even though the form showed left. Since 4.0.1, the dropdown follows the form and opens aligned to the left.

If a dropdown moved from right to left after you updated and you want it on the right, do the following:

1. Go to `Menus` → `Manage` and open the menu item.
2. Set the alignment to **Right**.
3. Save the menu item.
:::
