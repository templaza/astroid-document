---
sidebar_position: 6
---

# Front-end Builder

The Front-end Builder is new in **Astroid 5**. It edits the same layouts as the [Layout Builder](./layout-builder.md), but it shows your real page next to the structure. Every change you make is shown in the page right away, before you save.

The Layout Builder in Template Options is still there. Use the one you prefer: both work on the same layout.

<!-- TODO: screenshot of the Front-end Builder with the structure list on the left and the page on the right -->

:::info[Requirements]
The Front-end Builder is part of the **Astroid** component, which is installed with the Astroid 5 package. See [Upgrading to Astroid 5](../getting-started/upgrading-to-astroid-5.md).
:::

## How to open it

You can open the Front-end Builder from three places:

- **Template Options**: click **Front-end Builder** in the header. This opens the layout of the template style.
- The list of sub layouts (**Template Options → Layout → Sub Layouts**) and the list of article layouts (**Article/Blog → Article Layout Builder**): click the wand icon in the row of a layout. This opens that layout.
- **Components → Astroid**: click **Front-end Builder** next to a template style.

When you opened the builder from Template Options, **Close** brings you back to the page of Template Options you came from.

## The screen

- **Structure** (left): the sections, rows, columns and elements of the layout. A part marked **not on this page** exists in the layout but is not shown by the page in the preview, for example a module position without modules.
- **Preview** (right): a page of your site, rendered with the layout you are editing.
- **Top bar**: **Close**, the name of the layout, the screen sizes of the layout, **Undo**, **Redo**, **Interact** and **Save**.

## Edit a part

1. Click a part in the page, or click its line in the **Structure** list.
2. The settings of that part open on the left. They are the same settings as in the Layout Builder.
3. Change a setting. The page is updated after a moment.
4. Click **Save** when you are happy with the result.

Until you click **Save**, visitors keep seeing the saved layout.

## Add, copy and remove parts

In the **Structure** list, move the pointer over a line to see its buttons:

- **Add section**, **Add row**, **Add element**: add a part. For a section or a row you choose the columns first.
- **Change columns**: choose another grid for a row.
- **Duplicate** and **Remove**.
- **Show or hide**: hide a part without removing it.

The part you selected in the page has a small toolbar with **Drag to move**, **Move up**, **Move down**, **Duplicate** and **Remove**.

## Move parts

There are three ways to move a part:

- **In the page**: press the mouse button on an element and drag it to its new place. A line shows where it will land. You can drop it in another column. To drag a section or a row, select it first and drag it by the **Drag to move** handle of its toolbar.
- **In the Structure list**: drag a line by its handle.
- **Move up** and **Move down** in the toolbar of the selected part.

Press **Esc** while you drag to cancel. Columns cannot be dragged. To change them, use **Change columns**.

:::note
An empty column is not shown in the page, so you cannot drop an element into it there. Drop it on the **Empty column** line of the **Structure** list instead.
:::

## Screen sizes

The buttons in the top bar show the page at the width of each screen size of the layout. **Change columns** then sets the grid for that screen size.

## Interact

While you edit, a click in the page selects a part. Links, menus and forms do nothing.

Switch on **Interact** to use the page like a visitor: open an off-canvas, a tab or an accordion, or follow a link. A link to another page of your site opens that page in the builder, so you can see the same layout there. **Back to the first page** brings you back.

Switch **Interact** off to select parts again.

## Sub layouts and article layouts

- A **sub layout** is shown inside a page that uses it. If the page does not use it, the builder shows the sub layout on its own.
- An **article layout** is shown on an article that uses it. If no published article uses the layout yet, the builder tells you so. Publish an article in a category that uses the layout and open the builder again.
- In the layout of a template style, the parts of a sub layout are part of the page but not of the layout you are editing. Open the sub layout itself to change them.

## Drafts, Undo and Close

- Your changes are kept in a **draft** until you save. If you leave the builder by accident, you continue with the draft when you open the layout again.
- **Undo** and **Redo** go through your changes step by step. You can also press <kbd>Ctrl</kbd>+<kbd>Z</kbd> and <kbd>Ctrl</kbd>+<kbd>Y</kbd> (<kbd>⌘</kbd>+<kbd>Z</kbd> and <kbd>⇧</kbd>+<kbd>⌘</kbd>+<kbd>Z</kbd> on a Mac).
- **Close** asks what to do with unsaved changes. **Discard and close** drops the draft.

## One editor at a time

A layout is **checked out** while someone edits it, like a Joomla article. This is true for the Front-end Builder and for the Layout Builder in Template Options.

If you open a layout that another user is editing, you see who is editing it and you cannot change it. The layout is free again when that user saves or closes it.

## Free or Pro

The Front-end Builder is part of the free Astroid Framework. You do not need Astroid Pro to use it.
