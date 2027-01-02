---
sidebar_position: 8
---

# Four

**Astroid Four** is a free template for **Joomla 6**, built on **Astroid Framework 4**. It has four looks for four kinds of sites: *Studio* for agencies and makers, *Company* for firms and advisers, *Magazine* for news and clubs, and *Blog* for one person and their notes. Every page is made with the widgets that come with Astroid. You do not need Astroid Pro or any other extension, so whatever you see in the demo, you can open and change.

![The home pages of the four looks and some of the other pages](/img/astroid-templates/four-overview.jpg)

This page shows you how to install Four, how to choose a look and how to build the pages of the [demo](https://four.astroidframe.work/). Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Four uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.3 or newer | The template does not run without it. The installer adds it when it is missing. |

Four 1.0.1 was tested with Joomla 6.2.2, Astroid 4.0.3 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Four

[Download Four](https://astroidframe.work/download/templates/downloadinfo/30-astroid_four) from astroidframe.work. It comes in two packages:

| Package | Use it for |
| --- | --- |
| `astroid_four_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, Astroid Framework and the demo content. |
| `astroid_four_v….zip` | A Joomla 6 site that you already have. |

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/new` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Type your own address into the forms, see [Forms](#forms).

All the pages, layouts and menu items of this guide are now on your site. Keep one look, delete what belongs to the others as described in [Delete what you do not need](#delete-what-you-do-not-need), and replace the demo content with your own.

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework is downloaded and installed with it when it is missing or too old. A version that is new enough is not touched.
2. Go to **System → Site Template Styles** and make **Astroid Four - Default** the default style.
3. Choose a look, see [Choose a look](#choose-a-look). If the header does not show your menu, choose it in **Header → Header → Site Menu** and in **Header → Mobile Menu**.
4. Go to **Menus**, open the menu item of your front page and choose the home layout of your look in **Astroid Layout**, for example **Company: Home**. Save the menu item.
5. Create your other pages as described in [How a page is made](#how-a-page-is-made).

:::note
On an existing site, the buttons in the layouts have no address yet: they link to `#`. The **Articles** widgets show the category *Uncategorised*. Open each widget that you use and choose your own pages and categories.
:::

## Choose a look

A look is a preset of Astroid. It brings its colours, fonts, header, footer and default layout with it.

1. Go to **System → Site Template Styles**, open the style of Four and click **Template Options**.
2. Open **Preset Profiles**.
3. Click **Load Preset** below the look that you want, and confirm with **Load preset**.
4. Click **Save**.

![The button Template Options in the style of Four](/img/astroid-templates/four-template-options.png)

![The four looks in Preset Profiles](/img/astroid-templates/four-presets.png)

| Look | Made for | Colours and shapes | Header | Fonts |
| --- | --- | --- | --- | --- |
| **Studio** | Agencies, studios and makers | Tomato red and pink. Square tiles that meet in a star. | Menu on the right | Familjen Grotesk, Sofia Sans |
| **Company** | Firms and advisers | Ultramarine and mint. A disc of four quarters and round buttons. | Top bar with your contact details, menu in the centre, a button. It stays at the top when you scroll. | Commissioner |
| **Magazine** | Magazines, news and clubs | A yellow masthead. Narrow headlines. | Large logo with the menu below it | Sofia Sans Extra Condensed, Literata, Sofia Sans |
| **Blog** | One person and their notes | Quiet green and grey. | Menu on the left side | Literata |

:::caution
A preset replaces all the settings in **Template Options**, also your logo and your contact details. Choose the look first and change the details afterwards. To keep a copy of your settings, save them as a preset of your own, see [Preset Profiles](../styling/preset-profiles.md).
:::

Each look has a light and a dark side, which the visitor switches in the header. You can turn this off, see [Color Mode](../basic-settings/color-mode.md).

### Two looks on one site

The demo shows all four looks at the same time. It has one template style for each look: **Four: Studio**, **Four: Company**, **Four: Magazine** and **Four: Blog**. You can do the same with two looks, for example for a company with a magazine:

1. Go to **System → Site Template Styles**, select the style of Four and click **Duplicate**.
2. Open the copy, give it a name, click **Template Options** and load the other look there.
3. Open each menu item that belongs to the second look and choose the copy in **Template Style**.

If your site has one look only, you need one style only.

## Put your name on it

Open **Template Options** and change these settings:

| What | Where | Good to know |
| --- | --- | --- |
| Logo | **Header → Logo Options** | Replace all the logos: the default logo, the mobile logo and both pictures for the dark mode. The height is set here too. See [Logo Options](../header/logo-options.md). |
| Main colour | **Theming → Colors → Primary** | Buttons, bands and tiles follow it, in the light and in the dark mode. |
| Colour of the links | **Colors → Body** | Links have a colour of their own, so that they are easy to read on any background. See [Color](../styling/color.md). |
| Fonts | **Typography** | The fonts of the four looks are part of the template. They are in the group *local* of the font list. See [Typography](../styling/typography.md). |
| Address, telephone, email, opening hours | **Miscellaneous → Contact Information** | They appear in the top bar of Company and in the footer of Studio and Magazine. The contact pages and the footer of Company have a text of their own. See [Contact Information](../miscellaneous/contact-information.md). |
| Social profiles | **Social** | See [Social Profile](../miscellaneous/social-profile.md). |
| The line at the bottom | **Miscellaneous → Copyright** | See [Copyright](../miscellaneous/copyright.md). |
| The icon in the browser tab | **Basic → Favicon** | See [Favicon](../basic-settings/favicon.md). |

The button *Book a call* in the header of Company is a [Header Block](../header/header-modes.md#header-blocks). You change its text and its link in **Header → Header → Block 1 Custom HTML**, and a second time in **Header → Sticky Header** for the header that stays at the top.

## How a page is made

In Four a page is a Joomla menu item with an **Astroid Layout**. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).

![A menu item with the Astroid Layout "Studio: Home"](/img/astroid-templates/four-menu-astroid-layout.png)

### Create a page

1. Write an article under **Content → Articles**.
2. Go to **Menus**, open your menu and click **New**.
3. Choose **Articles → Single Article** as the **Menu Item Type** and select your article.
4. Leave **Astroid Layout** at **- Use Default -** to show the text of the article. To use widgets instead, choose one of the layouts below.
5. Save the menu item.

:::info
Only the layouts with the name **Every other page** show the content of the menu item, for example the text of your article. In all other layouts the widgets make the whole page.
:::

### Layouts of the template

| Astroid Layout | What it is |
| --- | --- |
| **Studio: Home** | Four tiles, recent work, services, people. |
| **Studio: Work** | All projects in a grid. |
| **Studio: One project** | A project on its own page: pictures, facts, text. |
| **Studio: About** | Who you are: text, figures, people. |
| **Studio: Contact** | A form next to the contact details. |
| **Studio: Every other page** | The default layout of Studio. |
| **Company: Home** | The disc, figures, services, news and a form. |
| **Company: Services** | What you offer: cards, pictures, questions. |
| **Company: Prices** | Three packages next to each other, then the questions about them. |
| **Company: About us** | Who you are: picture, figures, people. |
| **Company: Questions** | Questions and answers in groups. |
| **Company: Contact** | A form next to the contact details. |
| **Company: Every other page** | The default layout of Company. |
| **Magazine: Home** | One large story, three more and a shelf for every section. |
| **Magazine: About** | A page of text with a list next to it. |
| **Magazine: Every other page** | The default layout of Magazine. |
| **Blog: Home** | One new note, then the older ones in a quiet list. |
| **Blog: About me** | A picture and a few lines about yourself. |
| **Blog: Write to me** | A short form. |
| **Blog: Every other page** | The default layout of Blog. |
| **Guide: Building blocks** | Every part of the template on one page, with its name. |
| **Guide: Make it yours** | The four steps of the demo. Delete it when you are done. |

A menu item without an Astroid Layout uses the default layout of the look, **Every other page**. Articles, categories, the login form and the search results are made this way.

A layout brings its own header and footer along, so choose the layouts that belong to your look.

### Change what is on a page

1. Open **Template Options** and go to **Layout**. You see the list of layouts.
2. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
3. Move the mouse over a widget, click its pencil (**Edit Element**), change the text or the picture and click **Save changes**.
4. Click **Save**.

![The layouts of Four in Template Options](/img/astroid-templates/four-layouts.png)

Every section has a name, so you can find the part that you see on the page. Here is the first section of **Studio: Home**:

![The section "Four tiles" in the Layout Builder](/img/astroid-templates/four-layout-studio-home.png)

To link a button to a page of your own site, enter `index.php?Itemid=123`. `123` is the **ID** of the menu item, which you find in the last column of the list under **Menus**.

### Copy a layout

You need a copy when a second page looks the same but has other words, for example a second project.

1. Open the layout, click **Export** and keep the file.
2. Click **New Layout** and then **Add Section**. Take the first grid. It is only there because an empty layout cannot be saved.
3. Click **Save**, type a title for the new layout and click **Save & Close**.
4. Click **Import**, choose the file and click **Save & Close**. The sections of the first layout replace the empty one.
5. Click **Save**. The new layout is now in the list of **Astroid Layout**.

:::tip
An update of Four does not replace the settings and layouts that you have saved. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The home layouts do not show the content of the menu item. Use a menu item of the type **Articles → Featured Articles** or **Articles → Single Article**, choose the layout and set **Default Page** to **Yes**.

### Studio: Home

![The first screen of Studio](/img/astroid-templates/four-home-studio.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| Four tiles | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), [Button](../widgets/utilities/button.md), [Image](../widgets/media/image.md), [List](../widgets/utilities/list.md) | Your first sentence, two pictures and the list in the red tile. |
| Recent work | Heading, Text, [Grid](../widgets/utilities/grid.md), Button | Four projects, each with a picture and a link. |
| Services | Heading, Text, List | What you do, one line for each. |
| A client | Image, [Testimonials](../widgets/utilities/testimonials.md) | One sentence of a client. |
| People | Heading, Grid | The people, each with a picture. |
| Call to action | Heading, Text, Button | The link to your contact page. |

### Company: Home

![The first screen of Company](/img/astroid-templates/four-home-company.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| Opening | Heading, Text, Button, Grid | Your first sentence, and the four entries of the disc. |
| Figures | Grid | Four figures. They count up when **Enable Animation** is on in the entry. |
| Services | Heading, Text, Grid | Six services, each with an icon. |
| Changing to us | Image, Heading, Text, [Accordion](../widgets/utilities/accordion.md) | A picture and the questions that you hear most. |
| Clients | Heading, Testimonials | Three short quotes. |
| News | Heading, [Articles](../widgets/joomla/articles.md) | The category of your news. |
| Book a call | Heading, Text, Sublayout | The form is *Form: Book a call*, see [Forms](#forms). |

### Magazine: Home

![The first screen of Magazine](/img/astroid-templates/four-home-magazine.jpg)

This page fills itself. You write articles, and the newest ones appear here.

| Section | Widgets | What to change |
| --- | --- | --- |
| This week | Articles, Heading, Articles | The categories of all your stories. The first widget shows the newest story, the second one the three after it. |
| Newsletter | Heading, Text, Sublayout | The form is *Form: Newsletter*, see [Forms](#forms). |
| Table | Heading, Articles | The category of this shelf. |
| Away | Heading, Articles | The category of this shelf. |
| Four sections | Four times Heading and Articles | One category for each column. |

Each story needs an **Intro Image**, which you choose on the tab **Images and Links** of the article.

### Blog: Home

![The first screen of Blog](/img/astroid-templates/four-home-blog.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| Opening | Heading, Text | Who you are, in one sentence. |
| The latest note | Articles | The category of your notes. |
| Older notes | Heading, Articles, Button | The same category, and the link to the list of all notes. |
| Letters | Heading, Text, Sublayout | The form is *Form: Blog letters*, see [Forms](#forms). Remove the section if you do not send letters. |

## Other pages

| Page | How it is made |
| --- | --- |
| Work | Layout **Studio: Work**: a [Grid](../widgets/utilities/grid.md) with one entry for each project. |
| One project | Layout **Studio: One project**. For a second project, make a [copy of the layout](#copy-a-layout), or write the project as an article. |
| Services, prices, questions | Layouts **Company: Services**, **Company: Prices** and **Company: Questions**: Grid and [Accordion](../widgets/utilities/accordion.md) widgets. |
| A section of the magazine, all notes, news | A menu item of the type **Articles → Category Blog** without an Astroid Layout. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Log in | A menu item of the type **Users → Login Form**. |
| Page not found | The text is in **Miscellaneous → 404 Error**. See [Error Page](../miscellaneous/error-page.md). |
| Offline page | See [Offline Page](../miscellaneous/offline-page.md). |

![The prices of Company](/img/astroid-templates/four-prices.jpg)

An article has room for a sidebar on the right. It appears when a module is in the position `sidebar-right`, such as *New this week* in the demo. Without a module the text takes the whole width.

![An article of Magazine with a module in the sidebar](/img/astroid-templates/four-article.jpg)

## Forms

Every form of Four is saved as a [Sub Layout](../layout-builder/sub-layouts.md), so you change it in one place:

| Sub layout | Where the demo uses it |
| --- | --- |
| **Form: Contact** | Studio: Contact |
| **Form: Book a call** | Company: Home, Company: Contact |
| **Form: Newsletter** | Magazine: Home |
| **Form: Blog letters** | Blog: Home |
| **Form: Letter** | Blog: Write to me |
| **Form: Example** | Guide: Building blocks |

![The form of Studio next to the contact details](/img/astroid-templates/four-contact.jpg)

Before you go live, type your address into each form that you use:

1. Open **Template Options** and go to **Layout → Sub Layouts**.
2. Click the title of the form, for example **Form: Contact**.
3. Click the pencil of the **Form Builder** widget.
4. Replace `you@example.com` in **Recipient Email** with your own address and click **Save changes**.
5. Click **Save**.

![The sub layouts of Four, with "Form: Contact" open](/img/astroid-templates/four-form-sub-layout.png)

![The Recipient Email of a form](/img/astroid-templates/four-form-recipient.png)

The fields, the captcha and the answers are described in [Form Builder](../widgets/utilities/formbuilder.md). Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

:::caution
If you make a new form, save it as a sub layout too, and put it on the page with the **Sublayout** widget. Astroid 4.0 finds a form in the default layout and in sub layouts. A form that stands directly in the layout of a menu item answers *Invalid Form ID*.
:::

The forms for the newsletter and the letters send you the address of the visitor by email. They do not put it on a mailing list.

## Building blocks

The demo page **Building blocks** shows every part of the template in the colours of your look: buttons, cards, the disc, rows, questions, figures, quotes, pictures, a slideshow, articles and a form. Its layout is **Guide: Building blocks**.

![Buttons and cards on the page Building blocks](/img/astroid-templates/four-building-blocks.jpg)

To take a section from there to one of your pages:

1. Go to **Layout** and open **Guide: Building blocks**.
2. Click **Save Section as Sublayout** (the disk) in the bar of the section, give it a name and click **Save & Close**.
3. Open the layout of your page. In the section above the place where you want it, click **Load Section from Sublayout** (the cubes) and choose the name.
4. The section stands below. It is a copy, so you can change it freely. Click **Save**.

### Class names

Sections, columns and widgets get their look from a class name. Edit one of them and type the name into **Custom Class** on the **General** tab. In a widget this field is at the end of the tab. Two names at once are fine, with a space between them: `four-soft four-tight`.

![The class four-soft in the settings of a section](/img/astroid-templates/four-custom-class.png)

| Class | For | What it does |
| --- | --- | --- |
| `four-star` | Section with four columns | Four tiles that meet in a star. |
| `four-soft` | Section | A quiet background. |
| `four-strong` | Section, column | The background in your main colour. |
| `four-ink` | Section | The dark background. |
| `four-tight` | Section | Moves closer to the section above it. |
| `four-lead` | Text widget | Larger letters. |
| `four-rows` | List widget | A line between the entries. |
| `four-frame` | Image widget | One round corner. |
| `four-cards` | Grid widget | Cards on a quiet background. |
| `four-disc` | Grid widget with four entries | A disc of four quarters. |

## Footer and module positions

The footer of each look is a sub layout: **Footer: Studio**, **Footer: Company**, **Footer: Magazine** and **Footer: Blog**. Change it under **Layout → Sub Layouts**, and it changes on every page.

You can publish your own modules in these positions. An empty position leaves no gap.

| Position | Where it is |
| --- | --- |
| `header-tools` | In the header of Studio, Magazine and Blog, next to the switch for the dark mode. |
| `top-a`, `top-b` | The top bar of Company, left and right. |
| `breadcrumbs` | Above the content. |
| `main-top`, `main-bottom` | Before and after the content. |
| `sidebar-right` | Next to the content. |
| `footer-contact`, `footer-social`, `footer` | In the footer, with the contact details, the social profiles and the copyright line. |
| `offcanvas` | The panel of the [Off-Canvas Menu](../header/off-canvas-menu.md), when you switch it on. |

The positions around the content are part of the layouts **Every other page**.

## Delete what you do not need

A site made with the quickstart has the content of all four looks. When you have chosen one:

1. Make the home page of your look the default page, and its style the default style.
2. Move the menu item **Template** to the trash. The items below it go with it, so the guide and the links to the other looks are gone.
3. Delete the menus and the template styles of the looks that you do not use.
4. Delete the demo articles in the categories *City*, *Table*, *Craft*, *Away*, *News*, *Notes* and *Pages* that your look does not use.

You can leave the layouts of the other looks where they are.

## Good to know

- The fonts and the icons come from your own server. Only a page with a lightbox, such as **Studio: One project**, loads a file from the public server cdn.jsdelivr.net. To avoid this, turn the lightbox off in the [Image Group](../widgets/media/imagegroup.md) widget.
- The pictures of the demo are from [Unsplash](https://unsplash.com/license). The companies and people are invented.
- For your own CSS, use **Custom Code**, see [Custom CSS](../custom-code/custom-css.md). An update does not overwrite it.
- Four is free software under the GNU General Public License, version 3 or later. You can use it on as many sites as you like.
