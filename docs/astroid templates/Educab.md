---
sidebar_position: 6
---

# Educab

**Educab** is a template for universities, high schools and graduate schools on **Joomla 6**, built on **Astroid Framework 4**. The programmes and the subjects are kept in **TZ Portfolio 5**. The template has three home pages for three kinds of school: silk in the colours of the faculties, a coat of arms that opens, and an engraved rosette for every master's degree.

![The home pages of Educab and its other pages](/img/astroid-templates/educab-overview.jpg)

This page shows you how to install Educab and how to build the pages of the [demo](https://educab.astroidframe.work/). Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Educab uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.3 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.3 or newer | Programmes, master's degrees, subjects and people. |
| Syllabus, a [style for TZ Portfolio](https://tzportfolio.com/download/styles.html) | 1.0.0 or newer | The lists and the pages of programmes and subjects, and the timetable. |
| Add-ons for TZ Portfolio | | **Number** and **Date** for the fields. **Team & Credits** for the people. **Shortlist** for the bookmarks and the page *My list*. **Leads** (1.1.0 or newer) for the question form of a master's degree. **Accordion** and **Testimonials** for the questions and the quotes of an article. |
| [TZ Portfolio for page builders](https://tzportfolio.com/download/integrations.html) | 1.0.0 or newer | The **Projects** widget, which shows programmes and subjects on the home pages. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.4 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Educab 1.0.1 was tested with Joomla 6.2.2, Astroid 4.0.3, Astroid Pro 1.3.4, TZ Portfolio 5.1.3 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Educab

Educab comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_educab_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_educab_v….zip` | A Joomla 6 site that you already have. |

:::caution
An earlier template for Joomla is also called Educab. It uses the same folder, `tz_educab`, but the two have nothing else in common. The new package stops when it finds the earlier template and changes nothing. Use the quickstart, or another Joomla site.
:::

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/educab` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Go to **System → Global Configuration → Server** and set your **Website Time Zone**. The countdown and the opening hours follow it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own: the schools, the people, the fees and the dates are made up.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once and follow its steps to finish the setup.
3. Go to **TZ Portfolio → Styles**, click **Install / Update** and install the style **Syllabus**.
4. Upload the template package once more. Now that TZ Portfolio is set up, the installer adds the field groups **Programme** and **Subject** with their fields, and three article layouts. It only adds what is missing and changes nothing that is there.
5. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the add-ons from the table above. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
6. Install **TZ Portfolio for page builders** under **System → Install → Extensions** and, if you have it, Astroid Pro. Sections that need them stay hidden until they are installed.
7. Go to **System → Site Template Styles** and make **Educab** the default style.
8. Create your content and your pages as described below.

:::note
If TZ Portfolio was already set up before step 1, the fields and layouts are added at once and you can skip step 4.
:::

:::note
On an existing site, open each widget that you use and choose your own category and links, because those belong to your site. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Educab a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours, the display font and the head of the page.

![A menu item with the Astroid Layout "Page: fees"](/img/astroid-templates/educab-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type**. For most pages this is **Articles → Single Article**: the title and the text of the article become the head of the page.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table below. Type a space before the class, for example ` skin-school`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/educab-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Page Class | What it is |
| --- | --- | --- |
| **Home: University** | ` skin-university` | Moving silk that takes the colour of the faculty the visitor chooses. |
| **Home: High school** | ` skin-school` | A coat of arms with four quarters that open. |
| **Home: Graduate school** | ` skin-graduate` | One engraved rosette for every programme. |
| **Page: which degree** (Pro) | ` skin-university` | Five questions that end in a programme. |
| **Page: fees** (Pro) | ` skin-university` | A calculator for a year, and what is in the fee. |
| **Page: open days** (Pro) | ` skin-university` | Dates by month and a countdown to the next one. |
| **Page: the campus** (Pro for the plan) | ` skin-university` | A plan with places to press, the way and the opening hours. |
| **Page: a day at school** | ` skin-school` | A line from morning to evening with pictures. |
| **Page: four houses** | ` skin-school` | Ties, people and the house cup. |
| **Page: clubs** | ` skin-school` | A timetable by day with a filter and a plan of one's own. |
| **Page: admission** | ` skin-school` | Five steps and a form for a visit. |
| **Page: term dates** | ` skin-school` | The school year on one page, to look at and to print. |
| **Page: funding** (Pro) | ` skin-graduate` | What a month costs, with the numbers of the visitor. |
| **Page: dates and deadlines** (Pro) | ` skin-graduate` | Everything with a date, by month. |
| **Page: diploma** | ` skin-graduate` | The visitor chooses a programme, writes a name and prints the diploma. |
| **Page: about** (Pro for the history) | none | The history, figures, people and what you promise. |
| **Page: questions** | none | Questions and answers in groups. |
| **Page: contact** | none | A form that knows what somebody has chosen, the opening hours and the way. |
| **Page: elements** | none | Every building block on one page. |
| **Educab page** | none, or a skin | Every other page: header, content, footer. |

**Educab page** is the default layout. A menu item without an Astroid Layout uses it. The lists of programmes and subjects, the people, the news and the login page are made this way.

Layouts marked with *Pro* have a section that needs [Astroid Pro](#pages-with-astroid-pro).

### Skins

| Page Class | Look |
| --- | --- |
| none, or ` skin-university` | The university, in red silk with a tall serif display font. |
| ` skin-school` | The high school, in bottle green and yellow with a sturdy serif display font. |
| ` skin-graduate` | The graduate school, in pale blue and navy with a wide sans serif display font and engraved lines. |

A skin works on every menu item, also on a list of TZ Portfolio. Each skin has a light and a dark side, which the visitor switches in the header.

When a visitor chooses a faculty on the first screen of the university, the other pages in ` skin-university` take its colour as well, until the browser is closed. You can switch this off in the widget [Silk of the faculties](#silk-of-the-faculties).

The menu items of the demo have a second class, such as `ed-home` or `ed-index`. It changes nothing by itself. You can use it to address one page in your own [Custom CSS](../custom-code/custom-css.md).

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Educab** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Educab in Template Options](/img/astroid-templates/educab-layouts.png)

Educab adds three widgets of its own to the Layout Builder: **Silk of the faculties**, **Shield of the school** and **Engraved programmes**. You find them under **Educab** when you add an element. Their settings are listed in [Educab widgets](#educab-widgets).

![The Educab widgets in the "Select an Element" dialog](/img/astroid-templates/educab-add-element.png)

:::tip
An update of Educab does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The three home layouts have no component area, so the content of the menu item is not shown. The widgets of the layout make the whole page.

1. Create a menu item of the type **Articles → Featured Articles**. A **Single Article** works too.
2. Choose **Home: University**, **Home: High school** or **Home: Graduate school** in **Astroid Layout**.
3. Enter the **Page Class** of the layout.
4. To make it the first page of the site, set **Default Page** to **Yes**.

You do not need all three. If you have one school, delete the menu items of the other two and their ribbons in the [footer](#header-footer-and-template-options).

### Home: University

![The first screen of the university after a visitor has chosen Law](/img/astroid-templates/educab-home-university.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| Silk | [Silk of the faculties](#silk-of-the-faculties) | The faculties, their colours and the two buttons. |
| Programmes | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), Projects | The category of your programmes. The widget shows articles that are marked as **Featured**. |
| The library | [Raw HTML](../widgets/advanced/raw-html.md), Heading, Text, Opening Hours | The photo, the hours and the holidays. |
| How to read a hood | Heading, Text, [Hotspot](../widgets/media/hotspot.md) (Pro) | A picture with numbers, and what stands behind each. |
| Open day | Heading, [Countdown](../widgets/utilities/countdown.md) (Pro), Text, [Button](../widgets/utilities/button.md) | The date of the next open day. |
| News | Heading, Text, [Articles](../widgets/joomla/articles.md) | The category of your news. |
| What people say | [Testimonials](../widgets/utilities/testimonials.md) | The quotes. |

### Home: High school

![The coat of arms of the high school](/img/astroid-templates/educab-home-high-school.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| The shield | [Shield of the school](#shield-of-the-school) | The four quarters and the motto. |
| A day | Heading, Text, [Steps](../widgets/utilities/steps.md) | The hours of an ordinary day. |
| Subjects | Heading, Text, Projects | The category of your subjects. |
| Houses | Heading, Text, Raw HTML | The names and texts of the houses. |
| Honours board | Raw HTML | The years, names and sentences. |
| Admission | Raw HTML, Heading, Text, Button | The photo, the dates and the link to the page of the admission. |
| What people say | Testimonials | The quotes. |

### Home: Graduate school

![The rosettes of the graduate school](/img/astroid-templates/educab-home-graduate-school.jpg)

| Section | Widgets | What to change |
| --- | --- | --- |
| Rosettes | [Engraved programmes](#engraved-programmes) | The names, degrees and links of the programmes. |
| Programmes | Heading, Text, Projects | The category of your master's degrees. |
| The class | Heading, Text, Raw HTML | What your students did before. |
| Who teaches | Heading, Text, [Grid](../widgets/utilities/grid.md) | The people. |
| Money | Heading, Button | The link to the page about funding. |
| The next dates | Heading, Text, [Events](../widgets/utilities/events.md) (Pro) | The next four dates. |
| Diploma | [Engraved programmes](#engraved-programmes) | The name of the school, the place and who signs. |
| What people say | Testimonials | The quotes. |

The **Projects** widget belongs to the plugin **TZ Portfolio for page builders**. You find it under **TZ Portfolio** when you add an element.

## Programmes and subjects

They are articles of TZ Portfolio. A site made with the quickstart has the categories, fields and layouts below already.

![The list of programmes, sorted by faculty](/img/astroid-templates/educab-programmes-list.jpg)

### 1. Create the categories

Go to **Components → TZ Portfolio → Categories** and create a category for each kind that you need: **Programmes**, **Graduate programmes** or **Subjects**. Choose **Programme** or **Subject** in **Group Field**, so that every article in the category gets the right fields. Both kinds of programmes use the group **Programme**.

### 2. Assign the article layouts

The template brings one TZ Portfolio layout for each kind: **Educab - Programme**, **Educab - Master's degree** and **Educab - Subject**.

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
You do not have to draw anything. A programme wears the silk of its faculty, a master's degree gets a rosette that is drawn from its name, and a subject becomes an exercise book in the colour of its group.
:::

### Fields of a programme

![The fields of a programme](/img/astroid-templates/educab-programme-fields.png)

| Field | What you enter |
| --- | --- |
| **Degree** | For example `BEng (Hons)`. |
| **Faculty** | Architecture, Arts and Letters, Economics, Engineering, Law, Medicine, Music or Science. It decides the colour. See [Add a faculty](#add-a-faculty). |
| **Level** | Undergraduate or Graduate. A programme with the level **Graduate** is shown as a master's degree, with a rosette. |
| **Length** | For example `4 years`. |
| **Credits** | A number. |
| **Language** | The language of teaching. |
| **Begins** | For example `September`. |
| **Places** | The places in a year, as a number. |
| **Fee** | A number without the sign: for a year, or for the whole programme if the level is Graduate. |
| **Entry** | What an applicant needs. |
| **Apply by** | The last day to apply. |
| **Curriculum** | One year or term on each line: `Year 1 \| Mechanics; Circuits; Workshop`. |
| **Afterwards** | Where the programme leads. |

![The page of a programme](/img/astroid-templates/educab-programme-page.jpg)

![The page of a master's degree](/img/astroid-templates/educab-masters-page.jpg)

### Fields of a subject

![The fields of a subject](/img/astroid-templates/educab-subject-fields.png)

| Field | What you enter |
| --- | --- |
| **Block** | A, B, C or D. Subjects in the same block meet at the same hour, so a pupil can take one of them. |
| **Group of subjects** | Letters, Sciences, Arts or Sport. It decides the colour of the exercise book. |
| **Hours a week** | A number. |
| **Teacher** | The name. |
| **Leads to** | For example `Medicine, pharmacy, materials`. |
| **You bring** | What a pupil needs for the lessons. |

:::caution
Do not rename the fields, because the style finds them by their titles. If your fields have other titles, open the layout under **TZ Portfolio → Layouts → Options** and enter them in **Fields With Other Titles**, one on each line: `degree = 12`, where `12` is the ID of your field.
:::

For more about fields, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 4. Set the options of the layouts

The page of a programme can have two buttons: one opens your contact form with the name of the programme filled in, the other one opens the page with the fees. The quickstart has both. After an installation of the template only, the links are empty and the buttons are not shown.

1. Go to **TZ Portfolio → Layouts**, open the layout and click the **Options** tab.
2. Enter your links. Replace the numbers with the **ID** of your own menu items.
3. Save the layout, and do the same in the other layouts that you use.

| Option | What to enter |
| --- | --- |
| **Link to Ask About It** | Your contact page, for example `index.php?Itemid=154`. |
| **Link to Fees** | Your page with the fees, for example `index.php?Itemid=130`. |
| **Link for the Timetable** | Where the button below the timetable leads. The chosen subjects go along to the form. |
| **Colours** | One faculty or group of subjects on each line: `Law \| #5a1f86`. |
| **Hours of the Day** | When the lessons begin, separated by `\|`. |
| **Week** | The timetable, see [The timetable of the subjects](#the-timetable-of-the-subjects). |
| **Currency Sign**, **Currency Code** | The sign that stands before the fee, and the three letters for search engines, for example `GBP`. |
| **Shortlist Button** | Shows the bookmark of the Shortlist add-on on cards and pages. |

![The options of the layout "Educab - Programme"](/img/astroid-templates/educab-layout-options.png)

### 5. Create the list pages

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. Select your category in **Choose a Category**.
3. Select the matching layout in **TZ Portfolio Layout**, for example **Educab - Subject**.
4. Leave **Astroid Layout** on the default.
5. On the **Basic Options** tab set **Show Filter** to **Hide**, set the **Article Limit** and choose the columns.
6. Enter the **Page Class** of the skin.

| List | Columns in the demo |
| --- | --- |
| Programmes | 1 on all screens |
| Master's degrees | 1 on phones, 2 on tablets, 3 on large screens |
| Subjects | 1 on phones, 2 or 3 on tablets, 6 on large screens |

With one column on all screens, programmes become an index that is sorted by faculty. From eight programmes on, it has a search field. With more columns they become cards.

![A list of subjects as a menu item](/img/astroid-templates/educab-menu-portfolio.png)

![The list of master's degrees](/img/astroid-templates/educab-masters-list.jpg)

The page of a single programme or subject needs no menu item. Visitors open it from the list.

### The timetable of the subjects

![Four subjects and the week they make](/img/astroid-templates/educab-timetable.jpg)

The list of subjects starts with a timetable. The visitor chooses one subject out of every block, and the week fills by itself. The button below it takes the week to your contact form, and a second button prints it.

You need subjects in two blocks or more. The week itself is an option of the layout **Educab - Subject**:

1. Go to **TZ Portfolio → Layouts**, open **Educab - Subject** and click the **Options** tab.
2. Enter the beginning of each lesson in **Hours of the Day**: `8.45 | 9.40 | 10.55 | 11.50 | 14.00`.
3. Enter one day on each line in **Week**. The letter of a block stands for the subject that the visitor chooses. Anything else stays as it is:

```text
Monday | Tutor group | A | B | C | D
Tuesday | B | C | A | D | Games
```

Leave **Week** empty if you do not want a timetable.

### Add a faculty

1. Go to **TZ Portfolio → Fields**, open **Faculty** and add its name.
2. Go to **TZ Portfolio → Layouts**, open **Educab - Programme** and enter its colour in **Colours**, for example `Theology | #6b4a2b`. Do the same in **Educab - Master's degree** if it has one.
3. If it should be on the first screen of the university, add it to the widget [Silk of the faculties](#silk-of-the-faculties).

## Other pages

| Page | How it is made |
| --- | --- |
| A day at school | Layout **Page: a day at school**: a [Steps](../widgets/utilities/steps.md) widget with the class `ed-long`. |
| Four houses | Layout **Page: four houses**: the ties and the house cup are [Raw HTML](../widgets/advanced/raw-html.md) widgets, the people a [Grid](../widgets/utilities/grid.md). |
| Clubs | Layout **Page: clubs**, see [Clubs](#clubs). |
| Admission | Layout **Page: admission**: Steps, an [Accordion](../widgets/utilities/accordion.md) and a [Form Builder](../widgets/utilities/formbuilder.md) widget. The form mails to `school@example.com`: change the **Recipient Email** to your own address. |
| Term dates | Layout **Page: term dates**, see [Term dates](#term-dates). |
| Your name on it | Layout **Page: diploma** with the widget [Engraved programmes](#engraved-programmes). |
| Since 1874 | Layout **Page: about**: a timeline (Pro), Raw HTML, [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md) and Grid. |
| Questions | Layout **Page: questions**: three Accordion widgets. |
| Elements | Layout **Page: elements**: use it as a style guide of your site. |
| People | A menu item of the type **TZ Portfolio → Addon - Team**. It needs the add-on **Team & Credits**. |
| My list | A menu item of the type **TZ Portfolio → Addon - Shortlist**. It shows what the visitor has marked. |
| News | A menu item of the type **Articles → Category Blog**. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Contact | Layout **Page: contact**, see [The contact form](#the-contact-form). |
| Log in | A menu item of the type **Users → Login Form**. |
| Page not found | The template shows its own page, a 404 made of silk. See [Error Page](../miscellaneous/error-page.md) to use your own text. |
| Offline page | Silk from edge to edge, and the days until you open. Set the date as described in [Offline Page](../miscellaneous/offline-page.md). The text is the **Offline Message** of Joomla. |

The widgets **Steps**, **Opening Hours** and **Schedule** of these pages come with Astroid Framework 4.0.3.

### Clubs

![The clubs of a week, with four of them chosen](/img/astroid-templates/educab-clubs.jpg)

The clubs are in the **Schedule** widget of Astroid.

1. Open the layout **Page: clubs** and edit the widget.
2. Add each club to **Sessions**, with its **Title**, **Day**, **Starts**, **Ends**, **Room**, **Track** and **Person**.
3. Enter the groups with their colours in **Tracks**, one on each line: `Making | #b8791a`.

Visitors mark their clubs with a star, look at their own plan and save it to their calendar.

### Term dates

![The school year on one page](/img/astroid-templates/educab-term-dates.jpg)

The calendar is a table in a **Raw HTML** widget, so you change the days in its code:

| Class of a day | What it means |
| --- | --- |
| `is-free` | A holiday, in green. |
| `is-mark` | A day with a name. The name is in `title`, for example `<td class="is-mark" title="First day">6</td>`. |
| `is-end` | A Saturday or a Sunday. |

The rows below the calendar say the same in words. Change both.

### The contact form

![The contact form with a calculation from the page with the fees](/img/astroid-templates/educab-contact-form.jpg)

The form is a [Form Builder](../widgets/utilities/formbuilder.md) widget in the layout **Page: contact**. Change its **Recipient Email** from `hello@example.com` to your own address. Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

What a visitor has chosen on another page is in the message already: the name of a programme, the subjects of a week, or the result of a calculator. This works because the message field has the option **Take over a Note** switched on. Keep it on when you change the form.

## Pages with Astroid Pro

:::info
This part needs [Astroid Pro](../astroid-pro/pro-features.md), a separate plugin. Without it these sections stay hidden, and everything else in Educab works the same.
:::

| Where | Widget | What to change |
| --- | --- | --- |
| **Page: which degree** | [Finder](../widgets/utilities/finder.md) | The questions and, as results, your programmes. |
| **Page: fees**, **Page: funding** | [Estimator](../widgets/utilities/estimator.md) | The questions, the formula and the link of the button. Keep the class `ed-calc`: it takes the choices and the result to the [contact form](#the-contact-form). |
| **Page: open days** | [Countdown](../widgets/utilities/countdown.md) and [Events](../widgets/utilities/events.md) | The dates. |
| **Page: dates and deadlines**, **Home: Graduate school** | Events | The dates. Each of them can be saved to a calendar. |
| **Page: the campus** | [Hotspot](../widgets/media/hotspot.md) | Your own plan as the image, and the places on it. The class is `ed-read`. |
| **Home: University** | Hotspot and Countdown | The picture with its points, and the date of the open day. |
| **Page: about** | [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The years. The class is `ed-years`. |
| **Page: elements** | [Pricing Table](../widgets/utilities/pricing-table.md) | Examples that you can copy. |

You enter the classes in the **Custom Class** field of the widget.

![Five questions that end in a programme](/img/astroid-templates/educab-which-degree.jpg)

![What a year costs](/img/astroid-templates/educab-fees.jpg)

![The next open day and the dates by month](/img/astroid-templates/educab-open-days.jpg)

![The plan of the campus with a place that is open](/img/astroid-templates/educab-campus.jpg)

:::note
The fees, discounts and monthly amounts of the demo come from simple formulas. Enter your own figures, and say on your site that the result is not an offer.
:::

## Educab widgets

To add a widget, click **Add Element** in a column of the Layout Builder and open **Educab**.

For a link to a page of your own site, enter `index.php?Itemid=123`, where `123` is the **ID** of its menu item. For another site, enter the full address.

Each widget has room for two buttons, with a text and a link for each.

### Silk of the faculties

![The settings of the Silk of the faculties widget](/img/astroid-templates/educab-widget-silk.png)

A first screen of moving silk. The visitor chooses a faculty, and the cloth takes its colour.

| Setting | What it does |
| --- | --- |
| **Colour at the beginning** | The colour until a faculty is chosen. |
| **The page takes the colour too** | Buttons, links and the other pages in this skin follow the faculty, until the browser is closed. |
| **The silk moves** | It always stands still for visitors who have switched off animations. |
| **Title**, **Tag of the title**, **Text** | |
| **Line above the ribbons** | For example `Choose a faculty`. |
| **Faculties** | Up to ten. Each has a **Name**, a **Colour of the silk**, a **Line**, and a link with its text. |

To open the list of programmes at one faculty, add its name to the link, in lower case and with hyphens: `index.php?Itemid=128#arts-and-letters`.

### Shield of the school

![The settings of the Shield of the school widget](/img/astroid-templates/educab-widget-shield.png)

A coat of arms with four pictures. The visitor presses a quarter and it opens.

| Setting | What it does |
| --- | --- |
| **Motto on the ribbon** | Leave it empty for a shield without a ribbon. |
| **Open at the beginning** | One of the quarters, or none. |
| **Title**, **Tag of the title**, **Text** | |
| **Quarters** | Four, from the top left to the bottom right. Each has a **Name**, a **Picture**, a **Text** and a link. **Middle of the picture** says which part stays in view, for example `30% 50%`. |

### Engraved programmes

![The settings of the Engraved programmes widget](/img/astroid-templates/educab-widget-rosette.png)

Line work like on a banknote. Every name draws its own rosette and keeps it.

| Layout | What it shows |
| --- | --- |
| **First screen with a list of programmes** | A large rosette that changes with the programme the visitor points at. |
| **A diploma to write a name on** | The visitor chooses a programme, writes a name and prints the page. |

| Setting | What it does |
| --- | --- |
| **First ink**, **Second ink** | The two colours of the lines. Leave them empty for the colours of the skin. |
| **The rosette turns** | It always stands still for visitors who have switched off animations. |
| **Title**, **Tag of the title**, **Text** | |
| **Programmes** | Each has a **Name**, a **Degree**, a **Line** and a **Link**. |
| **Name of the school**, **Place** | Diploma only. |
| **Signed by** | Diploma only. One person on each line: `Name \| Office`. |

![A diploma with the name of a visitor](/img/astroid-templates/educab-diploma.jpg)

:::note
The diploma carries the word *Specimen*. It is for trying on and is not a document.
:::

## Header, footer and template options

| Part | Where you change it |
| --- | --- |
| Header and footer of all pages | The [Sub Layouts](../layout-builder/sub-layouts.md) **Educab header** and **Educab footer**, under **Template Options → Layout → Sub Layouts**. |
| Logo and favicon | [Logo Options](../header/logo-options.md) and [Favicon](../basic-settings/favicon.md). |
| Menu | See [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md) and [Off Canvas Menu](../header/off-canvas-menu.md). |
| Icons and the button next to the menu | A **Custom** module in the position `header-tools`. |
| The ribbons of the three schools in the footer | A Raw HTML widget in **Educab footer**. |
| Sign-up form in the footer | The [Form Builder](../widgets/utilities/formbuilder.md) widget in **Educab footer**. It mails to `newsletter@example.com`: change the **Recipient Email** to your own address. |
| Links in the footer | **Menu** modules in the positions `footer-1` to `footer-4`, and a **Custom** module with the legal line in the position `footer`. |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). |
| Fonts | [Typography](../styling/typography.md). The display fonts of the skins come with the template. |
| Social links | [Social Profile](../miscellaneous/social-profile.md). |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md). |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md). |

## Good to know

- Open days, visits and applications are a request, not a booking. They go into a form and you answer them. The template has no accounts for applicants and no payment.
- **My list** and the plan of the clubs are kept in the browser of the visitor.
- All animation stops for visitors who ask their device for less motion.
- The forms of the quickstart use addresses at `example.com`. Replace them with your own.
- The free version of TZ Portfolio holds a limited number of articles. The demo uses 32. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
