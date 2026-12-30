---
sidebar_position: 5
---

# Construction

**Construction** is a template for builders, renovation companies and engineering firms on **Joomla 6**, built on **Astroid Framework 4**. The buildings, rooms, bridges and jobs are kept in **TZ Portfolio 5**. The template has three home pages for three kinds of work: a building that goes up week by week, an old house that is renovated room by room, and a bridge that shows what it carries.

![The home pages of Construction and its other pages](/img/astroid-templates/construction-overview.jpg)

This page shows you how to install Construction and how to build the pages of the [demo](https://construction.astroidframe.work/). Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Construction uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.3 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Buildings, rooms, bridges, jobs and people. |
| [Scaffold](https://tzportfolio.com/download/styles/downloadinfo/138-tpl_scaffold.html), a style for TZ Portfolio | 1.0.0 or newer | The lists and the pages of buildings, rooms, bridges and jobs, with their drawings. |
| Add-ons for TZ Portfolio | | **Number** and **Date** for the fields. **Team & Credits** for the page with the people. **Shortlist** for the markers and the page *My list*. **Leads** (1.1.0 or newer) for a question form. **Accordion** and **Testimonials** for the text of an article. |
| TZ Portfolio for page builders | 1.0.0 or newer | The **Projects** widget, which shows buildings, rooms and bridges on the home pages. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.4 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Construction 1.0.3 was tested with Joomla 6.2.2, Astroid 4.0.3, Astroid Pro 1.3.4, TZ Portfolio 5.1.3 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Construction

Construction comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_construction_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_construction_v….zip` | A Joomla 6 site that you already have. |

:::caution
An earlier template for Joomla is also called Construction and has a version number that starts with 3. It uses the same folder, `tz_construction`, but the two have nothing else in common. Do not install the new one over it: use the quickstart, or another Joomla site. From version 1.0.2 the package stops on such a site and changes nothing.
:::

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/construction` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Go to **System → Global Configuration → Server** and set your **Website Time Zone**. The countdown and the dates follow it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once and follow its steps to finish the setup.
3. Go to **TZ Portfolio → Styles**, click **Install / Update** and install the style **Scaffold**.
4. Upload the template package once more. Now that TZ Portfolio is set up, the installer adds the field groups **Building**, **Room**, **Bridge** and **Job** with their fields, and four article layouts. It only adds what is missing and changes nothing that is there.
5. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the add-ons from the table above. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
6. Install **TZ Portfolio for page builders** and, if you have it, Astroid Pro. Sections that need them stay hidden until they are installed.
7. Go to **System → Site Template Styles** and make **Construction** the default style.
8. Create your content and your pages as described below.

:::note
If TZ Portfolio was already set up before step 1, the fields and layouts are added at once and you can skip step 4.
:::

:::note
On an existing site, open each widget that you use and choose your own category and links, because those belong to your site. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Construction a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours and the display font of the page.

![A menu item with the Astroid Layout "Page: plan a building"](/img/astroid-templates/construction-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type**. For most pages this is **Articles → Single Article**: the title and the text of the article become the head of the page.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table below. Type a space before the class, for example ` skin-rebuild`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/construction-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Page Class | What it is |
| --- | --- | --- |
| **Home: Build** | ` skin-build` | A building that goes up week by week on the first screen. |
| **Home: Rebuild** | ` skin-rebuild` | An old house, cut in half, that the visitor renovates room by room. |
| **Home: Bridges** | ` skin-bridges` | A bridge that shows what it carries. |
| **Page: plan a building** | ` skin-build` | The visitor chooses storeys, frame, facade and roof, and sees the weeks and the cost. |
| **Page: open site days** (Pro) | ` skin-build` | Dates by month and a countdown to the next one. |
| **Page: rules on site** | ` skin-build` | Nine signs with the story behind each, ready to print. |
| **Page: how much concrete** (Pro) | ` skin-build` | A calculator for a slab. |
| **Page: plan your rebuild** | ` skin-rebuild` | The visitor ticks rooms and gets the price, the weeks and the order of the works. |
| **Page: what first** (Pro) | ` skin-rebuild` | Four questions lead to one of eight rooms. |
| **Page: inside a wall** (Pro) | ` skin-rebuild` | A wall, cut open, with points to press. |
| **Page: load test** | ` skin-bridges` | Five kinds of bridge, a span and a row of lorries: does it hold? |
| **Page: road closures** (Pro) | ` skin-bridges` | Closed roads by month. |
| **Page: about** (Pro for the history) | none | The history, the people and what you promise. |
| **Page: for subcontractors** | none | How you work together, and a form. |
| **Page: questions** | none | Questions and answers in groups. |
| **Page: contact** | none | The contact form and where to find you. |
| **Page: elements** | none | Every building block on one page. |
| **Construction page** | none, or a skin | Every other page: header, content, footer. |

**Construction page** is the default layout. A menu item without an Astroid Layout uses it. The lists of buildings, rooms, bridges and jobs, the journal and the login page are made this way.

Layouts marked with *Pro* have a section that needs [Astroid Pro](#pages-with-astroid-pro).

### Skins

| Page Class | Look |
| --- | --- |
| none, or ` skin-build` | New buildings, in pale blue and yellow with a tall, heavy display font. |
| ` skin-rebuild` | Renovation, in lilac and coral with a round, bold display font. |
| ` skin-bridges` | Bridges, in red on cream with a slab serif display font. |

A skin works on every menu item, also on a list of TZ Portfolio. Each skin has a light and a dark side, which the visitor switches in the header.

The menu items of the demo have a second class, such as `cn-home` or `cn-rooms`. It changes nothing by itself. You can use it to address one page in your own [Custom CSS](../custom-code/custom-css.md).

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Construction** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Construction in Template Options](/img/astroid-templates/construction-layouts.png)

Construction adds three widgets of its own to the Layout Builder: **Building site**, **House in two halves** and **Bridge under load**. You find them under **Construction** when you add an element. Their settings are listed in [Construction widgets](#construction-widgets).

![The Construction widgets in the "Select an Element" dialog](/img/astroid-templates/construction-add-element.png)

:::tip
An update of Construction does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The three home layouts have no component area, so the content of the menu item is not shown. The widgets of the layout make the whole page.

1. Create a menu item of the type **Articles → Featured Articles**. A **Single Article** works too.
2. Choose **Home: Build**, **Home: Rebuild** or **Home: Bridges** in **Astroid Layout**.
3. Enter the **Page Class** of the layout.
4. To make it the first page of the site, set **Default Page** to **Yes**.

You do not need all three. Delete the menu items of the kinds of work that you do not offer.

### Home: Build

| Section | Widgets | What to change |
| --- | --- | --- |
| The site | [Building site](#building-site) | The building, and what happens week by week. |
| Buildings | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), Projects | The category of your buildings. |
| The hole | Heading, Text, [Button](../widgets/utilities/button.md), [Raw HTML](../widgets/advanced/raw-html.md) | How many lorries it takes to dig a hole. |
| Climbing | Heading, Text, Raw HTML, Button | The link to your jobs. |
| Through the fence | Heading, Text, [Articles](../widgets/joomla/articles.md) | The category of your journal. |
| Open day | Heading, [Countdown](../widgets/utilities/countdown.md) (Pro), Text, Button | The date of the next open day. |
| What people say | [Testimonials](../widgets/utilities/testimonials.md) | The quotes. |

### Home: Rebuild

| Section | Widgets | What to change |
| --- | --- | --- |
| The house | [House in two halves](#house-in-two-halves) | The rooms, their prices and sentences. |
| Rooms | Heading, Text, Projects | The category of your rooms. |
| Wallpaper | Heading, Text, Raw HTML | What you find behind old wallpaper. |
| In your walls | Raw HTML, Heading, Button | The link to the page with the wall. |
| Where to begin | Heading, Button | The link to the page with the questions. |
| What people say | Testimonials | The quotes. |

### Home: Bridges

| Section | Widgets | What to change |
| --- | --- | --- |
| The bridge | [Bridge under load](#bridge-under-load) | The kind of bridge and its span. |
| One scale | Heading, Text, Projects | The category of your bridges. |
| A night | Heading, Raw HTML | The hours of one night on site. |
| The sums | Heading, Text, Button, Raw HTML | The link to the load test. |
| What people say | Testimonials | The quotes. |

The **Projects** widget belongs to the plugin **TZ Portfolio for page builders**. You find it under **TZ Portfolio** when you add an element.

## Buildings, rooms, bridges and jobs

They are articles of TZ Portfolio. A site made with the quickstart has the categories, fields and layouts below already.

![A list of rooms made with TZ Portfolio](/img/astroid-templates/construction-rooms.jpg)

### 1. Create the categories

Go to **Components → TZ Portfolio → Categories** and create a category for each kind that you need: **Buildings**, **Rooms**, **Bridges** or **Work with us**. Choose the matching group in **Group Field**, so that every article in the category gets the right fields.

### 2. Assign the article layouts

The template brings one TZ Portfolio layout for each kind: **Construction - Building**, **Construction - Room**, **Construction - Bridge** and **Construction - Job**.

1. Go to **TZ Portfolio → Layouts** and open the layout.
2. Open the tab **Categories Assignment** and tick your category.
3. Save the layout.

### 3. Add an article

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name as the **Title** and write the text.
3. Choose the **Main Category** and the **Group Field**.
4. If you have a photo, choose **Image** as the **Media Type** and add it on the **Image** tab.
5. Fill in the fields on the **Fields** tab.
6. Save the article.

:::tip
You do not have to draw anything. The building with its crane, the room before and after and the bridge in its true proportions are drawn from the fields.
:::

![The fields of a building](/img/astroid-templates/construction-building-fields.png)

### Fields of a building

| Field | What you enter |
| --- | --- |
| **Storeys** | A number. |
| **Bays** | How long the building is: a number, each bay is 3.6 metres. |
| **Frame** | Concrete, Timber or Steel. |
| **Facade** | Brick, Render, Timber or Tiles. |
| **Roof** | Garden, Solar, Gable or Flat. |
| **Weeks** | The time of building, as a number. |
| **What is in it** | For example `42 flats, 1 bakery`. |
| **Floor area** | For example `2,900 m²`. |
| **Cost** | For example `€ 5.8 million`. |
| **Place** | The city. |
| **Year** | The year in which it was finished. |

![The page of a building](/img/astroid-templates/construction-building-page.jpg)

### Fields of a room

| Field | What you enter |
| --- | --- |
| **Room** | Attic, Bathroom, Bedroom, Kitchen, Living room, Hall and stairs, Boiler room or Cellar. It decides which room is drawn. |
| **From** | The lowest price, as a number without the sign. |
| **Weeks** | A number. |
| **Dust** | For example `A lot, for eight days`. |
| **What comes first** | For example `The wall`. |

![The fields of a room](/img/astroid-templates/construction-room-fields.png)

You enter the price and the weeks of a room once. They then appear in the list, on the page of the room, in the house of **Home: Rebuild** and in the planner.

![The page of a room](/img/astroid-templates/construction-room-page.jpg)

### Fields of a bridge

| Field | What you enter |
| --- | --- |
| **Kind of bridge** | Truss, Arch, Tied arch, Cable-stayed or Suspension. |
| **Span** | In metres, as a number. |
| **Height above the road** | In metres, as a number. |
| **Over** | What the bridge crosses, for example `A mill stream`. |
| **Carries** | For example `Tractors, geese`. |
| **Steel** | For example `40 t`. |
| **Place** | The city. |
| **Year** | The year in which it was finished. |

![The fields of a bridge](/img/astroid-templates/construction-bridge-fields.png)

All bridges of a list are drawn to the same scale, so that visitors can compare them.

![A list of bridges, all drawn to one scale](/img/astroid-templates/construction-bridges-list.jpg)

### Fields of a job

| Field | What you enter |
| --- | --- |
| **Working hours** | For example `7:00 to 15:30`. |
| **Pay** | For example `€ 3,450 to 4,100`. |
| **Apply by** | The last day to apply. |
| **Place** | The city or the area. |

![The fields of a job](/img/astroid-templates/construction-job-fields.png)

:::caution
Do not rename the fields. The style tells the four kinds apart by them: an article with **Storeys** is a building, with a **Room** a room, with a **Kind of bridge** a bridge and with **Working hours** a job. If you create a field by hand, write its title exactly as in the tables.
:::

For more about fields, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 4. Set the buttons of the pages

The page of a building, a room or a bridge can have two buttons: one opens your contact form, the other one opens the planner with the values of this article filled in. The quickstart has both. After an installation of the template only, the links are empty and the buttons are not shown.

1. Go to **TZ Portfolio → Layouts**, open the layout and click the **Options** tab.
2. Enter your links. Replace the numbers with the **ID** of your own menu items.
3. Save the layout, and do the same in the other layouts that you use.

| Option | What to enter |
| --- | --- |
| **Link to Ask About It** | Your contact page: `index.php?Itemid=140&order={title}` |
| **Second Link of Buildings** | The page with **Page: plan a building**: `index.php?Itemid=116&floors={storeys}&bays={bays}&frame={frame}&skin={facade}&roof={roof}` |
| **Second Link of Rooms** | The page with **Page: plan your rebuild**: `index.php?Itemid=122&room={room}` |
| **Second Link of Bridges** | The page with **Page: load test**: `index.php?Itemid=127&type={type}&span={span}` |
| **Currency Sign**, **Currency Code** | The sign that stands before the price of a room, and the three letters for search engines, for example `EUR`. |
| **Shortlist Button** | Shows the marker of the Shortlist add-on on cards and pages. |

![The options of the layout "Construction - Building"](/img/astroid-templates/construction-layout-options.png)

### 5. Create the list pages

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. Select your category in **Choose a Category**.
3. Select the matching layout in **TZ Portfolio Layout**, for example **Construction - Building**.
4. Leave **Astroid Layout** on the default.
5. On the **Basic Options** tab set **Show Filter** to **Hide**, set the **Article Limit** and choose the columns.
6. Enter the **Page Class** of the skin.

| List | Columns in the demo |
| --- | --- |
| Buildings | 1 on phones, 2 on all larger screens |
| Rooms | 1 on phones, 2 on tablets, 4 on large screens |
| Bridges, jobs | 1 on all screens |

![A list of buildings as a menu item](/img/astroid-templates/construction-menu-portfolio.png)

The page of a single building or room needs no menu item. Visitors open it from the list.

## Planners and the load test

These three layouts have no component area. The title and the text of the page are in the widget, so edit them there and not in the article.

The planners have a button **Send it to us**. It opens your contact form with the choices of the visitor in the message. It finds the form by itself: you only need a published menu item of the type **Contacts → Single Contact**. If there are several, the first one is used.

### Plan a building

![A building with its storeys, frame, facade and roof, the weeks and the cost](/img/astroid-templates/construction-plan-a-building.jpg)

1. Create a **Single Article** menu item with the layout **Page: plan a building**.
2. Open the layout in Template Options and edit the [Building site](#building-site) widget. Enter your own frames, facades and roofs with their prices per square metre.

The visitor chooses the storeys, the length, the frame, the facade and the roof, and sees the weeks, the cost, the flats and the CO₂. A bar under the drawing goes through the weeks.

### Plan your rebuild

![A renovation with the rooms to tick, in dark mode](/img/astroid-templates/construction-plan-your-rebuild.jpg)

1. Create a **Single Article** menu item with the layout **Page: plan your rebuild** and the **Page Class** ` skin-rebuild`.
2. Edit the [House in two halves](#house-in-two-halves) widget. Select the category of your rooms, so that their prices and weeks are used. Then write your own **Order of the works**.

The visitor ticks the rooms, and the house changes with every tick. The page adds up the price and the weeks and puts the works in the right order.

### Load test

![A truss bridge with a row of lorries](/img/astroid-templates/construction-load-test.jpg)

1. Create a **Single Article** menu item with the layout **Page: load test** and the **Page Class** ` skin-bridges`.
2. Edit the [Bridge under load](#bridge-under-load) widget: the texts, and the bridge that is shown at the start.

:::note
Prices, weeks, CO₂ and forces are estimates that help a visitor to start a conversation. They are not a quote and not a structural calculation. Enter your own figures, and say so on your site.
:::

## Other pages

| Page | How it is made |
| --- | --- |
| Rules on site | Layout **Page: rules on site**. The nine signs and the button that prints them are in a [Raw HTML](../widgets/advanced/raw-html.md) widget. |
| Who we are | Layout **Page: about**: a timeline (Pro), Raw HTML, [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), [Grid](../widgets/utilities/grid.md) and [Button](../widgets/utilities/button.md). |
| For subcontractors | Layout **Page: for subcontractors**: Raw HTML and a [Form Builder](../widgets/utilities/formbuilder.md) widget. It mails to `trades@example.com`: change the **Recipient Email** to your own address. |
| Questions | Layout **Page: questions**: three [Accordion](../widgets/utilities/accordion.md) widgets. |
| Elements | Layout **Page: elements**: use it as a style guide of your site. |
| People | A menu item of the type **TZ Portfolio → Addon - Team**. It needs the add-on **Team & Credits**. |
| Work with us | A [list page](#5-create-the-list-pages) with the category of your jobs. |
| My list | A menu item of the type **TZ Portfolio → Addon - Shortlist**. It shows what the visitor has marked. |
| Journal | A menu item of the type **Articles → Category Blog**. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Contact | A menu item of the type **Contacts → Single Contact** with the layout **Page: contact**. |
| Log in | A menu item of the type **Users → Login Form**. |
| Page not found | The template shows its own page with a hole in the ground. See [Error Page](../miscellaneous/error-page.md) to use your own text. |
| Offline page | A fence with holes to look through, and the days until you open. Set the date as described in [Offline Page](../miscellaneous/offline-page.md). The text is the **Offline Message** of Joomla. |

### Links to the contact form

Many buttons of the demo open the contact form with a message that is filled in already. You can do this with any button:

1. Find the **ID** of the menu item of your contact page in the last column of the list under **Menus**.
2. Enter this link in the button, with your own ID and text. A semicolon separates the parts of the message:

```text
index.php?Itemid=140&order=Open Saturday; 30 January; Two people
```

The first part becomes the subject, and all parts together the message. The visitor sees them above the form under *You bring this along*.

![The contact form with a building from the planner](/img/astroid-templates/construction-contact-form.jpg)

The form is shown when **Contact Form** is set to **Show** for the contact or for its menu item. Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

## Pages with Astroid Pro

:::info
This part needs [Astroid Pro](../astroid-pro/pro-features.md), a separate plugin. Without it these sections stay hidden, and everything else in Construction works the same.
:::

| Where | Widget | What to change |
| --- | --- | --- |
| **Home: Build** | [Countdown](../widgets/utilities/countdown.md) | The date of the next open day. |
| **Page: open site days** | Countdown and [Events](../widgets/utilities/events.md) | The dates. Each one links to the [contact form](#links-to-the-contact-form) with its name and date. |
| **Page: how much concrete** | [Estimator](../widgets/utilities/estimator.md) | The questions, the formula and the link of the button. Keep the class `cn-calc`: it takes the choices and the result to the contact form. |
| **Page: what first** | [Finder](../widgets/utilities/finder.md) | The questions and, as results, your rooms. |
| **Page: inside a wall** | [Hotspot](../widgets/media/hotspot.md) | The points on the wall and their explanations. The class is `cn-read`. |
| **Page: road closures** | Events | The closed roads and their dates. |
| **Page: about** | [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The years. The class is `cn-years`. |
| **Page: elements** | [Pricing Table](../widgets/utilities/pricing-table.md) and [Before After](../widgets/media/before-after.md) | Examples that you can copy. |

You enter the classes in the **Custom Class** field of the widget.

![Open site days, by month](/img/astroid-templates/construction-open-site-days.jpg)

![How much concrete a slab needs](/img/astroid-templates/construction-concrete.jpg)

![Four questions that lead to a room](/img/astroid-templates/construction-what-first.jpg)

![A wall, cut open, with points to press](/img/astroid-templates/construction-inside-a-wall.jpg)

## Construction widgets

To add a widget, click **Add Element** in a column of the Layout Builder and open **Construction**.

For a link to a page of your own site, enter `index.php?Itemid=123`, where `123` is the **ID** of its menu item. For another site, enter the full address.

The two buttons of each widget are shown in the layout for the first screen.

### Building site

![The settings of the Building site widget](/img/astroid-templates/construction-widget-site.png)

| Layout | What it shows |
| --- | --- |
| **The building site on the first screen** | A building that goes up week by week. The visitor pulls the bar or presses play. |
| **A building to plan** | The same building with everything to choose, its weeks and its cost. |

| Setting | What it does |
| --- | --- |
| **Storeys** | From 1 to 14. |
| **Length in bays of 3.6 metres** | From 3 to 12. |
| **Frame**, **Facade**, **Roof** | The building at the start. |
| **Name on the net** | Hangs on the scaffold. Leave it empty for a plain net. |
| **The first weeks run by themselves** | Starts the film when the page opens. |
| **Title**, **Tag of the title**, **Text** | |
| **Week by week** | First screen only. One moment on each line: `Week \| Title \| Sentence`. |
| **Frames** | Planner only. One on each line: `Name \| concrete, timber or steel \| price per square metre \| kilograms of CO2 per square metre`. |
| **Facades** | Planner only. One on each line: `Name \| brick, render, timber or tile \| price per square metre of floor`. |
| **Roofs** | Planner only. One on each line: `Name \| garden, solar, gable or plain \| price per square metre of floor`. |
| **Size of a flat in square metres** | From 20 to 200. The planner counts the flats with it. |
| Two buttons | A text and a link for each. |

### House in two halves

![The settings of the House in two halves widget](/img/astroid-templates/construction-widget-house.png)

| Layout | What it shows |
| --- | --- |
| **The house on the first screen** | An old house, cut open. A room is renovated when the visitor presses it. |
| **A renovation to plan** | The house with a list of rooms to tick, the price, the weeks and the order of the works. |

| Setting | What it does |
| --- | --- |
| **The first rooms are done by themselves** | Starts the film when the page opens. |
| **Title**, **Tag of the title**, **Text** | |
| **Rooms and prices** | One room on each line: `room \| Name \| price \| weeks \| Sentence`. The first word is one of `kitchen`, `bath`, `living`, `hall`, `bed`, `heating`, `workshop` or `attic`. |
| **TZ Portfolio category with rooms** | The price, the weeks and the page of a room then come from its article. Categories below it are included. |
| **Order of the works** | Planner only. One room on each line: `room \| Why it comes now`. |
| **How far** | Planner only. How thorough the work is: `Name \| what the price is multiplied with`. |
| Two buttons | A text and a link for each. |

### Bridge under load

![The settings of the Bridge under load widget](/img/astroid-templates/construction-widget-bridge.png)

| Layout | What it shows |
| --- | --- |
| **The bridge on the first screen** | The visitor points at the road and sees which parts push and which parts pull. |
| **The laboratory** | Five kinds of bridge, a span and lorries to push across. |

| Setting | What it does |
| --- | --- |
| **Kind of bridge** | Truss, Arch, Tied arch, Cable-stayed or Suspension. |
| **Span in metres** | From 40 to 1200. |
| **Lorries cross by themselves** | Starts the film when the page opens. |
| **Title**, **Tag of the title**, **Text** | |
| Two buttons | A text and a link for each. |

## Header, footer and template options

| Part | Where you change it |
| --- | --- |
| Header and footer of all pages | The [Sub Layouts](../layout-builder/sub-layouts.md) **Construction header** and **Construction footer**, under **Template Options → Layout → Sub Layouts**. |
| Logo and favicon | [Logo Options](../header/logo-options.md) and [Favicon](../basic-settings/favicon.md). |
| Menu | See [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md) and [Off Canvas Menu](../header/off-canvas-menu.md). |
| Icons and the button next to the menu | A **Custom** module in the position `header-tools`. |
| Sign-up form in the footer | The [Form Builder](../widgets/utilities/formbuilder.md) widget in **Construction footer**. It mails to `newsletter@example.com`: change the **Recipient Email** to your own address. |
| The three kinds of work in the footer | A Raw HTML widget in **Construction footer**. |
| Links in the footer | **Menu** modules in the positions `footer-1` to `footer-4`, and a **Custom** module with the legal line in the position `footer`. |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). |
| Fonts | [Typography](../styling/typography.md). The display fonts of the skins come with the template. |
| Social links | [Social Profile](../miscellaneous/social-profile.md). |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md). |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md). |

## Good to know

- Plans, open days and calculations are a request, not an order. The choice goes into the contact form and you answer it. The template has no cart, no payment and no booking engine.
- **My list** is kept in the browser of the visitor.
- All animation stops for visitors who ask their device for less motion.
- The contact and the forms of the quickstart use addresses at `example.com`. Replace them with your own.
- The free version of TZ Portfolio holds a limited number of articles. The demo uses 31. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
