---
sidebar_position: 7
---

# Oraz

**Oraz** is a template for bands, for groups before their debut and for idol groups on **Joomla 6**, built on **Astroid Framework 4**. The records, the songs and the members are kept in **TZ Portfolio 5** with its **Music** add-on. The template has three home pages for three acts: *Stoop* is a band that plays in low rooms, *Pith* is a group that counts the days to its first song, and *Virgule* is an idol group with fans in the stands.

![The three home pages of Oraz and some of its other pages](/img/astroid-templates/oraz-overview.jpg)

This page shows you how to install Oraz and how to build the pages of the demo. Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Oraz uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.3 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Records, songs and members. |
| [Encore](https://tzportfolio.com/download/styles/downloadinfo/144-tpl_encore.html), a style for TZ Portfolio | 1.0.0 or newer | Sleeves with a disc behind them, portraits, and the page of a record or a member. |
| [Music](https://tzportfolio.com/download/addons/downloadinfo/15-music-content.html), an add-on for TZ Portfolio | 1.3.0 or newer | The player, and the songbook with chords, fan chants and who sings what. |
| [Shortlist](https://tzportfolio.com/download/addons/downloadinfo/115-shortlist-content.html), an add-on for TZ Portfolio | 1.0.0 or newer | The heart on records and members, and the page *My list*. |
| TZ Portfolio for page builders | 1.0.0 or newer | The **Projects** widget, which shows records and members in the page layouts. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.4 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Oraz 1.0.3 was tested with Joomla 6.2.2, Astroid 4.0.3, Astroid Pro 1.3.4, TZ Portfolio 5.1.3, Music 1.3.0 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Oraz

Oraz comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_oraz_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_oraz_v….zip` | A Joomla 6 site that you already have. |

:::caution
An earlier template for Joomla is also called Oraz. It uses the same folder, `tz_oraz`, but the two have nothing else in common. Do not install the new one over it: use the quickstart, or another Joomla site. The package stops on such a site and changes nothing.
:::

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/band` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Go to **System → Global Configuration → Server** and set your **Website Time Zone**. The countdowns and the calendar follow it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once and follow its steps to finish the setup.
3. Upload the template package once more. Now that TZ Portfolio is set up, the installer adds the field groups **Record** and **Member** with their fields. It only adds what is missing and changes nothing that is there.
4. Go to **TZ Portfolio → Styles**, click **Install / Update** and install the style **Encore**. Then go to **TZ Portfolio → Layouts** and make **Encore** the default layout.
5. Go to **TZ Portfolio → Addons**, click **Install / Update** and install **Music** and **Shortlist**. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
6. Install **TZ Portfolio for page builders** and, if you have it, Astroid Pro. Sections that need them stay hidden until they are installed.
7. Go to **System → Site Template Styles** and make **Oraz** the default style.
8. Create your content and your pages as described below.

:::note
On an existing site, open each widget that you use and choose your own category and links, because those belong to your site. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Oraz a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the look of an act: its colours and its display font.

![A menu item with the Astroid Layout "Page: photo cards"](/img/astroid-templates/oraz-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type**. For most pages this is **Articles → Single Article**: the title and the text of the article become the head of the page.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table below. Type a space before the class, for example ` skin-pith`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/oraz-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Look | What it is |
| --- | --- | --- |
| **Home: Stoop** | Stoop | The name of the band fills a room. The visitor pushes the ceiling up, and the song gets bigger. |
| **Page: tour** (Pro for the dates) | Stoop | The rooms of the tour drawn to scale, and the dates by month. |
| **Page: stage plot** (Pro for the plan) | Stoop | A plan of the stage with points to press, and the list of channels. |
| **Page: what a gig costs** (Pro) | Stoop | A calculator for people who want to book the band. |
| **Home: Pith** | Pith | Four faces, printed with fruit. The visitor pulls the peel off, and every day takes a bit more of it away. |
| **Page: the calendar** | Pith | A fruit for every day until the release. |
| **Page: from memo to master** | Pith | One song in four stages that run at the same time. |
| **Page: first shows** (Pro) | Pith | The dates of a new band. |
| **Page: press kit** | Pith | Texts to copy and pictures to take along. |
| **Home: Virgule** | Virgule | The stands of a hall write what the visitor types, with light sticks. |
| **Page: comeback** (Pro for the countdown) | Virgule | A week of small things before an album. |
| **Page: formations** | Virgule | Where everybody stands, in time with the song. |
| **Page: light stick** | Virgule | A telephone becomes a light stick. |
| **Page: photo cards** | Virgule | A pack to tear open, with cards to collect. |
| **Page: which one are you** (Pro) | Virgule | Five questions lead to one member. |
| **Page: fan club** (Pro) | Virgule | Three ways to belong. |
| **Page: auditions** | Virgule | A call for singers, with a form. |
| **Page: about** (Pro for the history) | none | A house cut open, one floor for each act, and a history. |
| **Page: questions** | none | Questions and answers in groups. |
| **Page: contact** | none | The contact form and where to find you. |
| **Page: elements** | none | Every building block on one page. |
| **Oraz page** | none, or any | Every other page: header, content, footer. |

**Oraz page** is the default layout. A menu item without an Astroid Layout uses it. The lists of records and members, the songbooks, the journal and the login page are made this way.

Parts marked with *Pro* need [Astroid Pro](#pages-with-astroid-pro).

### Looks

| Page Class | Look |
| --- | --- |
| none, or ` skin-stoop` | Concrete grey, dark green and yellow, with a very wide display font. |
| ` skin-pith` | Sky blue, green and orange, with a round, heavy display font. |
| ` skin-virgule` | Pale lilac and violet, with a thin serif display font. |

The layouts of an act bring their look along. You need the class for every other page of this act, such as a list of TZ Portfolio or a songbook, and you can use it to give a layout the look of another act.

Each look has a light and a dark side, which the visitor switches in the header.

The menu items of the demo have a second class, such as `oz-home` or `oz-records-page`. It changes nothing by itself. You can use it to address one page in your own [Custom CSS](../custom-code/custom-css.md).

To use the colours of your own act, put them into **Template Options → Custom Code → Custom CSS**:

```css
html body.skin-pith { --bg: #ffe9d6; --accent: #0d3b2a; }
[data-bs-theme="dark"] body.skin-pith.skin-pith { --bg: #20130a; }
```

The names of all colours are in the file `media/templates/site/tz_oraz/scss/oraz/_tokens.scss`.

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Oraz** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Oraz in Template Options](/img/astroid-templates/oraz-layouts.png)

Oraz adds three widgets of its own to the Layout Builder: **Room with a ceiling**, **Debut with fruit** and **Stands with light sticks**. You find them under **Oraz** when you add an element. Their settings are listed in [Oraz widgets](#oraz-widgets).

![The Oraz widgets in the "Select an Element" dialog](/img/astroid-templates/oraz-add-element.png)

:::tip
An update of Oraz does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The three home layouts have no component area, so the content of the menu item is not shown. The widgets of the layout make the whole page.

1. Create a menu item of the type **Articles → Featured Articles**. A **Single Article** works too.
2. Choose **Home: Stoop**, **Home: Pith** or **Home: Virgule** in **Astroid Layout**.
3. To make it the first page of the site, set **Default Page** to **Yes**.

Most sites need only one of the three. Delete the menu items of the acts that you do not use.

### Home: Stoop

![The first screen of Stoop](/img/astroid-templates/oraz-home-stoop.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| The room | [Room with a ceiling](#room-with-a-ceiling) | The name, the rooms and the parts of your song. |
| Records | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), Projects | The category of your records. |
| Sing along | [Raw HTML](../widgets/advanced/raw-html.md), Heading, Text, [Button](../widgets/utilities/button.md) | A line of your song and the link to the songbook. |
| Next shows | Heading, Text, [Events](../widgets/utilities/events.md) (Pro) | Your dates. |
| The cellar | Raw HTML | Your own story. |
| Book us | Heading, Button | The link to your contact form. |

### Home: Pith

![The first screen of Pith](/img/astroid-templates/oraz-home-pith.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| The fruit | [Debut with fruit](#debut-with-fruit) | The people, the days and the stages of your song. |
| Until then | Heading, Text, [Countdown](../widgets/utilities/countdown.md) (Pro) | The day of the release. |
| Four stages | [Debut with fruit](#debut-with-fruit) | The same four files. |
| Seven Pips | Raw HTML | Your own story. |
| The four | Heading, Text, Projects | The category of your members. |
| Shows | Heading, Text, Events (Pro) | Your dates. |
| Ask | Heading, Button | The link to your contact form. |

### Home: Virgule

![The first screen of Virgule](/img/astroid-templates/oraz-home-virgule.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| The stands | [Stands with light sticks](#stands-with-light-sticks) | The members with their colours, and the words. |
| Comeback | Heading, Text, Raw HTML, Button | The album and its songs. |
| The five | Heading, Text, Projects | The category of your members. |
| Chants | Heading, Text, Raw HTML, Button | A line that the fans shout, and the link to the songbook. |
| Cards | Heading, Text, Button, Raw HTML | The link to the photo cards. |
| Records | Heading, Text, Projects | The category of your records. |
| Light stick | Raw HTML | The link to the light stick. |

The **Projects** widget belongs to the plugin **TZ Portfolio for page builders**. You find it under **TZ Portfolio** when you add an element.

## Records, songs and members

Records and members are articles of TZ Portfolio, and songs belong to the Music add-on. A site made with the quickstart has the categories, fields and layouts below already.

![A list of records](/img/astroid-templates/oraz-records.jpg)

The style Encore tells the two apart by itself: an article with songs is a record, with a sleeve, a disc and a play button. An article without songs is a portrait.

### 1. Create the categories

Go to **Components → TZ Portfolio → Categories** and create one category for your records and one for your members. The demo has a category for each act below **Records** and **Members**, so that visitors can filter the records. Choose **Record** or **Member** in **Group Field**, so that every article in the category gets the right fields.

### 2. Add a record or a member

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name as the **Title** and write the text. What stands above the **Read more** line is shown on the card.
3. Choose the **Main Category** and the **Group Field**.
4. Choose **Image** as the **Media Type** and add the sleeve or the portrait on the **Image** tab.
5. Fill in the fields on the **Fields** tab.
6. Save the article.

| Fields of a record | What you enter |
| --- | --- |
| **Format** | For example `Twelve-inch, 45 rpm`. |
| **Released** | For example `6 November 2026`. |
| **Number** | The catalogue number, for example `OZ 007`. |
| **Price** | For example `€22`. |
| **Colour of the disc** | A colour such as `#f7c600`. The disc behind the sleeve gets it. |

![The fields of a record](/img/astroid-templates/oraz-record-fields.png)

| Fields of a member | What you enter |
| --- | --- |
| **Plays** | For example `Voice, guitar`. |
| **Height** | For example `1.71 m`. |
| **In the bag** | For example `Plugs for thirty ears`. |
| **Colour** | A colour such as `#f7c600`. It becomes the dot next to the name. |

![The fields of a member](/img/astroid-templates/oraz-member-fields.png)

You can add fields of your own to both groups, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 3. Add the songs

1. Go to **TZ Portfolio → Addons** and click **Data Manager** in the row of **Music**.
2. Click **New** and enter the **Title** of the song.
3. Upload the audio file in **Files**.
4. Choose the record in **Albums**. A song can be on several records.
5. Write the words into **Lyrics** and save the song.

![A song with its words, its chords and its fan chants](/img/astroid-templates/oraz-song.png)

The words go into the field one line at a time. Everything but the words may be left out:

```text
# Hook
[00:19.35] Sae + Nuri: [F#m]And then we breathe in {breathe in!}
```

| Part | What it does |
| --- | --- |
| `# Hook` | The name of a part of the song. |
| `[00:19.35]` | The time, as in an `.lrc` file. The line lights up when the song gets there, and a click on it jumps to that place. |
| `Sae + Nuri:` | Who sings it. Use `All:` for everybody. |
| `[F#m]` | A chord, right before the word where it is played. |
| `{breathe in!}` | What the audience shouts. |

:::tip
Under **TZ Portfolio → Addons**, open **Music** and enter your singers in **Singers**, one per line, for example `Sae | #7f6bff`. The colours are used in the songbook.
:::

### 4. Create the list pages

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. Select your category in **Choose a Category**.
3. Leave **TZ Portfolio Layout** and **Astroid Layout** on the default.
4. On the **Basic Options** tab set the **Article Limit**, choose the columns, and set **Show Filter** to **Show** if you want buttons for the categories.
5. Enter the **Page Class** of the act.

![The list of records as a menu item](/img/astroid-templates/oraz-menu-portfolio.png)

The page of a single record or member needs no menu item. Visitors open it from the list.

### 5. Create a songbook

A songbook shows all songs with their words on one page. The demo makes four pages with it: *Play along*, *Play it yourself*, *Fan chants* and *Who sings what*.

1. Create a menu item of the type **TZ Portfolio → Addon - Songbook**.
2. Open the **Songbook** tab and select the category of your records in **Category**.
3. Choose what the page is for with the settings below.
4. Enter the **Page Class** of the act.

| Page of the demo | Chords | Fan chants | Who sings what | Chord shapes |
| --- | --- | --- | --- | --- |
| *Play along* | Shown at the start | No | No | Guitar |
| *Play it yourself* | Shown at the start | No | No | Ukulele |
| *Fan chants* | No | Shown at the start | No | |
| *Who sings what* | No | No | Shown at the start | |

With **With a button** the visitor switches a part on when it is needed.

![The settings of a songbook](/img/astroid-templates/oraz-menu-songbook.png)

![Play along: the words, the chords and their shapes](/img/astroid-templates/oraz-play-along.jpg)

![Who sings what: every line in the colour of its singer](/img/astroid-templates/oraz-who-sings-what.jpg)

For the other options of the add-on, see [Music](https://docs.tzportfolio.com/add-ons/library/music) in the TZ Portfolio documentation.

### 6. Options of the style

1. Go to **TZ Portfolio → Layouts**, open **Encore** and click the **Options** tab.
2. Change the options and save the layout.

| Option | What it does |
| --- | --- |
| **Shape of the Sleeves** | Width to height of the pictures of articles with sound, for example `1:1`. |
| **Shape of the Portraits** | Width to height of the pictures of articles without sound, for example `4:5`. |
| **Facts per Card** | How many fields a card shows below the title. |
| **Disc in the Sleeve** | The disc that slides out of the sleeve, and turns on the page of the record while a song plays. |
| **Play Button** | The button on the sleeve that plays the record. |
| **Wide Featured Cards** | Featured articles take more room in the list. |

![The options of the layout Encore](/img/astroid-templates/oraz-layout-options.png)

## Pages of a band

### Tour dates

![The rooms of a tour, drawn to scale](/img/astroid-templates/oraz-tour.jpg)

1. Create a **Single Article** menu item with the layout **Page: tour**.
2. Edit the **Events** widget (Pro) and enter your dates. A date that has passed disappears by itself.
3. The rooms to scale are in a [Raw HTML](../widgets/advanced/raw-html.md) widget. Change the names and the heights there, or remove the section.

### Stage plot

![The plan of a stage with points to press](/img/astroid-templates/oraz-stage-plot.jpg)

1. Create a **Single Article** menu item with the layout **Page: stage plot**.
2. Edit the [Hotspot](../widgets/media/hotspot.md) widget (Pro): replace the picture with your own plan and move the points.
3. Edit the list of channels in the Raw HTML widget below it.

### What a gig costs

![A calculator for a gig](/img/astroid-templates/oraz-what-a-gig-costs.jpg)

1. Create a **Single Article** menu item with the layout **Page: what a gig costs**.
2. Edit the [Estimator](../widgets/utilities/estimator.md) widget (Pro): the questions, the prices and the link of the button.
3. Keep the class `oz-calc` in the **Custom Class** field. It takes the choices and the sum to the contact form.

## Pages of a debut

### The calendar

![A calendar with a fruit for every day](/img/astroid-templates/oraz-calendar.jpg)

1. Create a **Single Article** menu item with the layout **Page: the calendar**.
2. Edit the [Debut with fruit](#debut-with-fruit) widget. Set the **First day** and the **Day of the release**, and add an item in **What there is on a day** for every day with a text, a picture or a sound.

A day that has not come yet is not in the page, so nobody can find it in the source.

### From memo to master

![One song in four stages](/img/astroid-templates/oraz-from-memo-to-master.jpg)

1. Create a **Single Article** menu item with the layout **Page: from memo to master**.
2. Edit the [Debut with fruit](#debut-with-fruit) widget and enter four files of the same length in **Four stages of the song**. All four run at the same time, and the visitor changes between them without a break.

## Pages of an idol group

### Formations

![Where everybody stands in the song](/img/astroid-templates/oraz-formations.jpg)

1. Create a **Single Article** menu item with the layout **Page: formations**.
2. Edit the [Stands with light sticks](#stands-with-light-sticks) widget and enter one line for each picture of the dance in **Formations**.

### Photo cards

![A pack of photo cards](/img/astroid-templates/oraz-photo-cards.jpg)

1. Create a **Single Article** menu item with the layout **Page: photo cards**.
2. Edit the [Stands with light sticks](#stands-with-light-sticks) widget. Give every member a **Picture** and name the three **Kinds of cards**.

A pack holds three cards. The collection stays in the browser of the visitor.

### Light stick

![A telephone as a light stick](/img/astroid-templates/oraz-light-stick.jpg)

1. Create a **Single Article** menu item with the layout **Page: light stick**.
2. Edit the [Stands with light sticks](#stands-with-light-sticks) widget: the members with their colours, and the **Beats per minute**.

The light never flashes more than three times a second.

## Other pages

| Page | How it is made |
| --- | --- |
| Press kit | Layout **Page: press kit**: [Raw HTML](../widgets/advanced/raw-html.md) with texts to copy and pictures to download, [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md) and [Button](../widgets/utilities/button.md). |
| Comeback week | Layout **Page: comeback**: a countdown (Pro), Heading, Text, Button and Raw HTML. |
| Auditions | Layout **Page: auditions**: Heading, Raw HTML and a [Form Builder](../widgets/utilities/formbuilder.md) widget. It mails to `choir@example.com`: change the **Recipient Email** to your own address. |
| The house | Layout **Page: about**: Raw HTML, a timeline (Pro), Heading and Button. |
| Questions | Layout **Page: questions**: three [Accordion](../widgets/utilities/accordion.md) widgets. |
| Elements | Layout **Page: elements**: use it as a style guide of your site. |
| My list | A menu item of the type **TZ Portfolio → Addon - Shortlist**. It shows what the visitor has marked with the heart. |
| Journal | A menu item of the type **Articles → Category Blog**. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Contact | A menu item of the type **Contacts → Single Contact** with the layout **Page: contact**. |
| Log in | A menu item of the type **Users → Login Form**. |
| Page not found | The template shows its own page. See [Error Page](../miscellaneous/error-page.md) to use your own text. |
| Offline page | A sign on a low door. Set the date as described in [Offline Page](../miscellaneous/offline-page.md). The text is the **Offline Message** of Joomla. |

### Links to the contact form

Many buttons of the demo open the contact form with a message that is filled in already. You can do this with any button:

1. Find the **ID** of the menu item of your contact page in the last column of the list under **Menus**.
2. Enter this link in the button, with your own ID and text. A semicolon separates the parts of the message:

```text
index.php?Itemid=147&order=Two tickets; Hamburg; 30 January
```

The first part becomes the subject, and all parts together the message. The visitor sees them above the form under *You bring this along*.

![The contact form with two tickets](/img/astroid-templates/oraz-contact-form.jpg)

The form is shown when **Contact Form** is set to **Show** for the contact or for its menu item. Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

## Pages with Astroid Pro

:::info
This part needs [Astroid Pro](../astroid-pro/pro-features.md), a separate plugin. Without it these sections stay hidden, and everything else in Oraz works the same.
:::

| Where | Widget | What to change |
| --- | --- | --- |
| **Home: Stoop**, **Home: Pith**, **Page: tour**, **Page: first shows** | [Events](../widgets/utilities/events.md) | The dates, the places and the links to the [contact form](#links-to-the-contact-form) or to your ticket shop. |
| **Home: Pith**, **Page: comeback** | [Countdown](../widgets/utilities/countdown.md) | The day of the release. The class is `oz-clock`. |
| **Page: stage plot** | [Hotspot](../widgets/media/hotspot.md) | The plan of your stage and the points on it. |
| **Page: what a gig costs** | [Estimator](../widgets/utilities/estimator.md) | The questions, the prices and the link of the button. The class is `oz-calc`. |
| **Page: which one are you** | [Finder](../widgets/utilities/finder.md) | The questions and, as results, your members. |
| **Page: fan club** | [Pricing Table](../widgets/utilities/pricing-table.md) | What each way to belong costs and brings. |
| **Page: about** | [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The years. The class is `oz-years`. |

You enter the classes in the **Custom Class** field of the widget.

## Oraz widgets

To add a widget, click **Add Element** in a column of the Layout Builder and open **Oraz**.

For a link to a page of your own site, enter `index.php?Itemid=123`, where `123` is the **ID** of its menu item. For another site, enter the full address.

For a sound, enter a path of your site, for example `images/song.mp3`. Files that play together must have the same length. Nothing plays before the visitor presses a button.

### Room with a ceiling

![The settings of the Room with a ceiling widget](/img/astroid-templates/oraz-widget-room.png)

| Setting | What it does |
| --- | --- |
| **Title**, **Tag of the title**, **Text** | |
| **Name in large letters** | Stands on the floor and is squeezed by the ceiling. Up to nine letters. |
| **Height of the tallest member in metres** | The person who stands next to the letters. |
| **Rooms, from low to high** | One on each line: `Button \| Name on the sign \| height in metres \| people`. |
| **Parts of the song** | One on each line: `Name \| file`. Up to five files. Every room adds something to the sound. |
| **Length of one round in seconds** | The part that is repeated. `0` is the whole file. |
| **Beats per minute** | The audience jumps with it. |
| **Text of the button**, **Link** | |

### Debut with fruit

![The settings of the Debut with fruit widget](/img/astroid-templates/oraz-widget-debut.png)

| Layout | What it shows |
| --- | --- |
| **Portraits on the first screen, with a line of days** | The members behind fruit. The visitor pulls the fruit along the days. |
| **Calendar: a fruit for every day** | The days until the release. A click opens what there is on a day. |
| **One song in four stages** | Four files that run at the same time. |

| Setting | What it does |
| --- | --- |
| **Title**, **Tag of the title**, **Text** | |
| **First day**, **Day of the release** | Dates such as `2027-02-26`. |
| **People** | First screen only. Up to eight, in the order of the letters. Each one has a **Name**, a **Letter**, a **Picture** and a date in **Shown from**. |
| **What there is on a day** | Calendar only. Each item has a **Day**, a **Title**, a **Text**, a **Picture**, a **Sound** and a button. |
| **Four stages of the song** | One on each line: `Name \| file \| sentence`. |
| **Length of one round in seconds** | The part that is repeated. |
| **Text of the button**, **Link** | |

### Stands with light sticks

![The settings of the Stands with light sticks widget](/img/astroid-templates/oraz-widget-stands.png)

| Layout | What it shows |
| --- | --- |
| **The stands on the first screen** | Thousands of light sticks that write a word. Visitors type their own and keep it as a wallpaper. |
| **Formations of a dance** | The stage from above, with the way of every member. |
| **Light stick for the telephone** | A lamp in the colour of a member that follows the beat. |
| **Photo cards to collect** | Packs with three cards. |

| Setting | What it does |
| --- | --- |
| **Title**, **Tag of the title**, **Text** | |
| **Name of the group** | |
| **Members** | Up to seven. Each one has a **Name**, a **Colour** (one for light and one for dark) and a **Picture** for the photo cards. |
| **Words that the stands write by themselves** | First screen only. One on each line, up to 24 letters. |
| **Formations** | Formations only. One on each line: `Name \| 20 50, 40 60, 60 60 \| sentence`. The two numbers of a member are *across* and *down*, in percent of the stage. The front of the stage is at the bottom. |
| **Kinds of cards** | Photo cards only. Three lines, `day`, `night` and `foil`, each with a name: `day \| Day`. The third one is rare. |
| **Loop**, **Length of one round in seconds** | The song for the stands and for the formations. |
| **Beats per minute** | |
| **Text of the button**, **Link** | |

## Header, footer and template options

| Part | Where you change it |
| --- | --- |
| Header and footer of all pages | The [Sub Layouts](../layout-builder/sub-layouts.md) **Oraz header** and **Oraz footer**, under **Template Options → Layout → Sub Layouts**. |
| Logo and favicon | [Logo Options](../header/logo-options.md) and [Favicon](../basic-settings/favicon.md). |
| Menu | See [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md) and [Off Canvas Menu](../header/off-canvas-menu.md). |
| Icons and the button next to the menu | A **Custom** module in the position `header-tools`. |
| Sign-up form in the footer | The [Form Builder](../widgets/utilities/formbuilder.md) widget in **Oraz footer**. It mails to `newsletter@example.com`: change the **Recipient Email** to your own address. |
| Links in the footer | **Menu** modules in the positions `footer-1` to `footer-4`, and a **Custom** module with the legal line in the position `footer`. |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). |
| Fonts | [Typography](../styling/typography.md). The display fonts of the three looks come with the template. |
| Social links | [Social Profile](../miscellaneous/social-profile.md). |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md). |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md). |

## Good to know

- The bands, members, songs, dates and prices of the demo are made up, and the people in the photos have nothing to do with them. Replace all of it before you publish.
- The dates of the demo are fixed and lie between January and March 2027. Change them in the widgets.
- The songs and the covers of the demo were made for this template. You may use them on your own site.
- Tickets, records and gigs are a request, not an order. The choice goes into the contact form and you answer it. The template has no cart and no payment.
- **My list** and the photo cards are kept in the browser of the visitor.
- All animation stops for visitors who ask their device for less motion.
- The contact and the forms of the quickstart use addresses at `example.com`. Replace them with your own.
- The free version of TZ Portfolio holds a limited number of articles. The demo uses 23. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
