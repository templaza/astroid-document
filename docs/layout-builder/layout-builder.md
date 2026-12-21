---
sidebar_position: 1
---

# Layout Builder

The Layout Builder is a visual and intuitive tool in the Astroid Framework that allows you to design your Joomla website’s layout using a drag-and-drop interface. It enables you to structure your template without writing any code.

<div class="video-container">
  <iframe
    src="https://www.youtube.com/embed/T4efXNl0KGw"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
    allowfullscreen>
  </iframe>
</div>

## Overview

Astroid Framework’s Layout Builder gives you full control over your Joomla template’s structure using a visual drag-and-drop interface. The layout is organized as a nested tree:

``` 
root  
└── sections  
    └── rows  
        └── cols  
            └── elements (components, modules, widgets, etc.)
```

![layout-builder.jpg](../../static/img/layout-builder/layout-builder.jpg)

<!-- TODO: screenshot - replace layout-builder.jpg if it shows the pre-4.0 interface (section cards with a header, element names) -->

### Interface

*Updated in 4.0.0.*

The Layout Builder interface has been refined in Astroid 4.0:

* **Sections are shown as cards.** Each section card has a header that displays the section name together with the section actions.
* **Row, column and element actions are easier to see.** They also work with keyboard focus and touch, so you can use them without a mouse.
* **Elements show their name** instead of the internal element type.
* **Undo and redo** are available next to the device switcher (see [Undo and Redo](#undo-and-redo)).

## Layout Hierarchy Breakdown

* **Root**: The top-level container for your layout.
  * The top-level container that holds all sections.
  * Usually corresponds to the entire template layout.
  * Not editable directly but serves as the parent container.
* **Sections**: A section is a major block of layout, commonly used to separate different parts of the page like Header, Main Content, Footer, etc. In the Layout Builder, each section is displayed as a card with its name and actions in the card header.
  * Parent: root
  * Children: rows
  * Configurable Properties:
    * Name (label)
    * Background (color/image/video)
    * Width (container/container-fluid/full-width)
    * Padding & margin
    * Custom classes and IDs
* **Rows**: Rows are horizontal containers within sections that can hold multiple columns.
  * Parent: section
  * Children: cols
  * Configurable Properties:
    * Name (label)
    * Background (color/image/video)
    * Padding & margin
    * Custom classes and IDs
* **Columns**: Columns are vertical containers within rows that hold elements like text, images, modules, etc.
  * Parent: row
  * Children: elements
  * Configurable Properties:
    * Name (label)
    * Width (Bootstrap grid classes). Each column’s width is defined using the 12-grid system (e.g., 6+6, 4+4+4)
    * Background (color/image/video)
    * Padding & margin
    * Custom classes and IDs
* **Elements**: Elements are the actual content blocks within columns, such as text, images, modules, etc. In the Layout Builder, each element displays its name instead of its internal type.
  * Parent: col
  * Children: none (elements are leaf nodes)
  * Configurable Properties:
    * Type (component, module position, text, image, etc.)
    * Content (text, image source, module selection)
    * Alignment (left, center, right)
    * Padding & margin
    * Custom classes and IDs
    * Custom CSS (see [Custom CSS for Elements](#custom-css-for-elements))

## Working with Layout Builder

1. **Accessing the Layout Builder**:
   1. Log in to your Joomla Administrator Panel.
   2. Navigate to Templates > Styles.
   3. Select the template that uses Astroid Framework.
   4. Click on the Layout tab.
2. **Add Section**
    1.	Click “Add Section”
    2.	Enter a name (e.g., “Header”)
    3.	Configure width and background

3. **Add Row**
   1.	Inside a section, click “Add Row”
   2.	Choose column layout (1-column, 2-column, etc.)

4. **Add Columns**
   1.	Columns are added by default when you add a row
   2.	You can split columns, resize, duplicate, or delete them

5. **Add Elements**
   1.	Click inside a column
   2.	Choose from: Component, Module Position, or Widget
   3.	Configure the element’s name or settings

:::tip[Editing sublayout elements]

Sublayout elements have an edit button, so you can open their settings directly from the Layout Builder while you work on a layout. <!-- TODO: screenshot -->

*Available since 3.6.2.*

:::

## Undo and Redo

*Available since 4.0.0.*

The Layout Builder remembers your recent changes, so you can step back when you move, add or remove something by mistake. Astroid keeps up to 50 steps.

* Click the **Undo** or **Redo** button next to the device switcher.
* Or use the keyboard:
  * **Undo**: **Ctrl + Z** (**Cmd + Z** on macOS).
  * **Redo**: **Ctrl + Y**, or **Ctrl + Shift + Z** (**Cmd + Shift + Z** on macOS).

Undoing does not replace saving: click **Save** to keep your changes.

![Undo and Redo buttons next to the device switcher](../../static/img/layout-builder/layout-builder-undo-redo.jpg)

## Custom CSS for Elements

*Available since 3.6.2.*

Every element and widget has a **Custom CSS** option that lets you style that single element with your own SCSS or CSS, without editing template files or adding global styles.

### Adding Custom CSS to an Element

1. Open the **Layout** tab of your template style.
2. Open the settings of the element or widget you want to style.
3. Switch to the **Custom** tab.
4. Enter your code in the **Custom CSS** field.
5. Save your changes.

<!-- TODO: screenshot -->

### How It Works

* **SCSS and CSS are both accepted.** The field is a code editor area, and you can use plain CSS or SCSS features such as nested selectors.
* **Your code is compiled and minified.** Astroid compiles the SCSS and outputs compressed CSS.
* **Your code is scoped automatically.** Astroid wraps everything you enter in the element’s own ID, so the styles only affect that element and its children. You do not need to write the element’s ID yourself.

### Example

Enter the following in the **Custom CSS** field:

```scss
color: red;
.title {
  font-size: 20px;
}
```

Astroid scopes this code to the element and outputs minified CSS similar to the following (`#element-id` stands for the ID that Astroid generates for the element):

```css
#element-id{color:red}#element-id .title{font-size:20px}
```

Declarations written directly, such as `color: red;`, apply to the element itself. Nested selectors, such as `.title`, apply only to matching items inside the element.

:::note

Because the code is compiled as SCSS, make sure what you enter is valid SCSS or CSS.

:::

## Responsive Configuration

The Layout Builder allows you to configure how your layout behaves on different screen sizes:

* **XXL** \(Larger Desktop\): Default layout for larger screens.
* **XL** \(Desktop\): Adjusts layout for standard desktop screens.
* **LG** \(Tablet\): Optimizes layout for tablet devices.
* **MD** \(Mobile Landscape\): Configures layout for mobile landscape orientation.
* **SM** \(Mobile Portrait\): Adjusts layout for mobile portrait orientation.
* **XS** \(Extra Small\): Configures layout for very small screens (e.g., small phones).

![responsive-layout-icons.jpeg](../../static/img/layout-builder/responsive-layout-icons.jpeg)

![responsive-layout-selected.jpeg](../../static/img/layout-builder/responsive-layout-selected.jpeg)

<!-- TODO: screenshot - check whether the responsive screenshots above show the pre-4.0 interface and update them if needed -->

## Saving and Applying Layouts

* Use the Save or Save & Close buttons to apply changes
* Use Export and Import to back up or reuse layout configurations (JSON format)

## Best Practices

* Only use one Component element per layout
* Use descriptive names for module positions
* Place Widgets in reusable areas like header, top bar, or footer
* Always preview on mobile before going live
* Backup before major changes via Export

## FAQs

:::info[Q: Can I assign different layouts to different menu items?]

A: Yes, using Astroid’s Menu Assignment feature.

:::

:::info[Q: Can I nest elements inside elements?]

A: No. Elements live inside columns. Nesting is handled via rows and columns only.

:::

:::info[Q: Can I define custom widgets?]

A: Yes, you can create custom widgets and use them in the Layout Builder.

:::
