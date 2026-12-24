---
sidebar_position: 1
---

# Typography

The Typography feature in Astroid Framework allows you to easily customize fonts and text styles across your entire Joomla! website. With this tool, you can apply System Fonts, Google Fonts, Local font, adjust font sizes, line heights, weights, and more — all without writing custom CSS.

## Accessing the Typography Settings

- Step 1: Open Astroid Template Settings
  - Log in to your Joomla Administrator Panel.
  - Navigate to Templates > Styles.
  - Select the template that uses Astroid Framework.

- Step 2: Open the Typography Tab
  - Within the Astroid Template options, click on the Typography tab to begin configuring fonts.

## Typography Options

The template typography options are available for the following elements: **Body**, **Menu**, **Sub Menu**, **Logo** and **Logo Tag Line**. Each of them provides the options below.

- **Font Family**: Choose from System Fonts, Google Fonts, or Local Fonts.
  - **System Fonts**: Select from a list of common system fonts.
  - **Google Fonts**: Browse and select from the extensive Google Fonts library.
  - **Local Font**: Upload and use your own custom font files.
- **Alt Font Family**: Set an alternative font family that will be used if the primary font is unavailable.
- **Font Size**: Set the base font size for your website. This will be applied to all text elements unless overridden by specific styles.
- **Line Height**: Adjust the line height for better readability. This setting affects the vertical spacing between lines of text. 
  - In the Body, Menu, Sub Menu, Logo and Logo Tag Line options, Line Height has no forced default value. If you leave it empty, it stays unset and the value is inherited. A line height is applied only when you set one.
- **Font Weight**: Choose the font weight (e.g., 100, 200,... 900) to control the thickness of the text.
- **Text Transform**: Apply text transformations such as uppercase, lowercase, or capitalize to your text.
- **Letter Spacing**: Adjust the spacing between characters in your text for better legibility.
- **Font Color**: Set the default color for your text. You can choose from a color picker or enter a hex code.
- **Font Style**: Choose between bold, italic, or underline styles for your text.

![typography.jpg](../../static/img/styling/typography.jpg)

:::note Available since 3.6.3
Starting with Astroid Framework 3.6.3:

- Forced Line Height defaults were removed from the template typography options for Body, Menu, Sub Menu, Logo and Logo Tag Line. Line Height is left unset (inherited) unless you set it.
- The typography field now correctly honors a configured line-height default. Previously, this default was ignored.

If your site relied on the previous forced Line Height values, set the Line Height explicitly in the relevant typography option after updating.
:::

## Google Fonts Loading

:::note Available since 4.0.1
The **Google Fonts Loading** option was added in Astroid Framework 4.0.1.
:::

By default, the Google Fonts you select in the Astroid typography options are loaded from Google, so your visitors' browsers connect to Google to get them. The **Google Fonts Loading** option of the **System - Astroid** plugin lets you serve these fonts from your own server instead.

When the option is enabled, Astroid downloads the Google Fonts you picked in Astroid once and serves them from your site. Visitors' browsers do not contact Google for these fonts.

### How to enable it

1. Log in to your Joomla Administrator Panel and open the plugin manager.
2. Find and open the **System - Astroid** plugin.
3. Find the **Google Fonts Loading** option and set it so that fonts are served from your own server.
<!-- TODO: screenshot -->
4. Save the plugin.

:::info Default behavior
The default remains **Google**. Nothing changes on your site until you turn the option on.
:::

:::note Fonts that are still loaded from Google
The option applies to the Google Fonts selected in Astroid. Google Fonts that you added by hand in custom code, or that are loaded by other extensions, still come from Google.
:::

## How to use local font

Astroid framework supports not only Google fonts but local fonts also. In particular, it's ready for some font formats including "otf", "ttf" and "woff".

Here is an example that you can follow to add your own local font:

1. You can upload `ttf` to `media/templates/site/{template}/fonts` or `images/{template}/fonts`
![local-fonts.jpg](../../static/img/styling/local-fonts.jpg)

2. Go to Template options \> Typography \> Font Family \> Select Local tab & choose your custom font

![select-local-font.jpg](../../static/img/styling/select-local-font.jpg)

## How to serve Google Fonts from your own server

By default, the browser of every visitor loads Google Fonts from Google, which sends the visitor's IP address to Google. If you want to avoid this, for example because of the GDPR, let your own server deliver the fonts.

:::note
This option is available in Astroid Framework releases after 4.0.0.
:::

1. Go to **System → Plugins** and open **System - Astroid Plugin**.
2. Set **Google Fonts Loading** to **Local** and save.
3. Clear the Joomla cache, then open the pages of your site once. Your server downloads each font the first time a page needs it, so the first visit can take a few seconds.

You keep choosing Google Fonts in the typography options as before. Good to know:

- The fonts are stored in `media/astroid_fonts`. They stay there when you update Astroid. To download them again, delete this folder.
- Your server must be able to connect to `fonts.googleapis.com` and `fonts.gstatic.com` to download the fonts, and must be able to write to the `media` folder.
- If a download fails, Astroid does not load the font from Google. The page uses the **Alt Font Family** or a browser font, and Astroid tries again after 10 minutes.
- Fonts with very many files, such as Chinese or Japanese fonts, can need several page visits until they are complete.
- The font preview in the typography options is hidden, because it loads the fonts from Google.

Astroid does not change Google Fonts that you added yourself in custom code or custom CSS, or that other extensions load. To check your site, open the **Network** tab of your browser's developer tools and look for `fonts.googleapis.com` and `fonts.gstatic.com`.

Other services can also receive visitor data. For Font Awesome, set **Font Awesome Loading** to **Local** in the same plugin.
