---
sidebar_position: 16
---

# Timeline

:::info Astroid Pro
The **Timeline** widget is a Pro widget available in Astroid Pro.
:::

![vertical-timeline-widget-demo.png](img/vertical-timeline-widget-demo.png)

The **Timeline Widget** in Astroid Framework allows you to create stunning vertical and horizontal timelines to showcase your achievements, personal journey, or company history directly.

## General

The General tab is where you create and manage the timeline content. You can add multiple timeline items, customize each item's content, and organize their order to present events, milestones, or important activities chronologically.

![timeline-widget-general.png](img/timeline-widget-general.png)

### Title

Defines the title or name of the Timeline widget element. Enter a descriptive name for the widget element. Example: Company History, Project Timeline, or Our Journey.

### Timeline Items

> Allows you to create and manage individual events or milestones displayed in the timeline.

![timeline-widget-add-item.png](img/timeline-widget-add-item.png)

Click **Add Item** to create a new timeline entry. Each entry represents an event, activity, or milestone in your timeline.

The item configuration panel contains two tabs:
- **General** — Controls the timeline item's content and appearance.
- **Advanced** — Configure timeline content using dynamic content 

#### Start Date

Sets the starting date and time associated with the timeline item. This setting determines when the event or milestone begins.
Ex: January 10, 2024

Available since Astroid Pro 1.3.4: the Start Date can take its value from Dynamic Content. This applies to both the vertical Timeline and the Horizontal Timeline.

:::note
If the value cannot be read as a date, it is shown as plain text instead of a formatted date. This can happen, for example, with an older version of Astroid, where Dynamic Content gives text such as 'Published: 29 December 2026' for a date. Update Astroid to get a value that can be formatted with the Date Format option in [Time Options](#time-options).
:::

#### End Date 

Sets the ending date and time of an event or milestone. This field is useful when an event takes place over a period rather than on a single date.
Ex: End Date: March 20, 2024

Available since Astroid Pro 1.3.4: like the Start Date, the End Date can take its value from Dynamic Content. A value that cannot be read as a date is shown as plain text, as described for the Start Date.

> If an event is a single milestone, you can leave End Date empty.

#### Media Type

Determines the type of media displayed with the timeline item. Open the Media Type dropdown and select the desired media type (Icon, Image, or None)
- Icon type: If you choose Icon type, then select an icon from the icon library.
- Image type: If you choose Image type, then browse and select one image from the Joomla Media Manager. 

#### Title 

Defines the heading of the timeline item. Ex: Company's establishment

#### Meta

Adds supplementary information to the timeline item. Meta information can be used to provide additional context about an event without including it in the main title.
Make sure you keep the information short and relevant.

Examples:
- 2011
- Company Milestone
- Phase 01
- Product Launch
- Headquarters

#### Description

Provides detailed information about the timeline item. The field includes a rich-text editor, allowing you to format the content without writing HTML manually.
- Editor: Provides a visual editing interface.
- View Source: Allows you to view or edit the underlying HTML source.

#### Link

Adds a destination URL to the timeline item, allowing visitors to navigate to another page or website.
Enter the destination URL in the Link field ex: https://astroidframe.work

:::note
For security, item links with an unsafe scheme, such as `javascript:`, are not output. This also applies to a link that comes from Dynamic Content, for example from a text custom field. Use a normal URL such as `https://` instead.
:::

#### Enable background image

Enables or disables a background image for the individual timeline item. This option is useful when you want to give individual timeline entries a distinctive visual appearance.

- ON: Enables the background image feature and displays the related background configuration fields.
- OFF: Disables the background image feature for the timeline item.
  
#### Background image

The Background Image field allows you to specify the image URL or select an image through the Joomla Media Manager.

- Enable the Enable Background Image option.
- Click Select Image.
- Browse the Joomla Media Manager.
- Select an existing image or upload a new one.

#### Background Repeat

Determines how the background image is repeated within the timeline item.

- Inherit
- No repeat
- Repeat horizontally
- Repeat vertically

> Recommendation: Use No Repeat for most photographic background images to avoid unwanted repetition. Confirm the exact available choices in your dropdown.

#### Select a Background Size

Controls how the background image is sized within the timeline item.

- Inherit: Uses the inherited background-size setting.
- Cover: Scales the image to cover the entire background area while maintaining its aspect ratio.
- Contain: Scales the image so the entire image fits inside the background area while maintaining its aspect ratio.

> Recommendation: Use Cover when you want the background image to fill the timeline item. Use Contain when displaying the complete image is more important than filling the available space.

#### Select a Background Attachment

Controls how the background image behaves when visitors scroll the page.

- Inherit: Uses the inherited background-attachment setting.
- Scroll: The background image scrolls along with the page content.
- Fixed: The background image remains fixed relative to the viewport.

> Recommendation: Use Scroll for a standard timeline layout. Use Fixed if you want to experiment with a fixed-background visual effect, keeping browser and mobile support in mind.

#### Select a Background Position

Determines the starting position of the background image within the timeline item.
You can choose one of options available: left top, center top, right, top, left center ...

> Recommendation: Use Center Center for most background images. If the main subject is positioned toward one side of the image, adjust the position to keep it visible.

## Card Options

The Card Options section controls the visual appearance and layout of individual cards in the Timeline Widget. These settings allow you to customize card styles, sizes, corner shapes, media positioning, hover effects, and shadows.

![timeline-widget-card.png](img/timeline-widget-card.png)

### Card style

Card style determines the visual style of the timeline cards. You can open the Card Style dropdown and choose the desired card style.

### Card Size 

This option allows you to adjust the card's visual scale to suit your content and layout.

- Open the Card Size dropdown. 
- Select an available size.

### Card Border Radius

Card border radius controls the shape of the card's corners. This setting determines whether the timeline cards have rounded or sharp corners.
Choose one option from the drop-down list: Rounded, Square, Circle, Pill.

### Rounded Size

Controls the amount of corner rounding applied to the card when a rounded border style is selected. 
If you choose Rounded border radius, you can adjust this rounded size option: X-Small, Small, Medium, Large, X-Large.

### Media Position

This setting controls the placement of the media within the card layout.
- Top
- Right  
- Bottom
- Left
- Inside

> Recommendation: Use Inside for a traditional card layout where images and content are visually grouped together. Check the other available dropdown options to understand alternative placements.

### Enable Grid Match

Grid matching is generally used to maintain consistent sizing or alignment between items in a grid-based layout.
- ON: Enables grid matching, helping cards maintain a more consistent layout.
- OFF: Disables grid matching and allows the cards to follow their normal sizing behavior.

### Hover Transition

A hover transition adds visual feedback and makes the cards feel more interactive.
Select an available transition effect and check whether the effect matches your design.

### Box Shadow

This option helps to control the shadow displayed around the timeline cards in their normal state.

- Open the Box Shadow dropdown.
- Choose the desired shadow preset.
- Preview the cards against your website background.

### Hover Box Shadow

This setting works together with Box Shadow to create a visual difference between the normal and hover states. 
This interaction makes the timeline feel more dynamic and gives visitors visual feedback.

- Open the Hover Box Shadow dropdown.
- Select the desired shadow preset.
- Move your mouse over a timeline card.
- Compare the hover appearance with the normal state.

## Time Options

![timeline-widget-time.png](img/timeline-widget-time.png)

The Time Options section allows you to customize how dates and time-related information are displayed in the Timeline Widget.

You can control the date format, typography, font size, line height, and visual style of the timeline dates. These settings help ensure that date information is clear, readable, and consistent with your website's design.

- Date Format: This option allows you to customize how dates appear on your website by using standard date format characters.
- Font Styles: Controls the typography of the dates displayed in the timeline, including font style, font size, line height, letter spacing, font color ...
- Time Style: This setting allows you to coordinate the appearance of timeline dates with your website's theme colors. 
  Open the Time Style dropdown and select the desired style.

## Icon Options

![timeline-widget-icon.png](img/timeline-widget-icon.png)

The Icon Options section allows you to customize the appearance and behavior of icons used in the Timeline Widget.
You can control the icon size, customize its normal and hover colors, and enable or disable icon linking. These options help you create a consistent visual style and improve the interactive experience of your timeline.

- Icon Size: Enter the desired size in pixels or use the slider below the field to adjust the icon size
- Icon Color: Open the color picker and Choose your preferred color.
- Color Hover: Choose the desired hover color.
- Enable Icon Link: This option controls whether timeline icons can function as clickable link elements.
   - ON: Enables the icon link functionality, allowing icons to act as links when a valid destination is configured and supported. 
   - OFF: Disables the icon link functionality, so icons are displayed without the enabled link behavior.

## Image Options

![timeline-widget-image.png](img/timeline-widget-image.png)

The Image Options section allows you to customize the appearance and behavior of images displayed in the Timeline Widget.

- Choose layout: Selects the layout style used to present the timeline images (Classic or Image Overlay).
- Image Fullwidth?: When enabled, the image stretches to fill the full width of its container. When disabled, the image keeps its own width.
- Enable Image Cover: When enabled, the image fills its area and is cropped as needed so there are no empty gaps.
- Min Height: Sets the minimum height of the image area. Drag the slider or type a value.
- Overlay: Chooses the overlay type placed over the image: None, Color, or Overlay Gradient.
- Overlay: Sets the overlay color when the type is Color. Use a semi-transparent color to tint the image without hiding it.
- Border Radius: Sets the corner style of the image, from square corners to rounded ones.
- Hover Effect: Sets the effect applied to the image when a visitor hovers over it.
- Hover Transition: Sets how the hover effect animates, such as its speed and easing.

## Title Options

![timeline-widget-title.png](img/timeline-widget-title.png)

The Title Options section allows you to customize the appearance, typography, and spacing of timeline item titles.
These settings help you control how titles are displayed and ensure that they follow your website's typography and design standards.

- HTML Element: choose the appropriate HTML heading level for your timeline titles.
- Font Styles: customize the font family, font size, font weight, letter spacing, text transform and line height of the titles.
- Margin: adjust the space above, to the right, below, and to the left of the title.

## Meta Options

![timeline-widget-meta.png](img/timeline-widget-meta.png)

The Meta Options section allows you to customize the typography, spacing, and positioning of metadata displayed in the Timeline Widget.
Metadata provides additional information about each timeline item, such as dates, categories, labels, or other supplementary details.

- Font Styles: customize the font family, font size, font weight, letter spacing, text transform and line height of metadata.
- Margin: adjust the distance between metadata and surrounding timeline elements. You can independently configure spacing for four directions: Top, Right, Bottom, Left.  
- Meta Position: This setting allows you to control the placement of supplementary information within the timeline card. You can choose a position. 

## Content Options

![timeline-widget-content.png](img/timeline-widget-content.png)

The Content Options section allows you to customize the typography of the content displayed within the Timeline Widget. You can adjust font settings to improve readability and ensure that the timeline content matches your website's overall design.

- Font family
- Font size
- Font weight
- Line height
- Letter spacing  
- Text transform
- Font color

## Read More Options

![timeline-widget-readmore.png](img/timeline-widget-readmore.png)

The Read More Options section allows you to customize the appearance and styling of the Read More button in the Timeline Widget. You can adjust its button style, size, shape, and spacing to match your website's design.

### Styles

Choose the visual style of the Read More button. You can select a predefined button style, such as Primary, Secondary, Success, Danger ..., to control its appearance and align it with your website's theme.

### Outline Style?

Enable this option to display the Read More button with an outline style instead of a solid background.
This creates a lighter button appearance, showing a border around the button while keeping its background transparent or less prominent.
    - Enabled: Displays the button using an outline style.
    - Disabled: Uses the selected button's standard style.

### Button Size

Set the size of the Read More button. You can choose a predefined size to control the button's overall dimensions, including its padding and text appearance.

- Default
- Large
- Small

### Border Radius

This option controls the shape of the Read More button by adjusting its corner style. You can choose a predefined border-radius option to determine how rounded or sharp the button's corners appear. The Rounded option gives the button softly curved corners for a more friendly appearance.

### Button Margin Top

Set the top margin of the Read More button to control the vertical spacing between the button and the content above it.

You can choose a predefined margin value or leave it as None if no additional top spacing is needed. This option helps maintain consistent spacing and improve the overall layout of timeline items.
