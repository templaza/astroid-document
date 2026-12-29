---
sidebar_position: 2
---

# Musika

**Musika** is a music template for **Joomla 6**, built on **Astroid Framework 4**. The records, the artists and their songs are kept in **TZ Portfolio 5** with its **Music** add-on. The template has three home pages for three kinds of site: a record label or an artist, a festival, and a concert hall.

![The three home pages of Musika: Records, Festival and Concert Hall](/img/astroid-templates/musika-overview.jpg)

This page shows you how to install Musika and how to build every page of the demo. Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Musika uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.0 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Releases, artists and their songs. |
| [Music add-on](https://docs.tzportfolio.com/add-ons/library/music) for TZ Portfolio | 1.2.0 or newer | The songs of a release and the player. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.3 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Musika 1.1.1 was tested with Joomla 6.2.2, Astroid 4.0.2, TZ Portfolio 5.1.2, Music 1.2.0 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Musika

Musika comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_musika_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_musika_v….zip` | A Joomla 6 site that you already have. |

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/music` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once to finish its setup.
3. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the **Music** add-on. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
4. Go to **System → Site Template Styles** and make **Musika** the default style.
5. Create your content and your pages as described below.

:::note
On an existing site the layouts arrive with the texts of the demo, but without categories and links, because those belong to your site. Open each widget that you use and choose your own category and links. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Musika a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours and the display font of the page.

![A menu item with the Astroid Layout "Home: Festival"](/img/astroid-templates/musika-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type** from the table below.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table. Type a space before the class, for example ` skin-festival`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/musika-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Use it for | Menu Item Type | Page Class |
| --- | --- | --- | --- |
| **Home: Records** | Home page of a label or an artist | Featured Articles or Single Article | ` skin-records` |
| **Home: Festival** | Home page of a festival | Featured Articles or Single Article | ` skin-festival` |
| **Home: Concert Hall** | Home page of a hall, an orchestra or an ensemble | Featured Articles or Single Article | ` skin-hall` |
| **Festival: line-up** | The poster with all the names | Single Article | ` skin-festival` |
| **Festival: timetable** | Stages and hours, with a personal plan | Single Article | ` skin-festival` |
| **Festival: passes** | Passes and questions | Single Article | ` skin-festival` |
| **Concert Hall: seats** | Seat plan | Single Article | ` skin-hall` |
| **Page: about** | Story, artists and terms | Single Article | none |
| **Page: press kit** | Facts, logo and photos | Single Article | none |
| **Page: photos** | Photo wall with a viewer | Single Article | none |
| **Page: questions** | Questions and answers | Single Article | none |
| **Page: elements** | Every building block on one page | Single Article | none |
| **Page: record finder (Astroid Pro)** | Four questions, one record | Single Article | none |
| **Page: pressing calculator (Astroid Pro)** | Price of a pressing | Single Article | none |
| **Musika page** | Every other page: header, content, footer | Any | none, or a skin |

**Musika page** is the default layout. A menu item without an Astroid Layout uses it. The lists of releases, artists and concerts, the journal and the contact pages are made this way.

### Skins

| Page Class | Look |
| --- | --- |
| none, or ` skin-records` | Neutral. The colours come from the sleeve of the record that is on the page. |
| ` skin-festival` | Bright yellow and night blue, with a wide display font. |
| ` skin-hall` | Calm green-grey with a rust accent, with a serif display font. |

A skin works on every menu item. In the demo the page *Concert season* is a list of concerts with the class ` skin-hall`.

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Musika** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Musika in Template Options](/img/astroid-templates/musika-layouts.png)

Musika adds 13 widgets to the Layout Builder. You find them under **Musika** when you add an element. Their settings are listed in [Musika widgets](#musika-widgets).

![The Musika widgets in the "Select an Element" dialog](/img/astroid-templates/musika-add-element.png)

![The settings of the Record crate widget](/img/astroid-templates/musika-widget-settings.png)

:::tip
An update of Musika does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The three home layouts have no component area, so the content of the menu item is not shown. The widgets of the layout make the whole page.

1. Create a menu item of the type **Articles → Featured Articles**. On the **Blog Layout** tab set **# Leading Articles**, **# Intro Articles** and **# Links** to `0`. A **Single Article** works too.
2. Choose **Home: Records**, **Home: Festival** or **Home: Concert Hall** in **Astroid Layout**.
3. Enter the **Page Class** of the layout.
4. To make it the first page of the site, set **Default Page** to **Yes**.

:::tip
Do not make a list of TZ Portfolio the default page of the site. Joomla would then build the address of every release from the home page.
:::

### Home: Records

| Section | Widgets | What you set |
| --- | --- | --- |
| Record crate | [Record crate](#record-crate) | The category of your releases and the link to the page with all releases. |
| Catalogue | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), [Catalogue](#catalogue) | The category of your releases. |
| Record in focus | [Record in focus](#record-in-focus) | One release, or the newest featured release. |
| Artists | [Artists](#artists) | The category of your artists. |
| Tour dates | Heading, Text, [Concerts](#concerts-widget) | The article category of your concerts. |
| Journal | Heading, Text, [Journal](#journal-widget) | The article category of your news. |
| Send a demo | Text | Your own text and link. |

On this home page the header takes the colours of the sleeve that is in front of the crate.

### Home: Festival

| Section | Widgets | What you set |
| --- | --- | --- |
| Opening | [Wave of words](#wave-of-words) | The name, the dates and the countdown. |
| Photos | [Photos](#photos) | Your photos, as a strip. |
| Line-up | [Line-up](#line-up-and-timetable) | The sets of the festival. |
| Stages | [Stage Slider](../widgets/media/stage-slider.md) | One panel for each stage. Needs Astroid Pro. |
| Timetable | Heading, Text, [Timetable](#line-up-and-timetable) | The same sets, and the dates of the days. |
| Passes | Heading, [Tickets](#tickets) | Your passes. |
| Getting there | Heading, [Accordion](../widgets/utilities/accordion.md), [Raw HTML](../widgets/advanced/raw-html.md) | Your answers and a map of the site. |

### Home: Concert Hall

| Section | Widgets | What you set |
| --- | --- | --- |
| Theme | [Living score](#living-score) | The notes of a theme. |
| House lights | Heading, Text, [Before / After](../widgets/media/before-after.md) | Two photos of the hall. Needs Astroid Pro. |
| Season | [Concerts](#concerts-widget), Text | The article category of the season. |
| Seats | Heading, Text, [Seats](#seats) | The blocks of your hall. |
| Recordings | Heading, Text, [Catalogue](#catalogue) | The category of your recordings. |
| Visit | Heading, Raw HTML | Address and opening hours. |

## Releases and artists

Releases and artists are articles of TZ Portfolio. A site made with the quickstart has the categories and fields below already.

### 1. Create the categories

Go to **Components → TZ Portfolio → Categories** and create two categories: **Releases** and **Artists**.

You can create a category for each genre below **Releases**, for example *Jazz* or *Techno*. The genre is shown on the release, and visitors can filter the list of releases by it.

### 2. Create the fields

1. Go to **TZ Portfolio → Field Groups** and create two groups: **Release** and **Artist**.
2. Go to **TZ Portfolio → Fields** and create these fields. Choose the **Type** *Text* for each of them.

| Title | Fields Group | Example |
| --- | --- | --- |
| Artist | Release | Ada Quill |
| Catalogue number | Release | MSK-021 |
| Format | Release | LP, digital |
| Recorded | Release | A cottage on the Northumberland coast, January 2026 |
| Credits | Release | Produced by Ada Quill and Maren Oakes |
| Plays | Artist | Piano, tape, weather |
| Based in | Artist | Berwick-upon-Tweed |
| With us since | Artist | 2017 |

:::caution
Write the titles exactly as in the table. Musika finds the fields by these titles. An article with a **Catalogue number** is shown as a release, an article with a value in **Plays** is shown as an artist.
:::

For more about fields, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 3. Add an artist

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name of the artist as the **Title** and write the biography as the text.
3. Choose **Artists** as the **Main Category**, **Artist** as the **Group Field** and **Image** as the **Media Type**.
4. Add the portrait on the **Image** tab.
5. Fill in **Plays**, **Based in** and **With us since** on the **Fields** tab.
6. Save the article.

### 4. Add a release

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the title of the record as the **Title**. Write a short introduction, add a **Read More** break and write the liner notes below it.
3. Choose **Releases**, or one of its genres, as the **Main Category**, **Release** as the **Group Field** and **Image** as the **Media Type**.
4. Add the sleeve on the **Image** tab. A square picture works best.
5. Fill in the fields on the **Fields** tab.
6. Save the article.

![The fields of a release](/img/astroid-templates/musika-release-fields.png)

Good to know about a release:

- Write the **Artist** exactly like the title of the artist's article. The release then links to the page of the artist, and the page of the artist shows the release.
- The page of a release takes its colours from the sleeve. You do not need to set them.
- The year next to the catalogue number is the year of the **Created Date** of the article. *Newest first* in the widgets also uses this date.
- Set **Featured** to **Yes** for the releases that the widgets [Record in focus](#record-in-focus) and [Catalogue](#catalogue) can pick.

### 5. Add the songs

The songs come from the Music add-on of TZ Portfolio.

1. Go to **TZ Portfolio → Addons** and click **Data Manager** in the row of **Music**.
2. Click **New**. Enter the **Title** and upload the audio file under **Files**.
3. Choose the release under **Albums**.
4. Save the song.

![A song in the Data Manager of the Music add-on](/img/astroid-templates/musika-song.png)

You can also choose the songs of a release on the **Music** tab of the article:

![The songs of a release on the Music tab](/img/astroid-templates/musika-release-songs.png)

A release with songs gets a track list and play buttons. The music plays in a bar at the bottom of the site and keeps playing while the visitor opens other pages. For all options of the add-on, see [Music](https://docs.tzportfolio.com/add-ons/library/music) in the TZ Portfolio documentation.

### 6. Create the pages Releases and Artists

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. In **Choose a Category** select **Releases** and its genres. For the page of the artists select **Artists**.
3. Leave **Astroid Layout** empty.
4. Enter the **Page Class** ` tb-list`.
5. On the **Basic Options** tab set **Show Filter**, **Filter Type**, **Article Order** and the **Columns** as you like. The demo shows the releases with a filter by categories, most recent first, in 2 columns on phones and 4 columns on large screens.

The page of a single release or artist needs no menu item. Visitors open it from the list.

## Concerts

Concerts are Joomla articles with custom fields. A site made with the quickstart has the fields below already.

### 1. Create the categories

Go to **Content → Categories** and create a category for each list of concerts. The demo has *Tour dates* and *The 2027 season*.

### 2. Create the fields

Go to **Content → Fields** and create these fields. The **Name** must be exactly as in the table, because Musika reads the fields by their name.

| Title | Name | Type | Notes |
| --- | --- | --- | --- |
| Date and time | `event-date` | Calendar | Set **Show Time** to **Yes**. |
| Venue | `event-venue` | Text | |
| City | `event-city` | Text | |
| Price | `event-price` | Text | For example `£18 to £48`. |
| Status | `event-status` | List | See the values below. |
| Ticket link | `event-tickets` | Text | The address of your ticket shop, or a page of your site. Without it the button opens the page of the concert. |
| Who plays | `event-players` | Text | |
| Programme | `event-programme` | Textarea | One work on each line, as `Composer: Work`. |

The **Status** field knows three values. Every other value means that the concert is on sale.

| Text | Value |
| --- | --- |
| On sale | `onsale` |
| Few seats left | `few` |
| Sold out | `soldout` |
| Free entry | `free` |

Two more settings make the fields easier to use:

- On the **Options** tab of each field, set **Automatic Display** to **Do not automatically display**. The template places the values itself.
- Create a **Field Group** with the name *Concert* under **Content → Field Groups** and choose it in each field. The fields then have their own tab in the article.

### 3. Add a concert

1. Go to **Content → Articles** and click **New**.
2. Enter the name of the concert as the **Title** and write a few lines about it.
3. Choose the **Category** of the concerts.
4. Fill in the fields on the **Concert** tab.
5. Save the article.

![The fields of a concert](/img/astroid-templates/musika-concert-fields.png)

An article with a **Date and time** is a concert: its page shows the date, the place, the price, the programme and a button for tickets. Concerts are sorted by this date, and a concert that is over leaves the lists by itself.

The page of an artist lists the concerts that have the name of the artist in **Who plays**.

### 4. Create a page with concerts

1. Create a menu item of the type **Articles → Concerts (Musika)**.
2. Choose the category.
3. Open the **Concerts (Musika)** tab:

| Setting | What it does |
| --- | --- |
| **Layout** | **List of dates** for a tour, or **Season programme** with the players and the works of each evening. |
| **Month filter** | Buttons that show one month. |
| **Past concerts** | Also shows the concerts that are over. |
| **Category Description** | Shows the description of the category below the title. |

Leave **Astroid Layout** empty. The demo uses the **Page Class** ` skin-hall` for the season of the concert hall.

### 5. Create the page with the seat plan

1. Create an article with a title and a short introduction, and a menu item of the type **Single Article** for it.
2. Choose **Concert Hall: seats** in **Astroid Layout** and enter the **Page Class** ` skin-hall`.
3. Open the layout in Template Options and edit the [Seats](#seats) widget.

To send visitors from a concert to the seat plan, enter the link of this page in the **Ticket link** of the concert. See [Links in the widgets](#links-in-the-widgets) for how to write it.

## Festival pages

The pages *Line-up*, *Timetable* and *Passes* are made the same way:

1. Create an article with a title and a short introduction. They become the head of the page.
2. Create a menu item of the type **Single Article** for it.
3. Choose **Festival: line-up**, **Festival: timetable** or **Festival: passes** in **Astroid Layout** and enter the **Page Class** ` skin-festival`.
4. Open the layout in Template Options and edit its widget: [Line-up, Timetable](#line-up-and-timetable) or [Tickets](#tickets).

The line-up and the timetable use the same list of sets. Copy it from one widget to the other when it changes.

## Journal

The journal is a blog of Joomla articles.

1. Create a category under **Content → Categories**, for example *Journal*, and write your articles in it.
2. Create a menu item of the type **Articles → Category Blog** and choose the category.
3. Leave **Astroid Layout** empty.

The options of the list and of the articles are the ones of Astroid: see [Blog Options](../menu-settings/blog-options.md), [Article Listing Options](../article-blog/article-listing-options.md), [Single Article Options](../article-blog/single-article-options.md) and [Article Types](../article-blog/article-types.md).

## Content pages

*About*, *Press kit*, *Photos*, *Questions* and *Elements* are made the same way:

1. Create an article under **Content → Articles**. Its title and its text become the head of the page.
2. Create a menu item of the type **Single Article** for it.
3. Choose the layout in **Astroid Layout**. These pages need no Page Class.
4. Open the layout in Template Options and replace the content of its widgets.

| Astroid Layout | Sections and their widgets |
| --- | --- |
| **Page: about** | Photo: [Image](../widgets/media/image.md) and [Hotspot](../widgets/media/hotspot.md). Story: Heading, Text. Years: Heading, [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md). People: Heading, Text, [Artists](#artists) as portraits. How we work: Heading, Raw HTML. Hotspot and Horizontal Timeline need Astroid Pro. |
| **Page: press kit** | Facts: Heading, Raw HTML. Logo: Heading, Text, Raw HTML. Photos: Heading, [Photos](#photos). |
| **Page: photos** | [Photos](#photos) as a wall. |
| **Page: questions** | Three sections, each with a Heading and an [Accordion](../widgets/utilities/accordion.md). |
| **Page: elements** | Type, colours, buttons, an accordion, a record, sleeves and the next concert. Use it as a style guide of your site. |

## Contact pages

1. Create a contact under **Components → Contacts** with your address and your email.
2. Create a menu item of the type **Contacts → Single Contact** and choose the contact.
3. Leave **Astroid Layout** empty.

The form is shown when **Contact Form** is set to **Show** for the contact or for its menu item. Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

The seat plan, the passes and the pressing calculator send the visitor to a contact page, with the choice already written in the message. See [Seats](#seats) and [Tickets](#tickets).

The page *Send a demo* of the demo is a second contact. Its extra form fields are made under **Components → Contacts → Fields**, with **Mail** chosen in the selector above the list.

## Pages with Astroid Pro

:::info
This part needs [Astroid Pro](../astroid-pro/pro-features.md), a separate plugin. Without it these pages and sections stay hidden, and everything else in Musika works the same.
:::

| Where | Widget | What it does in Musika |
| --- | --- | --- |
| **Page: record finder (Astroid Pro)** | [Finder](../widgets/utilities/finder.md) | Four questions lead to one record. |
| **Page: pressing calculator (Astroid Pro)** | [Estimator](../widgets/utilities/estimator.md) | A record in the chosen colour next to its price. |
| **Home: Festival** | [Stage Slider](../widgets/media/stage-slider.md) | One panel for each stage. |
| **Home: Concert Hall** | [Before / After](../widgets/media/before-after.md) | The hall with the lights on and off. |
| **Page: about** | [Hotspot](../widgets/media/hotspot.md), [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | What stands in the studio, and the history of the label. |

![The record finder, the pressing calculator and the other sections that use Astroid Pro](/img/astroid-templates/musika-astroid-pro.jpg)

### Record finder

1. Create an article and a **Single Article** menu item, and choose **Page: record finder (Astroid Pro)** in **Astroid Layout**.
2. Open the layout in Template Options and edit the **Finder** widget.
3. Add one result for each record. Give it a **Short Name**. For its **Link**, open the release on your site and copy the full address from the browser.
4. Write the answers of each question, one on each line, with the short names of the records they speak for:

```text
Rain on the window | slow:2, dub, blue
Street lamps and taxis | salt:2, copper, paper
```

When the link of a result goes to a release, Musika adds the sleeve of that release, its colours and a play button to the result.

Keep the [Catalogue](#catalogue) widget on the same page. The play buttons use its records.

### Pressing calculator

1. Create an article and a **Single Article** menu item, and choose **Page: pressing calculator (Astroid Pro)** in **Astroid Layout**.
2. Open the layout in Template Options and edit the **Estimator** widget.

The record next to the price appears when the widget has `tb-press` as its **Custom Class**. It follows the questions with these names in **Name in the Formula**:

| Name in the Formula | What the record shows |
| --- | --- |
| `colour` | The colour of the vinyl. Musika reads it from the label of the option: black, white, red, pink, orange, gold, yellow, green, blue, purple, clear, marbled or splatter. |
| `weight` | A weight of 180 or more is drawn as a heavier record. |
| `sleeve` | A label with *plain* or *paper* is a plain sleeve, a label with *gatefold* is a gatefold. Every other label is a printed sleeve. |
| `copies` | The price for each copy below the total. |

The button of the result opens the contact page with the whole order in the message. Enter the link of your contact page as the **Link** of the button.

## Musika widgets

To add a widget, click **Add Element** in a column of the Layout Builder and open **Musika**.

### Links in the widgets

Several widgets have a field for a link. You can write it in two ways:

- For a page of your own site: `index.php?Itemid=123`, where `123` is the **ID** of its menu item. You find the ID in the last column of the list under **Menus**. Joomla builds the address from it.
- For another site: the full address, for example `https://tickets.example.com`.

### Record crate

Visitors flip through the newest releases. The page takes the colours of the sleeve in front.

| Setting | What it does |
| --- | --- |
| **TZ Portfolio category** | Shows the articles of this category and of the categories below it. Without a category, all releases are shown. |
| **Number of records** | |
| **Order** | **Newest first**, **Title**, **Ordering**, **Most viewed** or **Random**. |
| **Button to the release** | The text of the button. |
| **Link to the catalogue**, **Text of that link** | A link to the page with all releases. |

### Catalogue

The releases as an index with a sleeve that follows the pointer, or as a wall of sleeves.

| Setting | What it does |
| --- | --- |
| **TZ Portfolio category**, **Number of records**, **Order** | As in the Record crate. |
| **Featured only** | Shows only featured releases. |
| **Layout** | **Index** or **Wall of sleeves**. |

### Record in focus

One release with its disc, its track list and the waveforms of its songs.

| Setting | What it does |
| --- | --- |
| **Article id** | The id of a TZ Portfolio article. Leave it empty to show the newest featured release of the category. |
| **TZ Portfolio category** | |
| **Line above the title** | For example `Record of the month`. |
| **Note** | Leave it empty to show the intro text of the article. |
| **Button** | The text of the button to the release. |

### Artists

The roster as one running sentence with pictures, or as portraits.

| Setting | What it does |
| --- | --- |
| **TZ Portfolio category**, **Number of artists**, **Order** | Without a category, all artists are shown. |
| **Layout** | **Running sentence** or **Portraits**. |
| **First words** | Shown before the names in the running sentence. |

### Concerts {#concerts-widget}

Concerts and tour dates from Joomla articles. See [Concerts](#concerts) for the fields.

| Setting | What it does |
| --- | --- |
| **Article categories** | The categories of your concerts. Without a category the widget has no concerts to show. |
| **Number of concerts** | |
| **Show past concerts** | |
| **Layout** | **List**, **Season programme** or **Next concert only**. |
| **Filter by month** | |
| **Text without concerts** | Shown when no concert is coming up. |

### Journal {#journal-widget}

The latest Joomla articles in columns.

| Setting | What it does |
| --- | --- |
| **Categories** | The article categories of your news. The widget shows nothing without a category. |
| **Number of stories** | |
| **Show the introduction** | |

### Photos

Photos as a strip or a wall, with a viewer.

| Setting | What it does |
| --- | --- |
| **Photos** | One photo on each line, with its caption. A line with a folder adds every picture in it. |
| **Layout** | **Strip** or **Wall**. |
| **Two colour print** | Prints the photos in two colours. The original colours show on hover. |

```text
images/festival/stage.jpg | The main stage at dusk
images/festival/crowd
```

### Wave of words

A word that fills the width and moves like a wave, with a date and a countdown.

| Setting | What it does |
| --- | --- |
| **Word** | One word of 4 to 12 letters. |
| **Rows** | The number of rows of the wave, up to 9. |
| **Dates**, **Place**, **Text** | Shown with the word. |
| **Countdown to** | Year-month-day and time, for example `2027-07-02 14:00`. |
| **Text when it has started** | Replaces the countdown. |
| **Button**, **Link**, **Second button**, **Second link** | |

### Line-up and Timetable

**Line-up** sets the names of a festival like a poster. **Timetable** shows the stages and the hours: visitors mark their sets, see when two of them clash and take their plan along as a calendar file.

Both widgets read the same list in **Sets**. Write one set on each line:

```text
Day | Stage | Start-End | Artist | Size 1 to 4 | Link
Fri | Mainmast | 22:00-23:30 | Velvet Magnitude | 1
Fri | The Boathouse | 16:00-16:50 | Ada Quill | 3
```

- **Size** is for the line-up. A name of size 1 has a row of its own, size 2 shares it with one other name, size 3 with two and size 4 with four.
- **Link** is optional.
- When the artist of a set has a release with songs on the site, the name on the poster gets a play button.

| Widget | Setting | What it does |
| --- | --- | --- |
| Line-up | **Names of the days** | Short name = long name, separated by commas: `Fri = Friday, Sat = Saturday`. |
| Line-up | **Buttons for the days** | Lets visitors show one day. |
| Timetable | **Days** | Short name = date, separated by commas: `Fri = 2027-07-02, Sat = 2027-07-03`. |
| Timetable | **Name of the festival**, **Place**, **Time zone** | Used for the calendar file. |

### Tickets

Passes in the shape of ticket stubs.

| Setting | What it does |
| --- | --- |
| **Passes** | One pass on each line, see below. |
| **Button** | The text of the button. |
| **Text on the stub** | For example the name of the festival. |

```text
Name | Price | Text | Point; point; point | Link | Status
Weekend | £165 | Friday to Monday morning | All three stages; Camping | index.php?Itemid=123 |
Day | £68 | One day, from the first note to the last | Night bus back to town | index.php?Itemid=123 | Sold out
```

A text in **Status** replaces the button, for example `Sold out`. When the link is the menu item of a contact page, written as `index.php?Itemid=…`, the name of the pass is written in the message of the form.

### Living score

A staff with a real theme. The strings sound under the pointer, and the notes light up while the theme plays.

| Setting | What it does |
| --- | --- |
| **Title**, **Text** | The heading of the page and a short text. |
| **Tempo mark** | For example `Allegro moderato`. |
| **Notes** | The pitch and the length in beats of each note. Divide the bars with a bar line. |
| **Key signature** | From 4 flats to 4 sharps. |
| **Beats per minute** | |
| **Audio file** | A recording of these notes, for example `images/musika/theme.mp3`. Leave it empty and the browser plays the notes itself. |
| **Button**, **Link** | The play button, and a second button with a link. |

```text
A4:1 D5:1.5 E5:.5 F#5:1 | G5:2 F#5:1 E5:1 |
```

### Seats

A plan of the hall. Visitors choose seats and go on to the ticket page with their choice.

| Setting | What it does |
| --- | --- |
| **Blocks** | One block on each line: name, rows, seats in the first row, price. |
| **Taken** | The seats that are gone: a list like `Stalls-A-4, Circle-B-12`, or a percentage for a demo. |
| **Currency** | For example `£`. |
| **Most seats per order** | |
| **Ticket page** | The link of your contact page, or of your ticket shop. The chosen seats are added to it. |
| **Button** | The text of the button. |

```text
Stalls | 6 | 14 | 48
Circle | 4 | 24 | 36
Gallery | 3 | 32 | 22
```

## Header, footer and template options

The header and the footer are [Sub Layouts](../layout-builder/sub-layouts.md), so you change them once for all pages. You find **Musika header** and **Musika footer** under **Template Options → Layout → Sub Layouts**.

The footer holds:

- A sign-up form made with [Form Builder](../widgets/utilities/formbuilder.md). It mails to `newsletter@example.com`: change the **Recipient Email** of the widget to your own address.
- The module positions `footer-1`, `footer-2` and `footer-3` for three menus, and `footer` for the line with the copyright.

In the demo the two icons for search and account in the header are a **Custom** module in the position `header-tools`.

Everything else is set with the options of Astroid:

| To change | See |
| --- | --- |
| Logo and favicon | [Logo Options](../header/logo-options.md), [Favicon](../basic-settings/favicon.md) |
| Header and menu | [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md), [Off Canvas Menu](../header/off-canvas-menu.md) |
| Fonts | [Typography](../styling/typography.md) |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). Musika has both modes. |
| Social links | [Social Profile](../miscellaneous/social-profile.md) |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md) |
| Sharing pictures and titles | [Open Graph](../menu-settings/open-graph.md) |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md) |

## Good to know

- The seat plan, the passes and the pressing calculator are a request, not a shop. They open the contact form with the choice filled in, and two visitors can ask for the same seat. To sell online, enter the address of your ticket shop as the link.
- The contacts of the quickstart use addresses at `example.com`. Replace them with your own.
- Registration of new users is switched off in the quickstart.
- The free version of TZ Portfolio holds a limited number of articles. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
