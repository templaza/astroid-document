---
sidebar_position: 6
---

# Front-end Builder

The Front-end Builder is new in **Astroid 5**. It edits the same layouts as the [Layout Builder](./layout-builder.md), but it shows your real page next to the structure. Every change you make is shown in the page right away, before you save.

The Layout Builder in Template Options is still there. Use the one you prefer: both work on the same layout.

<!-- TODO: screenshot of the Front-end Builder with the Elements tab on the left and the page on the right -->

:::info[Requirements]
The Front-end Builder is part of the **Astroid** component, which is installed with the Astroid 5 package. See [Upgrading to Astroid 5](../getting-started/upgrading-to-astroid-5.md).
:::

## How to open it

You can open the Front-end Builder from these places:

- **Components → Astroid → Page Layouts**, **Sub Layouts** or **Article Layouts**: click the title of a layout. See [The Astroid component](./astroid-component.md).
- **Template Options**: click **Front-end Builder** in the header. This opens the layout of the template style.
- The list of sub layouts (**Template Options → Layout → Sub Layouts**) and the list of article layouts (**Article/Blog → Article Layout Builder**): click the wand icon in the row of a layout. This opens that layout.

When you opened the builder from Template Options, **Close** brings you back to the page of Template Options you came from.

## The screen

- **Top bar**: **Close**, the **+** button, the name of the layout, the screen sizes of the layout, **Undo**, **Redo**, **Interact** and **Save**.
- **Sidebar** (left): the **Elements** tab lists the elements you can add. The **Structure** tab lists the sections, rows, columns and elements of the layout. When you select a part, its settings open here.
- **Preview** (right): a page of your site, rendered with the layout you are editing.

Drag the border between the sidebar and the preview to make the sidebar wider or narrower. The builder remembers the width.

In the **Structure** list, a part marked **not on this page** exists in the layout but is not shown by the page in the preview, for example a module position without modules.

## Add an element

1. Open the **Elements** tab. Use **Search elements...** to find an element by name.
2. Click an element. It is added to a new section at the end of the page. If you selected a column or an element first, it is added there instead. The note above the list tells you where the element will go.
3. You can also drag an element from the list into the page. A line shows where it will land.

A new element starts with sample content, for example a placeholder heading and text, so you see at once how it looks. Replace the sample content in the settings of the element.

:::note
Elements that are turned off in **Components → Astroid → Widgets** are not in the list. See [The Astroid component](./astroid-component.md#widgets).
:::

## Add a section

- Open the **Structure** tab, click **Add Section** below the list and choose the columns of the new section. It is added at the end of the page.
- To add a section between two sections, move the pointer to the border between them in the page. A line with a **+** appears. Click it and choose the columns.

![The line with a plus between two sections](../../static/img/layout-builder/front-end-builder-add-section.png)

When you edit a page layout, the same dialog lists your **Sub layouts** below the columns. Click a sub layout to add a new section that shows it.

## Edit a part

1. Click a part in the page, or click its line in the **Structure** list.
2. The settings of that part open in the sidebar. They are the same settings as in the Layout Builder. If the tabs do not fit, use the arrows beside them.
3. Change a setting. The page is updated after a moment.
4. Click **Save** when you are happy with the result.

Until you click **Save**, visitors keep seeing the saved layout.

## Type text in the page

You can change the text of a **Heading**, a **Text** and other elements directly in the page:

1. Double-click the text in the page. A dashed frame shows the text you are editing.
2. Type. In a **Text** element, press **Enter** to start a new paragraph. **Ctrl+B**, **Ctrl+I** and **Ctrl+U** (**Cmd** on a Mac) make the selected text bold, italic or underlined.
3. To finish, click outside the text. In a one-line text such as a heading you can also press **Enter**. Press **Esc** to get the old text back.

The settings of an element show the note **Double-click the text in the page to type it there.** when its text can be changed this way. Text that the element changes before it shows it, and lists of items such as the buttons of a **Button** element, are edited in the settings.

![A heading that is typed in the page](../../static/img/layout-builder/front-end-builder-type-text.png)

## Drag the padding

You can change the space above and below the content of a section or an element with the mouse:

1. Click the section or the element. A handle appears at its upper edge and at its lower edge.
2. Drag a handle down to make the padding larger, or up to make it smaller. A label shows the value in px.
3. Release the mouse. The value is written to the **Padding** setting of that part.

When you preview a smaller screen size, the value is set for that screen size only. Padding left and right, and the margin, are changed in the settings.

![The padding of a heading is dragged](../../static/img/layout-builder/front-end-builder-drag-padding.png)

## Drag the width of columns

1. Click a column, or an element in it. A handle appears on each border between two columns of that row.
2. Drag a handle to the left or to the right. The two columns beside it change their width in steps of the 12 column grid, and a label shows both widths.
3. Release the mouse. The widths are saved for the screen size that is shown. A column cannot get narrower than 1.

![The border between two columns is dragged](../../static/img/layout-builder/front-end-builder-drag-columns.png)

## The toolbar of a part

Move the pointer over a part in the page to see its toolbar in the corner of the part. You do not have to click first. This is useful for elements that fill their space with a frame of another site, such as **Map** or **Video**.

![The toolbar of an element under the pointer](../../static/img/layout-builder/front-end-builder-hover-toolbar.png)

The toolbar has **Drag to move**, **Move up**, **Move down**, **Add**, **Duplicate** and **Remove**. The selected part has the same toolbar above its corner.

In the **Structure** list, move the pointer over a line to see its buttons:

- **Add section**, **Add row**, **Add element**: add a part. For a section or a row you choose the columns first.
- **Change columns**: choose another grid for a row.
- **Duplicate** and **Remove**.
- **Show or hide**: hide a part without removing it.

## Move parts

There are three ways to move a part:

- **In the page**: press the mouse button on an element and drag it to its new place. A line shows where it will land. You can drop it in another column. To drag a section or a row, drag it by the **Drag to move** handle of its toolbar.
- **In the Structure list**: drag a line by its handle.
- **Move up** and **Move down** in the toolbar of the part.

Press **Esc** while you drag to cancel. Columns cannot be dragged. To change them, use **Change columns**.

## Screen sizes

The buttons in the top bar show the page at the width of each screen size of the layout. **Change columns** then sets the grid for that screen size. When the preview is narrower than the space, a dotted background shows around it.

## Interact

While you edit, a click in the page selects a part. Links, menus and forms do nothing.

Switch on **Interact** to use the page like a visitor: open an off-canvas, a tab or an accordion, move a map, play a video or follow a link. A link to another page of your site opens that page in the builder, so you can see the same layout there. **Back to the first page** brings you back.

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

If a layout stays checked out, for example because the browser was closed, an administrator can check it in on the list of layouts in **Components → Astroid**. See [The Astroid component](./astroid-component.md#check-a-layout-in).

## Create a page with AI

With an API key of an AI provider you can describe a page and let the AI build it section by section. See [Create pages with AI (Beta)](./create-pages-with-ai.md).

## Free or Pro

The Front-end Builder is part of the free Astroid Framework. You do not need Astroid Pro to use it.
