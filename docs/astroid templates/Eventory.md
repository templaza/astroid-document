---
sidebar_position: 3
---

# Eventory

**Eventory** is an event template for **Joomla 6**, built on **Astroid Framework 4**. The events, the sessions of their programmes and the people on stage are kept in **TZ Portfolio 5** and its add-ons. The template has three home pages for three kinds of event: a conference or a meeting, a night of music, and a fashion show.

![The three home pages of Eventory: Conference, Night of music and Fashion show](/img/astroid-templates/eventory-overview.jpg)

This page shows you how to install Eventory and how to build every page of the demo. Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Eventory uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.0 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Events and the sessions of their programmes. |
| Add-ons for TZ Portfolio | | **Date**, **Location**, **Number** and **URL** for the fields of an event. **Team & Credits** for the people. **Shortlist**, **Leads**, **Google Map**, **Accordion** and **Gallery** for the page of an event. |
| TZ Portfolio for page builders | 1.0.0 or newer | The **Projects** widget, which shows events on the home pages. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.3 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Eventory 1.0.1 was tested with Joomla 6.2.2, Astroid 4.0.2, Astroid Pro 1.3.3, TZ Portfolio 5.1.2 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Eventory

Eventory comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_eventory_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_eventory_v….zip` | A Joomla 6 site that you already have. |

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/events` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Go to **System → Global Configuration → Server** and set your **Website Time Zone**. The dates and times that you enter for events and sessions are read in this time zone.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once and follow its four steps to finish the setup.
3. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the add-ons from the table above. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
4. Upload the template package once more. Now that TZ Portfolio is set up, the installer adds what an event needs: the field groups **Event** and **Session**, their 16 fields and the layouts **Eventory - Event** and **Eventory - Session**. It only adds what is missing and changes nothing that is there.
5. Install **TZ Portfolio for page builders** and, if you have it, Astroid Pro. Sections that need them stay hidden until they are installed.
6. Go to **System → Site Template Styles** and make **Eventory** the default style.
7. Create your content and your pages as described below.

:::note
If TZ Portfolio was already set up before step 1, the fields and layouts are added at once and you can skip step 4.
:::

:::note
On an existing site the layouts arrive with the texts of the demo, but without categories and links, because those belong to your site. Open each widget that you use and choose your own category and links. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Eventory a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours and the display font of the page.

![A menu item with the Astroid Layout "Programme: by hour"](/img/astroid-templates/eventory-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type** from the table below. For most pages this is **Articles → Single Article**: the title of the article becomes the heading of the page and its text becomes the line next to the heading.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table. Type a space before the class, for example ` skin-helio`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/eventory-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Menu Item Type | Page Class | What it is |
| --- | --- | --- | --- |
| Home: Conference | Articles → Featured Articles | none | A road sign, a name badge, the programme by room. |
| Home: Night of music | Articles → Single Article | ` skin-helio` | Letters that turn to the sun, a page that takes the colour of the hour. |
| Home: Fashion show | Articles → Single Article | ` skin-interval` | The looks walk out of the letters while the visitor scrolls. |
| Programme: by room | Articles → Single Article | none | Rooms side by side. |
| Programme: by hour | Articles → Single Article | ` skin-helio` | A dial from sunset to sunrise. |
| Programme: running order | Articles → Single Article | ` skin-interval` | Names in large type. |
| Page: tickets, Page: calendar, Page: venue, Page: find your event, Page: plan an event, Page: past editions | Articles → Single Article | none | See [Pages with Astroid Pro](#pages-with-astroid-pro). |
| Page: badge maker, Page: about, Page: partners, Page: questions, Page: elements | Articles → Single Article | none | See [Other pages](#other-pages). |
| Eventory page (the default) | TZ Portfolio → Portfolio | ` ev-list` | The list of events. See [Events](#events). |
| Eventory page (the default) | TZ Portfolio → Addon - Team | ` ev-people` | Everybody on stage. See [People](#people). |
| Eventory page (the default) | TZ Portfolio → Addon - Shortlist | ` ev-mylist` | The events a visitor has kept. |
| Eventory page (the default) | Contacts → Single Contact | ` ev-contact` | The contact page. |
| Eventory page (the default) | Smart Search → Search | ` ev-search` | The search page. |
| Eventory page (the default) | Users → Login Form | ` ev-account` | The login page. |

The three home layouts have no **Component Area**, so the article of the menu item is not shown on them. Do not make a TZ Portfolio view the home page of the site: the pages of all events would then belong to the menu item Home.

### Skins

| Page Class | Look |
| --- | --- |
| none | The look of the conference: white, green and the type of a road sign. |
| ` skin-helio` | The look of the night: pale blue and night blue with an orange sun, and a round display font. |
| ` skin-interval` | The look of the fashion show: pink and red, with a tall and narrow display font. |

A skin works on every menu item. In the demo the sessions of the night are listed by a menu item with the classes ` ev-list skin-helio`.

Every look has a dark version. The visitor switches with the moon in the header, see [Color Mode](../basic-settings/color-mode.md).

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Eventory** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit Element** button of a widget, change its settings and click **Save changes**.
5. Click **Save** in the bar of the layout.

![The layouts of Eventory in Template Options](/img/astroid-templates/eventory-layouts.png)

Eventory adds two widgets of its own to the Layout Builder: **Programme** and **Name badge**. You find them under **Eventory** when you add an element. Their settings are listed in [Eventory widgets](#eventory-widgets). Everything else on the pages is a widget of Astroid, Astroid Pro or TZ Portfolio with a CSS class of the template.

![The Eventory widgets in the "Select an Element" dialog](/img/astroid-templates/eventory-add-element.png)

:::tip
An update of Eventory does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Events

An event is an article of TZ Portfolio. A site made with the quickstart has the categories, fields and layouts below already. On an existing site the installer has added the fields and layouts, see [Template only](#template-only-an-existing-joomla-6-site).

### 1. Create the categories

1. Go to **Components → TZ Portfolio → Categories** and create a category **Events**. Choose **Event** in **Group Field**.
2. You can create a category for each kind of event below **Events**, for example *Conferences* or *Music*, with the same **Group Field**. Visitors can filter the list of events by these categories.
3. Go to **TZ Portfolio → Layouts**, open **Eventory - Event**, open the tab **Categories Assignment**, tick your event categories and save.

![The layout "Eventory - Event" with its categories](/img/astroid-templates/eventory-layout-categories.png)

The layout decides what the page of an event shows and in which order. You can change it in the layout builder of TZ Portfolio on the tab **Layout**.

### 2. Add an event

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the **Title** and choose the **Main Category**.
3. Choose **Image** in **Media Type** and upload the picture on the tab **Image**.
4. Write the text on the tab **Content**. The part above the *Read more* line is the introduction.
5. Click **Save**, open the tab **Fields** and fill in the fields of the group **Event**.

![The fields of an event](/img/astroid-templates/eventory-event-fields.png)

| Field | Type | What you enter |
| --- | --- | --- |
| Date | Date | The first day. An article with a date is an event for the template. |
| Last day | Date | The last day, for an event of several days. |
| Doors | Text | The time the doors open, for example `09:30`. |
| Place | Location | The address, written as *Venue, street, city*. **Find coordinates** looks up the position for the map. |
| Price from | Number | The lowest price. `0` is shown as free. |
| Tickets | URL | The address of your ticket shop. When it is empty, the button **Get tickets** opens your page with the layout **Page: tickets**. |
| Status | Dropdown List | *On sale*, *Few left*, *Sold out*, *Free entry* or *Cancelled*. A sold out or cancelled event has no ticket button. |
| Colour | Dropdown List | The colour of the sign of this event: *green*, *blue*, *red*, *orange*, *yellow* or *brown*. |
| One line | Text | One sentence for the cards. When it is empty, the introduction is used. |
| Category with the programme | Text | The title of the TZ Portfolio category that holds the sessions of this event. See [Programme](#programme). |

An event that is over is marked as past by itself and loses its ticket button.

The other tabs of the article belong to the add-ons and fill the rest of the page:

| Tab or panel | Add-on | On the page of the event |
| --- | --- | --- |
| Team & Credits | Team & Credits | The people of the event, see [People](#people). |
| Accordion | Accordion | Good to know, as questions that open. |
| Gallery | Gallery | Photos with a viewer. |
| Google Map (panel on the right) | Google Map | The map. It may need your own Google Maps API key in the options of the add-on. |
| none | Leads | The question form. Its heading, fields and recipient are in the options of the add-on under **TZ Portfolio → Addons**. |
| none | Shortlist | The heart that keeps an event on the visitor's own list. |

![The page of an event](/img/astroid-templates/eventory-event-page.jpg)

### 3. Create the page with all events

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. Choose your event categories in **Choose a Category**.
3. Leave **Astroid Layout** empty and enter the **Page Class** ` ev-list`.

The events are listed as signs with date, place, price and status. The menu item also gives the pages of the events their address.

For the page **My list**, create a menu item of the type **TZ Portfolio → Addon - Shortlist** with the **Page Class** ` ev-mylist`.

### Show events on other pages

The home layouts and **Page: about** end with a few events. This is the **Projects** widget of TZ Portfolio for page builders, with the CSS class `ev-more-events`. Open the widget and choose your event categories.

### Fields that you create by hand

The fields of the quickstart and the ones the installer adds carry a name that the template knows. TZ Portfolio has no input for this name, so a field that you create yourself under **TZ Portfolio → Fields** is known by its **Title**. Use the titles from the tables on this page, in English, and the same **Type**. Fields with another title are listed below the known ones on the page of the event.

## Programme

A session is a talk, a set or a show. It is an article of TZ Portfolio too, in a category of its own for each event.

### 1. Create the category for the sessions

1. Go to **TZ Portfolio → Categories** and create a category for the sessions of one event, for example *Crossings*. Choose **Session** in **Group Field**.
2. Go to **TZ Portfolio → Layouts**, open **Eventory - Session**, tick the category on the tab **Categories Assignment** and save.
3. Open the event and enter the title of this category in the field **Category with the programme**. The page of the event now lists its sessions, and the page of a session links back to the event.

### 2. Add the sessions

Create an article for each session in this category. Choose **No Media** in **Media Type**, click **Save** and fill in the fields of the group **Session**:

![The fields of a session](/img/astroid-templates/eventory-session-fields.png)

| Field | Type | What you enter |
| --- | --- | --- |
| Day | Date | The day of the session. An article with a day is a session for the template. |
| Starts, Ends | Text | The times, for example `09:30` and `10:15`. An end before the start is on the next day, for a night programme. |
| Room or stage | Text | Sessions with the same room stand in one column, or on one ring of the dial. |
| Track | Text | The theme. It picks the colour of the session, see **Tracks** in the [Programme](#programme-widget) widget. |
| Kind | Text | For example *Talk*, *Workshop* or *Live set*. |

To put people on a session, open the tab **Team & Credits**, see [People](#people).

### 3. Create the page with the programme

1. Create an article in **Content → Articles** with the heading of the page as its title, for example *The programme*.
2. Create a menu item of the type **Articles → Single Article** for it and choose one of the three programme layouts in **Astroid Layout**.
3. Open the layout in **Template Options → Layout**, edit the **Programme** widget and choose your category in **TZ Portfolio category**.

![The three programme layouts: by room, by hour and running order](/img/astroid-templates/eventory-programme-layouts.jpg)

Visitors press the plus of a session to put it on **My plan**. The plan is kept in their browser, marks sessions that overlap and saves all of them as one calendar file.

### 4. Give the sessions their address

Create a menu item of the type **TZ Portfolio → Portfolio** for the category of the sessions, with the **Page Class** ` ev-list` and the skin of the event, for example ` ev-list skin-helio`. Put it in a menu that is not shown on the site. The pages of the sessions then get a short address and the look of their event.

## People

Speakers, artists and designers come from the add-on **Team & Credits** of TZ Portfolio.

1. Go to **TZ Portfolio → Addons** and click **Data Manager** next to **Content - Team & Credits**. Add each person with name, job, photo and a short text.
2. Open a session or an event and go to the tab **Team & Credits**. Add a row with a role, for example *Speaker*, and choose the people.
3. For the page with everybody, create a menu item of the type **TZ Portfolio → Addon - Team** with the **Page Class** ` ev-people`.

The people of a session show on its sign in the programme and in the layout **People** of the Programme widget. Each person has a page with the sessions they are part of.

## Home pages

Create a menu item for each home page you want, with the layout and the page class from [Layouts of the template](#layouts-of-the-template). Then open the layout and replace the demo content.

### Home: Conference

| Section | Widget | What to change |
| --- | --- | --- |
| Sign and badge | [Name badge](#name-badge-widget) | The title, the directions on the sign and the text of the badge. |
| Photo | [Image](../widgets/media/image.md) | The picture. |
| What it is | [Text](../widgets/typography/text.md), [Countdown](../widgets/utilities/countdown.md) (Pro) | The introduction and the date the doors open. |
| Programme, Speakers | [Programme](#programme-widget) | The category of your sessions, in the layouts **Rooms side by side** and **People**. |
| Tickets | [Pricing Table](../widgets/utilities/pricing-table.md) (Pro) | See [Tickets](#tickets). |
| Venue | [Hotspot](../widgets/media/hotspot.md) (Pro) | The plan of the venue and its points. |
| Getting there | [Raw HTML](../widgets/advanced/raw-html.md) | Rows with a word, a sentence and a detail. |
| Partners | [Marquee](../widgets/utilities/marquee.md) (Pro) | The names of your partners. |
| Other events | Projects (TZ Portfolio) | Your event categories. |

### Home: Night of music

Each section of this page is an hour of the night. The **Custom Class** of the section tells the template the time and the sky, for example `ev-hour ev-at-2157 ev-sky-dusk` for 21:57 at dusk. The skies are `day`, `dusk`, `blue`, `dark`, `deep`, `dawn` and `sun`. The clock in the corner and the colour of the page follow the section in view. See **Custom Class** in the [Layout Builder](../layout-builder/layout-builder.md).

| Section | Widget | What to change |
| --- | --- | --- |
| Opening | [Heading](../widgets/typography/heading.md) with the class `ev-turn` | The name of the night. Its letters turn to the sun. |
| Sunset | [Text](../widgets/typography/text.md), [Countdown](../widgets/utilities/countdown.md) (Pro) | The introduction and the date. |
| Stages | [Grid](../widgets/utilities/grid.md) | One card for each stage. |
| The night | [Programme](#programme-widget) | The category of your sessions, in the layout **Night on a dial**, with the times of sunset and sunrise. |
| Artists | [Programme](#programme-widget) | The same category in the layout **People**. |
| Tickets | [Pricing Table](../widgets/utilities/pricing-table.md) (Pro) | See [Tickets](#tickets). |
| Sunrise | [Text](../widgets/typography/text.md), [Image](../widgets/media/image.md), [Raw HTML](../widgets/advanced/raw-html.md) | The end of the night and how to get home. |

### Home: Fashion show

| Section | Widget | What to change |
| --- | --- | --- |
| Runway | [Heading](../widgets/typography/heading.md), [Grid](../widgets/utilities/grid.md) with the class `ev-looks` | The name of the show and one grid item with a photo for each look. The looks walk out of the letters while the visitor scrolls. |
| Eleven minutes | [Text](../widgets/typography/text.md) | The introduction. |
| Backstage | [Grid](../widgets/utilities/grid.md) | Three photos. |
| Running order, Designers | [Programme](#programme-widget) | The category of your shows, in the layouts **Running order** and **People**. |
| A look | [Hotspot](../widgets/media/hotspot.md) (Pro) | One photo with points on the details of the look. |
| RSVP | [Form Builder](../widgets/utilities/formbuilder.md) | The fields and the e-mail address that receives the answers. |
| Venue | [Raw HTML](../widgets/advanced/raw-html.md) | Address and times. |

## Pages with Astroid Pro

These pages and sections use widgets of [Astroid Pro](../astroid-pro/pro-features.md). Without Astroid Pro they stay hidden and the rest of the template works the same.

![Tickets, calendar, event finder, event planner, venue plan and past editions](/img/astroid-templates/eventory-astroid-pro.jpg)

Create each page as a **Single Article** menu item with its layout, as described in [Create a page](#create-a-page).

| Astroid Layout | Widget | What to change |
| --- | --- | --- |
| Page: tickets | [Pricing Table](../widgets/utilities/pricing-table.md) | See [Tickets](#tickets). |
| Page: calendar | [Events](../widgets/utilities/events.md) | The dates. They are entered in the widget, with a link to the page of the event. Past dates disappear by themselves. |
| Page: find your event | [Finder](../widgets/utilities/finder.md) | The questions and, as results, your events. |
| Page: plan an event | [Estimator](../widgets/utilities/estimator.md) with the class `ev-calc` | The questions and prices. The button takes the result to the contact form. |
| Page: venue | [Hotspot](../widgets/media/hotspot.md) with the class `ev-plan-map` | The plan of the venue and its points. |
| Page: past editions | [Flex Gallery](../widgets/media/flex-gallery.md), [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The photos and the years. |

### Tickets

Tickets in Eventory are a request, not a shop: the button of a ticket opens the contact form with the choice filled in, and the visitor can still change the number of tickets there. For payment, enter the address of your ticket shop in the field **Tickets** of the event and in the buttons of the ticket cards.

In the layout **Page: tickets** each event has its own section with three Pricing Table widgets:

- Enter the alias of the event in the **Custom ID** of the section, for example `crossings-2027`. The button **Get tickets** on the page of that event then leads to this section.
- To send a ticket to the contact form, let the button of the Pricing Table link to your contact page and add `order=` with the event, the ticket and the price, separated by semicolons: `index.php?Itemid=140&order=Crossings 2027;Both days;€340`. Use the number of your own contact menu item for `Itemid`.
- The classes `ev-of-helio` and `ev-of-interval` on a section give it the colours of the night and of the fashion show. The class `ev-best` on a Pricing Table marks the ticket most people take.

## Other pages

| Page | How it is made |
| --- | --- |
| Your badge | Layout **Page: badge maker** with the [Name badge](#name-badge-widget) widget. |
| About | Layout **Page: about**: [Image](../widgets/media/image.md), [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md) and [Raw HTML](../widgets/advanced/raw-html.md). |
| Partners | Layout **Page: partners**: logos with a sentence each in [Raw HTML](../widgets/advanced/raw-html.md), and a [Button](../widgets/utilities/button.md). |
| Questions | Layout **Page: questions**: [Accordion](../widgets/utilities/accordion.md) widgets in groups. |
| Elements | Layout **Page: elements**: every building block of the template on one page. |
| News | A menu item of the type **Articles → Category Blog**. See [Blog Options](../menu-settings/blog-options.md) and the [Article/Blog](../article-blog/article-listing-options.md) options. |
| Contact | A menu item of the type **Contacts → Single Contact** with the **Page Class** ` ev-contact`. |
| Search | A menu item of the type **Smart Search → Search** with the **Page Class** ` ev-search`. |
| Log in | A menu item of the type **Users → Login Form** with the **Page Class** ` ev-account`. |
| Page not found | The template shows a road sign "Road closed" with links to the home page and the contact page. See [Error Page](../miscellaneous/error-page.md) to use your own text. |

## Eventory widgets

### Programme {#programme-widget}

Shows the sessions of one TZ Portfolio category.

![The settings of the Programme widget](/img/astroid-templates/eventory-programme-settings.png)

| Setting | What it does |
| --- | --- |
| **TZ Portfolio category** | The category with the sessions. Categories below it are included. |
| **Most sessions (0 is all)** | Shows only the first sessions, for a short list on a home page. |
| **Only this day** | Shows one day, written as `2027-10-14`. |
| **Layout** | **Rooms side by side**: one column for each room. **Night on a dial**: one ring for each stage, from sunset to sunrise. **Running order**: names in large type. **List**: one line for each session. **People**: the people of the sessions with their photos. |
| **Tracks** | One track per line: `Name \| Colour \| A few words`. A session gets the colour of the track that has the same name as its field **Track**. Colours: `green`, `blue`, `brown`, `orange`, `yellow`, `red` or a hex code such as `#006a4a`. |
| **Buttons for days and tracks** | Shows the buttons that filter the programme by day, by track and by the visitor's own plan. |
| **Sunset**, **Sunrise** | For **Night on a dial**: the times of sunset and sunrise, for example `21:57` and `04:25`. |
| **Name of the event**, **Place** | Written into the calendar file that visitors save from their plan. |

### Name badge {#name-badge-widget}

Shows a badge on a lanyard that carries the name the visitor types.

| Setting | What it does |
| --- | --- |
| **Layout** | **Opening of a page**: a road sign with the title, directions and the badge next to it. **Badge maker with download**: a form for name, organisation, e-mail, phone and track. The visitor downloads or prints the badge, with a code that holds these details as a contact. |
| **Title**, **Line below the title**, **Tab above the sign** | The texts of the sign. The tab is for a date. |
| **Directions** | One link per line: `Arrow \| Text \| Link`. Arrows: `up`, `upright`, `right`, `upleft`, `left`, `down`. |
| **Name of the event**, **Date and place**, **Role** | The texts on the badge. |
| **Name before anybody has typed one** | The sample name on the badge. |
| **Tracks** | The tracks the visitor can choose for the badge, in the same form as in the Programme widget. |

Nothing the visitor types is sent to the server.

## Header, footer and template options

| Part | Where you change it |
| --- | --- |
| Logo and favicon | [Logo Options](../header/logo-options.md) and [Favicon](../basic-settings/favicon.md). |
| Menu | The header shows the **Main Menu** with drop-downs. See [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md) and [Off Canvas Menu](../header/off-canvas-menu.md). |
| Icons next to the menu | A **Custom** module in the position `header-tools`. Any link that ends with `#my-plan` opens the visitor's plan, also a menu item of the type **URL**. |
| Header and footer of all pages | The [Sub Layouts](../layout-builder/sub-layouts.md) **Eventory header** and **Eventory footer**, under **Template Options → Layout → Sub Layouts**. |
| Sign-up form in the footer | The [Form Builder](../widgets/utilities/formbuilder.md) widget in the sub layout **Eventory footer**. It mails to an `example.com` address until you change it. |
| Links in the footer | **Menu** modules in the positions `footer-1`, `footer-2` and `footer-3`, and a **Custom** module with the legal line in the position `footer`. |
| Dark mode | [Color Mode](../basic-settings/color-mode.md). |
| Fonts | [Typography](../styling/typography.md). The display fonts of the skins come with the template. |
| Social links | [Social Profile](../miscellaneous/social-profile.md). |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md). |

## Good to know

- **My plan** and **My list** are kept in the browser of the visitor. Nothing is stored on the server.
- Enter the dates and times of events and sessions in the time of the place where they happen, and set the **Website Time Zone** in Global Configuration to that place. The calendar file that visitors save from **My plan** uses this time zone.
- The forms send mail only after mail is set up in **System → Global Configuration → Server**.
- All animation stops for visitors who ask their device for less motion.
- An update of the template keeps the layouts of your site and adds the layouts that are new.
