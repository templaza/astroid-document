---
sidebar_position: 6
---

# What's New in Astroid 4.0

Astroid 4.0.0 is a major update of the admin interface. Your templates, layouts and settings keep working as before: the changes are in how you edit them in **Template Options**, plus security hardening and new translations.

:::info Release candidate
Astroid 4.0.0 is first published as a release candidate, **4.0.0-rc1**, so the community can test it before the stable release. Try it on a staging or test site first, and report any problem on [GitHub Issues](https://github.com/templaza/astroid-framework/issues). The release candidate is not offered through the Joomla update screen, so install it manually as described below.
:::

## Upgrading from Astroid 3

Astroid 4.0 has the same [technical requirements](./technical-requirements.md) as Astroid 3.6 (Joomla 4, 5 or 6 and PHP 8.2+).

1. Back up your site.
2. Download the package from the [release page](https://github.com/templaza/astroid-framework/releases). During the test phase, pick the **4.0.0-rc1** pre-release.
3. In your Joomla administrator, go to **System → Install → Extensions** and upload the package, the same way as in the [installation guide](./installation.md). It installs over your current version.
4. Open **System → Templates → Site Template Styles**, edit an Astroid template style and check that Template Options loads.

You don't need to change your templates or your custom widgets.

## Template Options

The Template Options screen was redesigned to be easier to find your way around:

* **Search settings.** Type in the search box at the top of the sidebar, or press **Ctrl + K** (**Cmd + K** on macOS), to find any option by name. Click a result to jump straight to that option.
* **Clearer navigation.** The sidebar highlights the page and group you are on and only expands the current page. Pages with several groups, such as **Layout** and **Article/Blog**, show their groups as tabs.
* **Unsaved changes.** An **Unsaved changes** badge appears next to the template name when you have edited something, and Astroid warns you before you leave the page without saving.
* **Save with the keyboard.** Press **Ctrl + S** (**Cmd + S** on macOS) to save. If a save fails, Astroid now shows a message and you can try again.
* **Refined fields.** Color options show a compact swatch with its value for each color mode, and font size, letter spacing and line height use one value-and-unit control.
* **In-app dialogs and notifications.** Confirmations, for example before deleting something, open in an Astroid dialog that names what will be removed. Messages are stacked, can be closed, and errors stay on screen longer.

![Searching for logo options in Template Options](../../static/img/get-started/template-options-search.jpg)

## Layout Builder

* **Undo and redo.** See [Undo and Redo](../layout-builder/layout-builder.md#undo-and-redo).
* **Easier-to-read sections.** Each section is shown as a card with its name and actions in a header. Row actions are dimmed instead of hidden, and column and element actions also appear on keyboard focus and on touch screens.
* **Element names.** Elements show their name instead of the internal type, and the element settings popup shows the element type and title in its heading.
* **Saved layouts.** In the layout list, the delete button shows how many layouts are selected, and the confirmation names the layout you are deleting.

## Preset Profiles, Media Manager and Social Profiles

* [Preset Profiles](../styling/preset-profiles.md): export, delete, save and import controls can be used with the keyboard, and the delete confirmation names the preset.
* Media Manager: the current file is marked, and an empty folder says so.
* [Social Profiles](../miscellaneous/social-profile.md): the brand list is more compact and stays in view while you scroll.

## For Developers

* **SVG icons for widgets.** The `<icon>` of a widget's XML file can now hold inline SVG code instead of a Font Awesome class. See [Create a Widget](../developer-guide/create-a-widget.md#the-xml-structure).

## Security and Translations

* Astroid now validates the request values used to build layout, preset and media paths, so they can't point outside the folders they belong to.
* All admin interface texts are language strings, and a German translation of the interface is included.
