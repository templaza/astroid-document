---
sidebar_position: 3
---

# Foodz

**Foodz** is a restaurant and hotel template for **Joomla 6**, built on **Astroid Framework 4**. The dishes, the rooms and the classes are kept in **TZ Portfolio 5**. The template has three home pages for three kinds of house: a restaurant with one long table, a small hotel, and a noodle kitchen.

![The three home pages of Foodz: Restaurant, Hotel and Noodle kitchen](/img/astroid-templates/foodz-overview.jpg)

This page shows you how to install Foodz and how to build every page of the demo. Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Foodz uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.0 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Dishes, the noodle board, rooms and classes. |
| Add-ons for TZ Portfolio | | **Date** and **Number** for the fields. **Team & Credits**, **Shortlist**, **Leads**, **Testimonials**, **Google Map** and **Gallery** are optional, see [More pages](#more-pages). |
| TZ Portfolio for page builders | 1.0.0 or newer | The **Projects** widget that shows dishes and rooms inside a page layout. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.3 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Foodz 1.0.1 was tested with Joomla 6.2.2, Astroid 4.0.2, TZ Portfolio 5.1.2 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Foodz

Foodz comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_foodz_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_foodz_v….zip` | A Joomla 6 site that you already have. |

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/foodz` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched. After the installation a table lists what Foodz can also use and what is still missing, with a link for each item.
2. Open **Components → TZ Portfolio** once and click through its four steps to finish the setup.
3. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the add-ons that you want to use. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
4. Go to **System → Site Template Styles** and make **Foodz** the default style.
5. Create your content and your pages as described below.

:::note
On an existing site the layouts arrive with the texts of the demo, but without categories and links, because those belong to your site. Open each widget that you use and choose your own category and links. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Foodz a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours and the fonts of one of the three houses.

![A menu item with the Astroid Layout "Page: choose a chair"](/img/astroid-templates/foodz-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type** from the table below. For a **Single Article**, select an article: its title and its text become the head of the page.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table. Type a space before the class, for example ` skin-persiana`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/foodz-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Use it for | Menu Item Type | Page Class |
| --- | --- | --- | --- |
| **Home: Restaurant** | Home page of a restaurant | Featured Articles or Single Article | ` skin-linen` |
| **Home: Hotel** | Home page of a hotel | Featured Articles or Single Article | ` skin-persiana` |
| **Home: Noodle kitchen** | Home page of a street food kitchen | Featured Articles or Single Article | ` skin-hem` |
| **Page: choose a chair** | Plan of the table with the next evenings | Single Article | ` skin-linen` |
| **Page: build your bowl** | The bowl builder on a page of its own | Single Article | ` skin-hem` |
| **Page: breakfast card** | An order form that looks like the card on a hotel door | Single Article | ` skin-persiana` |
| **Page: about** | Story, people and history | Single Article | none |
| **Page: questions** | Questions and answers in groups | Single Article | none |
| **Page: contact** | Contact form and the addresses | Single Contact | none |
| **Page: elements** | Every building block on one page | Single Article | none |
| **Page: classes (Astroid Pro)** | Dates of classes and evenings, by month | Single Article | ` skin-linen` |
| **Page: what a stay costs (Astroid Pro)** | Price of a stay | Single Article | ` skin-persiana` |
| **Page: map of the bay (Astroid Pro)** | A drawn map with points to press, and photos | Single Article | ` skin-persiana` |
| **Page: which table is yours (Astroid Pro)** | Four questions, one answer | Single Article | none |
| **Page: vouchers (Astroid Pro)** | Three gift vouchers | Single Article | none |
| **Foodz page** | Every other page: header, content, footer | Any | none, or a skin |

**Foodz page** is the default layout. A menu item without an Astroid Layout uses it. The menu, the list of rooms, the noodle board, the journal and the search page are made this way.

The home layouts do not show the article of the menu item. Everything on them is a widget.

### Skins

| Page Class | House | Look |
| --- | --- | --- |
| none, or ` skin-linen` | Restaurant | White linen, red thread and navy. Headings are drawn in cross-stitch. |
| ` skin-persiana` | Hotel | Pale green and shutter green, with a serif display font. |
| ` skin-hem` | Noodle kitchen | Yellow and blue, with a heavy rounded display font. |

A skin works on every menu item. In the demo the list of rooms is a TZ Portfolio page with the class ` skin-persiana`.

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Foodz** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Foodz in Template Options](/img/astroid-templates/foodz-layouts.png)

Foodz adds three widgets to the Layout Builder. You find them under **Foodz** when you add an element. Their settings are listed in [Foodz widgets](#foodz-widgets). All other parts of the pages are widgets of Astroid and Astroid Pro.

![The Foodz widgets in the "Select an Element" dialog](/img/astroid-templates/foodz-add-element.png)

:::tip
An update of Foodz does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The tables list the sections of each home layout, from top to bottom, and what you set in them.

### Home: Restaurant

| Section | Widgets | What you set |
| --- | --- | --- |
| First | [Heading](../widgets/typography/heading.md), [Long table](#long-table), [Raw HTML](../widgets/advanced/raw-html.md) | Your sentence, the table and the opening lines. |
| The evening | [Long table](#long-table) | The category of your courses. |
| Why fourteen | Raw HTML, Heading, [Text](../widgets/typography/text.md) | A photo and your story. |
| The chairs | Heading, [Long table](#long-table) | The number of chairs and the taken ones. |
| Guest book | Heading, Text, [Testimonials](../widgets/utilities/testimonials.md) | What guests wrote. |
| Classes | Heading, Text, Projects | The TZ Portfolio category of your classes. |
| Before you come | Heading, Raw HTML | Address, hours and house rules. |

### Home: Hotel

| Section | Widgets | What you set |
| --- | --- | --- |
| The house front | [Front of the hotel](#front-of-the-hotel) | The category of your rooms and the words on the wall. |
| The house | Heading, Text, Raw HTML | Your story and three facts. |
| The winds | Heading, Text, [Hotspot](../widgets/media/hotspot.md) | A compass with a point for each room. Needs Astroid Pro. |
| Breakfast | Raw HTML, Heading, Text, [Button](../widgets/utilities/button.md), Testimonials | A photo, the text and the link to the breakfast card. |
| The bay | Raw HTML | Photos and a link to the map of the bay. |
| Guests | Heading, Testimonials | What guests wrote. |
| Good to know | Heading, Raw HTML, Button | Arrival, parking and the link to the contact page. |

### Home: Noodle kitchen

| Section | Widgets | What you set |
| --- | --- | --- |
| Bowl | [Bowl builder](#bowl-builder) | Your broths, noodles and things to throw in. |
| Band | [Marquee](../widgets/utilities/marquee.md) | A running line of words. Needs Astroid Pro. |
| The alley | Heading, Text, Raw HTML | Your story and three photos. |
| The board | Heading, Text, Projects | The TZ Portfolio category of your noodle board. |
| How to eat | Heading, Raw HTML | Four steps. |
| Marco | Testimonials | One quote. |
| Visit | Raw HTML, Heading | A photo, hours and address. |

**Projects** is the widget of the plugin *TZ Portfolio for page builders*. You find it under **TZ Portfolio** in the "Select an Element" dialog. Choose a category in it, and Foodz shows the articles as dishes, rooms or classes.

## Dishes, noodles, rooms and classes

Dishes, the noodle board, rooms and classes are articles of TZ Portfolio. A site made with the quickstart has the categories and fields below already.

Foodz tells the four kinds apart by one field each:

| An article with a value in | Is shown as |
| --- | --- |
| **Course** | A dish of the restaurant |
| **Name on the board** | A bowl or a small thing of the noodle board |
| **Window in the facade** | A room |
| **Date** | A class or an evening |

### 1. Create the field groups and the fields

1. Go to **TZ Portfolio → Field Groups** and create four groups: **Dish**, **Noodle board**, **Room** and **Class or evening**.
2. Go to **TZ Portfolio → Fields** and click **New** for each field of the tables below. Enter the **Title**, choose the **Fields Group** and the **Type**.
3. For a **Dropdown List** or **Checkboxes** field, click **Add an option** for each option and enter it as the **Text**. Leave **Value** empty.

:::caution
Write the titles exactly as in the tables. Foodz finds the fields by these titles. Use only the fields that you need: the others can be left out.
:::

**Dish**

| Title | Type | Example, or the options |
| --- | --- | --- |
| Course | Dropdown List | `Small`, `Middle`, `Large`, `Sweet`, or your own names |
| On the table at | Text | `19:40` |
| Price | Number | `14` |
| Cutlery | Dropdown List | `Fork`, `Spoon`, `Knife and fork`, `Fish knife and fork`, `Dessert spoon and fork`, `Fingers` |
| Goes with | Text | `Vermentino, Colli di Luni` |
| Colour in the glass | Dropdown List | `White`, `Red`, `Rosé`, `Sparkling`, `Amber`, `Clear` |
| Comes from | Text | `Our garden in Pegli` |
| Good for | Checkboxes | `Vegetarian`, `Vegan` |
| Contains | Checkboxes | The allergens that you name on your menu, for example `Gluten`, `Eggs`, `Milk`, `Nuts`, `Fish` |

**Noodle board**

| Title | Type | Example, or the options |
| --- | --- | --- |
| Name on the board | Text | `Phở bò` |
| Heat | Dropdown List | `Not hot`, `A little`, `Hot` |
| Price, Good for, Contains | | The same fields as for a dish. Add the group **Noodle board** to them as a second **Fields Group**. |

**Room**

| Title | Type | Example |
| --- | --- | --- |
| Window in the facade | Number | `1`. The place of the room on the [Front of the hotel](#front-of-the-hotel). |
| Wind | Text | `North wind, clear and cold`. A line below the name. |
| Price | Number | `165`. The price of one night. Add the group **Room** to the field **Price**. |
| Size | Number | `19`, in square metres |
| Sleeps | Number | `2` |
| Floor | Text | `Second floor` |
| Bed | Text | `Double, 160 cm` |
| View | Text | `The hill and the bell tower` |
| Taken on | Textarea | The nights when the room is not free, see [Add a room](#4-add-a-room). |

**Class or evening**

| Title | Type | Example |
| --- | --- | --- |
| Date | Date | `2027-02-08` |
| Starts | Text | `18:00` |
| Takes | Text | `3 hours` |
| Price | Number | `75`. Add the group **Class or evening** to the field **Price**. |
| Places | Number | `8` |
| Places left | Number | `5` |
| Place | Text | `Fourteen, Vico dell'Olio 14` |

The types **Date** and **Number** come from the add-ons of the same name. Without them, choose **Text** and write a date as `2027-02-08`.

For more about fields, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 2. Create the categories

1. Go to **TZ Portfolio → Categories** and click **New**.
2. Enter the **Title** and choose the **Group Field** of the category from the table.
3. Save the category.

| Category | Group Field | In the demo |
| --- | --- | --- |
| Dishes | Dish | With the categories **Fourteen**, **Small**, **Middle**, **Large** and **Sweet** below it. **Fourteen** holds the seven courses of the evening. |
| Noodle board | Noodle board | With **Bowls**, **Small things** and **To drink** below it. |
| Rooms | Room | |
| Classes | Class or evening | |

On the menu and on the noodle board the dishes are listed in groups, and the title of each group is the category of the dish.

### 3. Add a dish

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name of the dish as the **Title**. Write one or two sentences as the text.
3. Choose the **Main Category**, leave **Group Field** at *Inherit from category* and choose **Image** as the **Media Type**.
4. Add the photo on the **Image** tab. A square photo of the plate from above works best.
5. Click **Save**. The fields of a group are loaded after the first save.
6. Open the **Fields** tab, open the group **Dish** and fill in the fields.
7. Save the article.

![The fields of a dish](/img/astroid-templates/foodz-dish-fields.png)

Good to know about a dish:

- **Contains** and **Good for** make the filter *What can you not eat?* above the menu. A visitor ticks an allergen once, and the choice is kept on the menu, on the noodle board and in the bowl builder.
- **On the table at** is the hour of a course. The [Long table](#long-table) widget uses it to lay out the evening, course by course.
- **Cutlery** draws the place setting on the page of the dish. **Goes with** and **Colour in the glass** fill the glass next to it.
- A bowl of the noodle board is made the same way, with the fields of the group **Noodle board**.

![The menu with the allergen filter](/img/astroid-templates/foodz-the-menu.jpg)

### 4. Add a room

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name of the room as the **Title**. Write a short introduction, add a **Read More** break and write the long text below it.
3. Choose **Rooms** as the **Main Category** and **Image** as the **Media Type**, and add the photo on the **Image** tab.
4. Click **Save**, open the **Fields** tab and fill in the fields of the group **Room**.
5. Save the article.

![The fields of a room](/img/astroid-templates/foodz-room-fields.png)

**Window in the facade** is the number of the window that belongs to the room. The windows are counted from the top left, row by row. A window without a room is painted on the wall.

In **Taken on**, write one line for each time the room is not free:

```text
2027-04-01 to 2027-04-06
2027-05-14
Fri, Sat
today+3 to today+5
```

A line is a period, one day, weekdays, or days counted from today. The first and the last day of a period are both taken. On these nights the shutters of the room are closed on the home page.

![The list of rooms](/img/astroid-templates/foodz-rooms.jpg)

### 5. Add a class or an evening

Create an article in the category **Classes** in the same way and fill in the fields of the group **Class or evening**. A class whose **Date** has passed leaves the Projects widget on the home page by itself. When **Places left** is `0`, the page of the class says that it is full and offers the waiting list.

### 6. Create the list pages

The menu, the noodle board, the list of rooms and the list of classes are menu items of TZ Portfolio.

1. Go to **Menus → Main Menu** and click **New**.
2. Choose **TZ Portfolio → Portfolio** as the **Menu Item Type**.
3. Select your categories in **Choose a Category**.
4. Open **Basic Options**. Set **Show Filter** and **Show Sort** to **Hide** and choose the columns, for example 1, 2, 2, 3 and 3 for the menu and 1, 2, 2, 4 and 4 for the rooms.
5. Open **Page Display** and enter the **Page Class** of the house, for example ` skin-linen` for the menu.
6. Save the menu item.

![The menu item of the menu](/img/astroid-templates/foodz-menu-portfolio.png)

You do not choose an Astroid Layout here: the list uses the default layout **Foodz page**. Foodz draws the cards by itself, as dishes, rooms or classes, from the fields of the articles.

### 7. The page of a dish or a room

The page of one article is built with the Layout Builder of TZ Portfolio, under **TZ Portfolio → Layouts**. The quickstart has four layouts: **Foodz - Dish**, **Foodz - Noodle board**, **Foodz - Room** and **Foodz - Class**. Each category uses one of them: you choose it in the field **Style** of the category.

On an existing site, open the default layout under **TZ Portfolio → Layouts** and keep the elements **Title**, **Media**, **Introtext**, **Fields** and **Fulltext**. Remove the elements that you do not want to show, such as **Hits**, **Author** and **Created Date**. Foodz shows the fields in its own way: the price, the hour of the course, the allergens, the facts of a room and the button that asks for it.

## Pages made with widgets

These pages are a **Single Article** menu item with an Astroid Layout, see [Create a page](#create-a-page). The article gives the title and the first lines. The rest is in the layout.

| Page of the demo | Astroid Layout | Widgets to edit |
| --- | --- | --- |
| Choose your chair | Page: choose a chair | [Long table](#long-table) with the layout *Choose your chair*, Raw HTML, Projects |
| Build your bowl | Page: build your bowl | [Bowl builder](#bowl-builder), Raw HTML, Projects |
| Breakfast card | Page: breakfast card | [Form Builder](../widgets/utilities/formbuilder.md) |
| About us | Page: about | Raw HTML, Text, [Grid](../widgets/utilities/grid.md), Horizontal Timeline |
| Questions | Page: questions | Three [Accordion](../widgets/utilities/accordion.md) widgets and a Button |
| Contact | Page: contact | Raw HTML with the three addresses |
| Elements | Page: elements | One of everything, to copy from |

![The page "Choose your chair"](/img/astroid-templates/foodz-chairs.jpg)

Good to know:

- The breakfast card is a form of the Form Builder. It mails to `breakfast@example.com`: change the **Recipient Email** of the widget to your own address.
- The contact page is a **Contacts → Single Contact** menu item. Create the contact under **Components → Contacts** first. Its form is the form of Joomla.

## Pages with Astroid Pro

These pages use widgets of [Astroid Pro](../astroid-pro/pro-features.md). Without Astroid Pro the template still works: the sections with a Pro widget are left out of the page.

| Page of the demo | Astroid Layout | Pro widget | What you set |
| --- | --- | --- | --- |
| Classes and evenings | Page: classes | [Events](../widgets/utilities/events.md) | The dates, places, prices and places left. |
| What a stay costs | Page: what a stay costs | [Estimator](../widgets/utilities/estimator.md) | The rooms with their prices, the nights, the people and the extras. |
| The bay | Page: map of the bay | [Hotspot](../widgets/media/hotspot.md), [Flex Gallery](../widgets/media/flex-gallery.md) | The points on the map and the photos. |
| Which table is yours? | Page: which table is yours | [Finder](../widgets/utilities/finder.md) | The questions, the answers and the results with their links. |
| Gift vouchers | Page: vouchers | [Pricing Table](../widgets/utilities/pricing-table.md) | Three vouchers with their prices and buttons. |
| About us | Page: about | [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The years of the house. |
| Home: Hotel, Home: Noodle kitchen | | Hotspot, [Marquee](../widgets/utilities/marquee.md) | See [Home pages](#home-pages). |

![The page "What a stay costs", made with the Estimator widget](/img/astroid-templates/foodz-stay.jpg)

![The page "Classes and evenings", made with the Events widget](/img/astroid-templates/foodz-classes.jpg)

The dates of the Events widget are typed in the widget. They are not read from the articles of the category **Classes**.

## Foodz widgets

### Long table

One widget for the restaurant with three looks. You choose the look in **Layout**.

| Layout | What it shows |
| --- | --- |
| **Row of chairs with the free places** | A row of chairs for tonight, with the number of free places. Used at the top of the home page. |
| **The evening, course by course** | The courses of a category, laid out along a table by the hour in **On the table at**. |
| **Choose your chair** | The plan of the table. The visitor picks an evening and one or more chairs, and sends them to the contact form. |

![The settings of the Long table widget](/img/astroid-templates/foodz-widget-long-table.png)

| Group | Setting | What it does |
| --- | --- | --- |
| Courses | **TZ Portfolio category** | The category of the courses. Categories below it are included. |
| Courses | **Most courses (0 is all)**, **Words after the last course** | How many courses are shown, and a closing line. |
| Table | **Chairs** | The number of chairs at the table. |
| Table | **Open on** | The weekdays with a service: `Tue, Wed, Thu, Fri, Sat`. |
| Table | **Starts at** | The hour of the evening: `19:30`. |
| Table | **Evenings to choose from** | How many of the next evenings a visitor can pick. |
| Table | **Price of one chair** | A number. |
| Table | **Taken chairs** | One party on each line, see below. |
| Table | **About the chairs** | A few words about a chair: `Number \| A few words`, one on each line. |
| Button | **Text of the button**, **Link** | The button of the first two looks. Enter an address, or a menu item as `index.php?Itemid=…`. |

```text
When | Chairs | What they like to talk about
Fri, Sat | 1-4, 9 | old radios
2027-02-14 | 5, 6
2027-08-01 to 2027-08-14 | 1-14
```

**When** is one or more weekdays, a date or a period. The third part is optional: it is shown to the visitor who takes the chair next to this party.

### Front of the hotel

The top of the hotel home page: a painted house front. Every window is a room. The visitor chooses the first night and the number of nights, and the shutters of the free rooms open. A press on a window shows the room with the price of the stay.

![The front of the hotel on the home page](/img/astroid-templates/foodz-facade.jpg)

![The settings of the Front of the hotel widget](/img/astroid-templates/foodz-widget-front-of-the-hotel.png)

| Group | Setting | What it does |
| --- | --- | --- |
| Rooms | **TZ Portfolio category** | The category of the rooms. |
| Rooms | **Windows in a row**, **Floors** | The size of the house front. With 6 windows on 2 floors, the windows have the numbers 1 to 12. |
| Text | **Words on the wall**, **Tag of these words** | The headline, and whether it is the H1 or an H2 of the page. |
| Text | **Line below the name**, **A few words** | Two short texts next to the headline. |
| Text | **Nights at the start** | The number of nights that is chosen when the page opens. |
| Text | **What a painted window says** | The line a visitor reads after a press on a window without a room. |

A room is free on a night when no line of its field **Taken on** covers that night, see [Add a room](#4-add-a-room).

![The card of a room after a press on its window](/img/astroid-templates/foodz-room-card.jpg)

### Bowl builder

The visitor picks a broth and noodles and throws things into a drawn bowl. The slip next to the bowl adds up the price, and the allergens of the bowl are checked against what the visitor cannot eat.

![The bowl builder](/img/astroid-templates/foodz-bowl.jpg)

![The settings of the Bowl builder widget](/img/astroid-templates/foodz-widget-bowl-builder.png)

| Group | Setting | What it does |
| --- | --- | --- |
| What there is | **Broths** | One broth on each line: `Name \| Price \| Colour \| Allergens \| Vegan (yes or empty)`. The colour is a hex code. |
| What there is | **Noodles** | One on each line: `Name \| Price \| Drawing \| Allergens \| Vegan`. The drawings are `flat`, `round`, `wheat` and `glass`. |
| What there is | **Things to throw in** | One on each line: `Name \| Price \| Drawing \| Allergens \| Vegan`. |
| Text | **Most things in a bowl** | How many things fit in one bowl. |
| Text | **Title**, **Tag of the title**, **A few words** | The heading above the bowl and a short text. |

```text
Beef, eighteen hours | 6 | #b8752b | Celery |
Mushroom and onion | 5 | #c9923a | Celery, Soya | yes
```

The drawings for the things to throw in are `beef`, `balls`, `shrimp`, `tofu`, `egg`, `mushroom`, `sprouts`, `scallion`, `basil`, `chilli`, `lime`, `onion`, `corn` and `peanuts`. Write the allergens with the same words as the options of the field **Contains**.

## Requests go to the contact form

A chair, a room, a bowl, the price of a stay and a voucher are a request, not a booking. The button opens the contact page of the site. The choice is shown there on a slip, and it is written into the subject and the message of the form.

![The contact page with the chosen chairs](/img/astroid-templates/foodz-order.jpg)

- The Foodz widgets find the contact page by themselves: it is the first **Single Contact** menu item of the site.
- In the Pro widgets you set the link yourself. Enter the menu item of the contact page as `index.php?Itemid=…` in the link of the Estimator, the Finder and the Pricing Table.
- Nothing is paid online, and two visitors can ask for the same chair or room. Mark it as taken in **Taken chairs** or **Taken on** after you have confirmed a request.

## More pages

| Page of the demo | How it is made |
| --- | --- |
| People | A **TZ Portfolio → Addon - Team** menu item. The people come from the add-on **Team & Credits**, and you can name them on a dish or a class. |
| My list | A **TZ Portfolio → Addon - Shortlist** menu item. With the add-on **Shortlist**, every dish and room gets a heart, and this page lists the ones a visitor kept. |
| Page of a room | The add-ons **Gallery**, **Google Map**, **Testimonials** and **Leads** add photos, a map, guest quotes and a question form to the page of a room. |
| Journal | An **Articles → Category Blog** menu item of Joomla. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Search | A **Smart Search → Search** menu item. |
| Log in | A **Users → Login Form** menu item. |
| Offline page | Foodz has its own offline page with the name of the site and the days until you open. Set the date as described in [Offline Page](../miscellaneous/offline-page.md). |
| Error page | See [Error Page](../miscellaneous/error-page.md). |

For the add-ons, see the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.

## Header, footer and template options

The header and the footer are [Sub Layouts](../layout-builder/sub-layouts.md), so you change them once for all pages. You find **Foodz header** and **Foodz footer** under **Template Options → Layout → Sub Layouts**.

The footer holds:

- The names and addresses of the three houses, as Raw HTML.
- A sign-up form made with [Form Builder](../widgets/utilities/formbuilder.md). It mails to `newsletter@example.com`: change the **Recipient Email** of the widget to your own address.
- The module positions `footer-1`, `footer-2` and `footer-3` for three menus, and `footer` for the line with the copyright.

In the demo the icons for search and *My list* and the **Reserve** button in the header are a **Custom** module in the position `header-tools`.

Everything else is set with the options of Astroid:

| To change | See |
| --- | --- |
| Logo and favicon | [Logo Options](../header/logo-options.md), [Favicon](../basic-settings/favicon.md) |
| Header and menu | [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md), [Off Canvas Menu](../header/off-canvas-menu.md) |
| Fonts | [Typography](../styling/typography.md) |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). Foodz has both modes for all three skins. |
| Social links | [Social Profile](../miscellaneous/social-profile.md) |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md) |
| Sharing pictures and titles | [Open Graph](../menu-settings/open-graph.md) |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md) |

## Good to know

- The colours and the fonts of the three skins are part of the template. To restyle a part of a page, add your own rules in [Custom CSS](../custom-code/custom-css.md).
- The contact and the forms of the quickstart use addresses at `example.com`. Replace them with your own.
- Registration of new users is switched off in the quickstart.
- The free version of TZ Portfolio holds a limited number of articles. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
