---
sidebar_position: 17
---

# Toast

The Toast Widget allows you to display lightweight notification messages to your website visitors. Inspired by the push notifications commonly found in mobile and desktop operating systems, toast messages provide a simple and effective way to deliver important information without interrupting the user's browsing experience.

## General Settings

![toast-widget-general.png](img/toast-widget-general.png)

### Element Title
- Description: The internal name of the widget, displayed in the Layout Builder. Ex: Toast 
  
### Position
- Description: Defines where the toast notification appears on the screen.
- Options:
    - Static Toast – Displays the toast as a static component within the page layout.
    - Top Right – Positions the toast in the upper-right corner.
    - Top Left – Positions the toast in the upper-left corner.
    - Bottom Right – Positions the toast in the lower-right corner.
    - Bottom Left – Positions the toast in the lower-left corner.
    - Center – Positions the toast in the center of the screen. 
      
### Background & Color
- Description: Controls the background and color styling of the toast component. 
- Choose Inherit: Uses the inherited styling rather than applying a separate background and color configuration. 
  
### Max Width
- Description: Sets the maximum content width of the toast component. Ex: 500px
- Unit: px
- Example: Setting the value to 500px limits the toast's maximum content width to 500 pixels. 
  
### Padding
- Description: Defines the internal spacing between the toast content and its boundaries. Ex: 30px
- Unit: Customizable measurement units.
- Responsive: Yes – supports different padding values for different device sizes.
- Example: Setting the value to 30px applies 30 pixels of padding on all sides. 
  
### Always Display?
- Description: Controls whether the toast notification is set to display continuously.
   - Enabled: Activates the always-display behavior.
   - Disabled: Turns off the always-display behavior.
  
## Heading Options

![toast-widget-heading.png](img/toast-widget-heading.png)

The Heading Options section allows you to configure the title displayed at the top of the toast notification.

Enter the title you want to display in the toast notification.

- Supports text and emoji characters.
- Use a short, descriptive heading to help visitors quickly understand the notification.

**Example:** 🎃 Halloween Sale

## Meta Options

![toast-widget-meta.png](img/toast-widget-meta.png)

- Description: Enter the supplementary text to display in the toast notification.
- Example: ends Oct 31!
- Usage: Suitable for additional information such as promotional notes, expiration dates, short announcements, or status messages.

## Content Options

![toast-widget-content.png](img/toast-widget-content.png)

The Content Options section allows you to add and style the main message displayed inside the toast notification.

### Content

Use the built-in rich text editor to create your notification message.

The editor provides formatting tools to customize the content, including:

- **Editor:** Write and format your notification message using the visual editor.
- **View Source:** View or edit the underlying HTML source code for more advanced content customization.

You can include text, formatting, links, and other supported HTML content.

**Example:**

- Offer: 30% off all Astroid membership plans
- Coupon: HALLOWEEN2026

This is useful for displaying promotional announcements, special offers, success messages, or important website notifications.

### Font Styles

Click on the gear icon to customize the typography of the notification content. 

- **Font Family:** Select the font family for the message.
- **Font Size:** Define the text size.
- **Line Height:** Control the vertical spacing between lines.
- Letter spacing
- 

Select **Inherit** to use the default typography inherited from your website.

## Read More Options

The Read More settings allow you to configure additional buttons displayed in the Toast widget of the Astroid Framework.

![toast-widget-readmore.png](img/toast-widget-readmore.png)

### Buttons

This section allows you to manage the buttons displayed in the Read More area. To configure an individual button, click the gear icon next to the button in the Items list.

The button configuration panel contains the following settings.

#### Button Item Configuration

##### Title: Enter the text displayed on the button.

Examples:

- Get It Now
- Learn More
- Contact Us

##### Link: Specify the destination URL that visitors will access when clicking the button.

- Enter the full URL for an external website.
- Enter an internal page URL for website navigation.
- The default value shown is `#`.

##### Link Target: Determines where the linked page opens.

Select the appropriate target from the dropdown if you want to change the link behavior.

##### Icon: Allows you to assign an icon to the button.

1. Click Select Icon.
2. Choose an icon from the icon selection interface.
3. Confirm your selection.

The selected icon can help visitors recognize the purpose of the button.

##### Button Attributes: This section allows you to add additional attributes to the button.

- Items: Displays the configured attribute entries.
- Add Item: Adds a new attribute entry.

Use this section when additional button attributes are required.

##### Styles: Controls the visual appearance of the individual button.

Select the button style from the dropdown.

##### Outline Style? Enables or disables the outline appearance.

- Disabled: Uses the regular button appearance.
- Enabled: Uses the outline button appearance.

##### Button Size: Controls the size of the individual button.

Available selected value in the screenshot: Large.

##### Font Styles: Controls the typography of the button text.

- Font family
- Font weight
- Font size
- Letter spacing
- Line height
- Font color

##### Apply Changes

After completing the configuration:

1. Review the button settings.
2. Click Apply Changes at the top-right of the configuration panel or the Apply Changes button at the bottom.
3. Save the changes to apply the updated button configuration.

Each button is configured independently.

### Enable Button Group?

Enables or disables the button group.

- Enabled: Activates the button group.
- Disabled: Deactivates the button group.

### Button Size

Sets the size of the buttons displayed in the Read More area. You can choose available options: Default, Small, Large, or Custom.

### Border Radius

Controls the corner shape of the buttons.

### Gutter

Controls the spacing between buttons.

### Important Notes

- Each button can have its own individual configuration.
- You can create multiple buttons within the same Read More section.
- You can change the display order using the drag/reorder controls.
- Use Duplicate to quickly create buttons with similar configurations.
- Use Delete to remove buttons that are no longer needed.
- Review the frontend display after saving to ensure that the buttons appear as expected.




    










