---
sidebar_position: 6
---

# Upgrading to Astroid 5

Astroid 5 is installed as one Joomla **package**. The package contains the Astroid library, the new **Astroid** component, the system and captcha plugins and the Astroid modules. Layouts you save are now stored in the database.

This page explains what changes when you upgrade from Astroid 3 and what you should check afterwards.

## What changes

- **One package.** In Astroid 3 the library installed the plugins and modules itself. In Astroid 5 each of them is a normal Joomla extension inside the **Astroid Framework Package**. You still install and update one zip file.
- **A new Astroid component.** You find it in the administrator menu under **Components → Astroid**. Its dashboard lists your Astroid templates, shows where your layouts are stored and runs a few system checks.
- **Layouts in the database.** When you save a layout in the Layout Builder, it is stored in the database instead of a file in `media/templates/site/<template>/params`.

## What stays the same

- Your templates, template styles and Template Options are not changed.
- Layouts that exist as files keep working. Astroid looks in the database first. If a layout is not there, it reads the file as before.
- The layout files of your template are not changed or deleted by the upgrade.
- Menu items, articles and modules that use a layout keep using it. A layout keeps its name when it moves to the database.

## How to upgrade

:::warning
Astroid 5 needs **Joomla 5 or 6**. It does not support Joomla 4. Stay on Astroid 4 until you have updated Joomla.
:::

1. Make a backup of your site (files and database).
2. Install the Astroid 5 package like any other extension, or use the Joomla updater. See [Installation](./installation.md).
3. Open **Components → Astroid** and look at the **System** card. All lines should be green.
4. Open your site and check that the pages look as before.

You do not need to uninstall Astroid 3 first.

## The Astroid dashboard

### Astroid templates

This card lists every installed Astroid template with its styles. Click **Template Options** to open the options of a style.

The **Data folder** column tells you if the folder with your template options is writable and protected against direct downloads.

**Clear Cache** removes the compiled CSS of all Astroid templates. Astroid builds it again on the next page load.

### Layout storage

This card shows three numbers:

- **In the database**: layouts stored in the database.
- **Saved as files**: layouts stored as files in the `params` folders.
- **Only saved as files**: layouts that exist as a file but not in the database.

There are two buttons. Both need the **Configure ACL & Options** permission on the Astroid component. Super Users have it.

- **Copy files to the database** copies every layout that is only saved as a file into the database. It never changes or deletes a file, and it never overwrites a layout that is already in the database. You can run it as often as you like.
- **Write the database to files** writes every layout in the database back to a file. A file with the same name is replaced by the version in the database.

:::tip
You do not have to copy your old layouts. They keep working as files. Copy them when you want all layouts in one place, for example before you move the site.
:::

The layouts a template ships with (in its `astroid` folder) always stay files. They are used only when you have not saved your own version.

## Going back to file storage

If you want Astroid to save layouts to files like Astroid 3 did:

1. Open **Components → Astroid**.
2. Click **Write the database to files**.
3. Click **Options** in the toolbar.
4. Set **Save layouts to** to **Files** and save.

Do the same before you uninstall the Astroid component. Uninstalling does not delete the Astroid tables, but with the component removed Astroid only reads files.

## Sites on Nginx

Astroid protects the `params` folders with `.htaccess` and `web.config` files. Nginx ignores these files. If your site runs on Nginx, the dashboard shows a note with this rule. Add it to your server configuration:

```nginx
location ~ ^/media/(templates/site/[^/]+|mod_astroid_layout)/params/ { deny all; }
```

## For template developers

- Keep shipping your default layouts as files in the template's `astroid` folder. Nothing changes here.
- Read and write layouts through the `Astroid\Layout\Repository` class instead of reading the JSON files directly. It returns the right storage for the site.

## Assignment settings moved

In Astroid 5 an element no longer has an **Assignment** tab. You find the same settings as the last group of its **Advanced** tab. Pages of this documentation that still name the Assignment tab describe Astroid 4.
