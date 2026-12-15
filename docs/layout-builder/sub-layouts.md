---
sidebar_position: 3
---

# Sub Layouts

The Sub Layouts feature in the Astroid Framework allows you to create reusable layout components that can be easily integrated into different sections of your Joomla website. This feature enhances modularity and consistency across your site.

## Origin of the idea

When you have a template with many different styles. Sometimes you will encounter annoying problems with editing sections such as the footer of the layout on those styles. Repeating the same work on many styles will make us annoyed. That is why Sub-Layouts were born to solve this problem.

Basically, Sub-Layout has the same role as Joomla's Module. It was created to help admins reuse a layout section in many different Template Styles without having to repeat the work of creating same layouts.

## How to Create a Sub Layout

To create sub-layouts, go to:

- Log in to your Joomla Administrator Panel.
- Navigate to `System` → `Templates: Styles`.
- Click on the Astroid template you are using.
- Click the “Template Options” button.
- Go to the `Layout` → `Sub Layouts` tab.
- Click the `New Layout` button.

![new-sub-layout.png](../../static/img/layout-builder/new-sub-layout.png)
> First view of the Sub Layout

![edit-sub-layout.png](../../static/img/layout-builder/edit-sub-layout.png)
> Edit view of the Sub Layout

![save-layout.png](../../static/img/layout-builder/save-layout.png)
> Insert layout information and Save it.

![save-sub-layout-result.png](../../static/img/layout-builder/save-sub-layout-result.png)
> Save sub-layout successfully

## How to Use a Sub Layout

To use Sub-Layout. Switch to Layout > Layout.

![layout-builder.jpg](../../static/img/layout-builder/layout-builder.jpg)

Add Element >> Select `Sublayout` tab >> Select a `sublayout`

![add-sublayout.png](../../static/img/layout-builder/add-sublayout.png)

You can see it appear

![add-sublayout-result.png](../../static/img/layout-builder/add-sublayout-result.png)

## Quick Access to Sublayout Settings

*Available since 3.6.2.*

Once a sublayout has been added to your layout, its element now has an **Edit** button. Use it to open the sublayout's settings directly while you are working in the Layout Builder.

1. Switch to `Layout` > `Layout`.
2. Find the sublayout element you added to the layout.
3. Click the **Edit** button on the sublayout element.

<!-- TODO: screenshot of the Edit button on a sublayout element in the Layout Builder -->

:::note
The Edit button appears on sublayout elements only. In versions earlier than 3.6.2, the button is not available.
:::

## How to Edit a Sub Layout

If you want to edit your sublayout. Go back to Layout >> `Sub Layouts` >> Click to title to edit layout

![edit-sublayout.png](../../static/img/layout-builder/edit-sublayout.png)

Edit your sub-layout and save it again.

![edit-sublayout-view.png](../../static/img/layout-builder/edit-sublayout-view.png)

Go to Frontend to see the result.

![sublayout-display.png](../../static/img/layout-builder/sublayout-display.png)

## Summary

Basically, Sub-Layout has the same role as Joomla's Module. It was created to help admins reuse a layout section in many different Template Styles without having to repeat the work of creating layouts on that style.
