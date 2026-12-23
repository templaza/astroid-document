---
sidebar_position: 6
---

# What's New in Astroid 4.0

Astroid 4.0.0 is the stable release of a major update of the admin interface. Your templates, layouts and settings keep working as before: the changes are in how you edit them in **Template Options**, plus security hardening and new translations. Astroid 4.0 works with Joomla 4.4, 5 and 6 on PHP 8.2 – 8.5.

:::warning Important security update
Astroid 4.0.0 contains important security fixes. **All users of Astroid 3.6.x and 4.0.0-rc1 should update.** As always, back up your site before you update. See [Security fixes](#security-fixes) for a summary.
:::

## Upgrading from Astroid 3

Astroid 4.0 works with Joomla 4.4, 5 and 6 on PHP 8.2 – 8.5. See the [technical requirements](./technical-requirements.md) for details.

1. Back up your site.
2. Download the **4.0.0** package from the [release page](https://github.com/templaza/astroid-framework/releases).
3. In your Joomla administrator, go to **System → Install → Extensions** and upload the package, the same way as in the [installation guide](./installation.md). It installs over your current version.
4. Open **System → Templates → Site Template Styles**, edit an Astroid template style and check that Template Options loads.

Astroid 3 templates, layouts and settings keep working after you install 4.0.0 over them. You don't need to change your templates or your custom widgets.

If you are testing 4.0.0-rc1, install the stable package the same way to update.

## Template Options

The Template Options screen was redesigned to be easier to find your way around:

* **Search settings.** Type in the search box at the top of the sidebar, or press **Ctrl + K** (**Cmd + K** on macOS), to find any option by name. Click a result to jump straight to that option.
* **Clearer navigation.** The sidebar highlights the page and group you are on and only expands the current page. Pages with several groups, such as **Layout** and **Article/Blog**, show their groups as tabs.
* **Unsaved changes.** An **Unsaved changes** badge appears next to the template name when you have edited something, and Astroid warns you before you leave the page without saving.
* **Save with the keyboard.** Press **Ctrl + S** (**Cmd + S** on macOS) to save. If a save fails, Astroid now shows a message and you can try again.
* **Refined fields.** Color options show a compact swatch with its value for each color mode, and font size, letter spacing and line height use one value-and-unit control.
* **In-app dialogs and notifications.** Confirmations, for example before deleting something, open in an Astroid dialog that names what will be removed. These dialogs replace browser pop-ups. Messages are stacked, can be closed, and errors stay on screen longer. Failed requests now show an error instead of failing silently.

![Searching for logo options in Template Options](../../static/img/get-started/template-options-search.jpg)

## Layout Builder

* **Undo and redo.** Undo and redo up to 50 steps with the buttons next to the device switcher, or with the keyboard: **Ctrl/Cmd + Z** to undo, and **Ctrl + Y** or **Ctrl/Cmd + Shift + Z** to redo. See [Undo and Redo](../layout-builder/layout-builder.md#undo-and-redo).
* **Easier-to-read sections.** Each section is shown as a card with its name and actions in a header. Row actions are dimmed instead of hidden, and column and element actions also appear on keyboard focus and on touch screens.
* **Element names.** Elements show their name instead of the internal type, and the element settings popup shows the element type and title in its heading.
* **Saved layouts.** In the layout list, the delete button shows how many layouts are selected, and the confirmation names the layout you are deleting.

## Preset Profiles, Media Manager and Social Profiles

* [Preset Profiles](../styling/preset-profiles.md): export, delete, save and import controls can be used with the keyboard, and the delete confirmation names the preset.
* Media Manager: the current file is marked, and an empty folder says so.
* [Social Profiles](../miscellaneous/social-profile.md): the brand list is more compact, stays in view while you scroll, and can be used with the keyboard.

## For Developers

* **SVG icons for widgets.** The `<icon>` of a widget's XML file can now hold inline SVG code instead of a Font Awesome class. See [Create a Widget](../developer-guide/create-a-widget.md#the-xml-structure).
* **Validated request values.** Template, layout and preset names, element ids and media folders from the request are validated before they are used in a file path, so they can't point outside the folders they belong to.

## Security fixes

Astroid 4.0.0 includes a large round of security fixes. The issues affect Astroid 3.6.3 and earlier, and 4.0.0-rc1. **We recommend that all users of Astroid 3.6.x and 4.0.0-rc1 update, and back up their site first.**

**High severity**

* **Math captcha.** The built-in captcha of the Form Builder and of the Astroid Captcha plugin could be passed without solving it, or reused. Each challenge can now be answered only once, and a missing challenge always fails.
* **Template installer.** The free template installer of the template manager only installs template packages from the TemPlaza template list, and needs the permission to manage extensions.
* **Dynamic Content.** The sources, fields, conditions and sort order of Dynamic Content are checked against the allowed list and quoted in the database query. Only users who may manage templates can save the layout of an Astroid module.

**Medium severity**

* Output in Open Graph meta tags, the body class and the Form Builder mail is escaped. Media uploads now go through the same checks as the Joomla Media Manager, including SVG files.
* Article types (video, audio, gallery…) only accept their known values, and the author box escapes the name, social links and "About me" text of the author.
* Only Super Users and groups with the **No Filtering** text filter can change the **Custom Code** tab of a menu item. Other users see it read-only.
* The Form Builder limits how often one visitor can send a form (10 times in 10 minutes) and has a hidden field that catches simple spam bots.

**Low severity**

* The clear cache actions need a form token. AJAX tasks are limited to the real actions, and server errors show a generic message.
* The admin login redirect only goes to addresses on your site.
* The badge colors of an article are checked before they go into the page CSS.
* The bundled TinyMCE editor is updated to 8.12.0.

Thanks to Pedro (Joomlaplates.de) for reporting most of these issues responsibly.

## Translations

All text of the template manager comes from language strings, so the admin is fully translatable. A German (de-DE) translation is included.

## Bug fixes since 4.0.0-rc1

* Fixed Template Options not opening on Joomla 4.4 and 5.0.
* Fixed Progress and Pie Progress counters near the end of a page staying at 0%.
* Fixed the Joomla major version check, so Astroid keeps working on future Joomla versions (10 and later).
