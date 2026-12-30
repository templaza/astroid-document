---
sidebar_position: 4
---

# Fashion

**Fashion** is a template for fashion designers, fashion shows and denim brands on **Joomla 6**, built on **Astroid Framework 4**. The coats, looks, models and jeans are kept in **TZ Portfolio 5**. The template has three home pages for three kinds of house: a coat atelier, a runway show and a denim brand.

![The home pages of Fashion and six of its pages](/img/astroid-templates/fashion-overview.jpg)

This page shows you how to install Fashion and how to build the pages of the demo. Features that belong to Astroid itself are not explained again here: you find a link to their own page instead.

## What you need

| Software | Version | What Fashion uses it for |
| --- | --- | --- |
| Joomla | 6 | |
| [Astroid Framework](../getting-started/installation.md) | 4.0.0 or newer | The template does not run without it. |
| [TZ Portfolio](https://docs.tzportfolio.com/getting-started/installation) | 5.1.2 or newer | Coats, looks, models and jeans. |
| Add-ons for TZ Portfolio | | **Number** for the fields with a number. **Team & Credits** for the page with the people. **Shortlist** for the hearts and the page *My list*. **Accordion** and **Testimonials** for the text of an article. |
| TZ Portfolio for page builders | 1.0.0 or newer | The **Projects** widget, which shows coats, models and jeans on the home pages. |
| [Astroid Pro](../astroid-pro/pro-features.md) | 1.3.3 or newer | Optional. See [Pages with Astroid Pro](#pages-with-astroid-pro). |

Fashion 1.0.0 was tested with Joomla 6.2.2, Astroid 4.0.2, Astroid Pro 1.3.3, TZ Portfolio 5.1.2 and PHP 8.3. For the server, see the [Technical Requirements](../getting-started/technical-requirements.md) of Astroid.

## Install Fashion

Fashion comes in two packages:

| Package | Use it for |
| --- | --- |
| `tz_fashion_quickstart_v….zip` | A new site that looks like the demo. It holds Joomla, all the extensions and the demo content. |
| `tz_fashion_v….zip` | A Joomla 6 site that you already have. |

### Quickstart: a new site like the demo

1. Unzip the quickstart package into an empty folder on your server. A subfolder such as `yoursite.com/fashion` works too.
2. Open that address in your browser and fill in the Joomla installer. Your account becomes the administrator and the owner of the demo content.
3. Remove the `installation` folder when Joomla asks for it.
4. Go to **System → Global Configuration → Server** and set your **Website Time Zone**. The countdown and the running order follow it.

All the pages, layouts, fields and menu items of this guide are now on your site. Replace the demo content with your own.

:::info
The quickstart includes Astroid Pro. Add your own license key as described in [Using the License Key](../astroid-pro/using-the-license-key.md).
:::

### Template only: an existing Joomla 6 site

1. Go to **System → Install → Extensions** and upload the template package. Astroid Framework and TZ Portfolio are downloaded and installed with it when they are missing or too old. Extensions that are new enough are not touched.
2. Open **Components → TZ Portfolio** once and follow its steps to finish the setup.
3. Go to **TZ Portfolio → Addons**, click **Install / Update** and install the add-ons from the table above. See the [Add-on Library](https://docs.tzportfolio.com/add-ons/addon-library) of TZ Portfolio.
4. Upload the template package once more. Now that TZ Portfolio is set up, the installer adds the field groups **Coat**, **Look**, **Model** and **Jeans** with their fields, and four article layouts. It only adds what is missing and changes nothing that is there.
5. Install **TZ Portfolio for page builders** and, if you have it, Astroid Pro. Sections that need them stay hidden until they are installed.
6. Go to **System → Site Template Styles** and make **Fashion** the default style.
7. Create your content and your pages as described below.

:::note
If TZ Portfolio was already set up before step 1, the fields and layouts are added at once and you can skip step 4.
:::

:::note
On an existing site, open each widget that you use and choose your own category and links, because those belong to your site. See [Change what is on a page](#change-what-is-on-a-page).
:::

## How a page is made

In Fashion a page is a Joomla menu item with two settings:

- **Astroid Layout**, on the **Details** tab. It picks one of the layouts of the template. This is the Astroid feature [Multi-Layouts](../layout-builder/multi-layouts.md).
- **Page Class**, on the **Page Display** tab. It picks the skin: the colours and the display font of the page.

![A menu item with the Astroid Layout "Page: order a coat"](/img/astroid-templates/fashion-menu-astroid-layout.png)

### Create a page

1. Go to **Menus → Main Menu** and click **New**.
2. Choose the **Menu Item Type**. For most pages this is **Articles → Single Article**: the title and the text of the article become the head of the page.
3. Choose the layout in **Astroid Layout**.
4. Open the **Page Display** tab and enter the **Page Class** from the table below. Type a space before the class, for example ` skin-show`.
5. Save the menu item.

![The Page Class of a menu item](/img/astroid-templates/fashion-menu-page-class.png)

### Layouts of the template

| Astroid Layout | Page Class | What it is |
| --- | --- | --- |
| **Home: Atelier** | ` skin-atelier` | A coat that comes together while the visitor scrolls. |
| **Home: Show** | ` skin-show` | A runway where the visitor is the photographer. |
| **Home: Denim** | ` skin-denim fa-home` | Raw denim that fades where the visitor rubs it. |
| **Page: order a coat** | ` skin-atelier` | The visitor puts a coat together and sees its price. |
| **Page: draft a pattern** | ` skin-atelier` | A skirt pattern from three measurements. |
| **Page: fittings and evenings** (Pro) | ` skin-atelier` | Dates by month. |
| **Page: the running order** | ` skin-show` | All looks of the show with their times. |
| **Page: tickets** (Pro) | ` skin-show` | Three tickets. |
| **Page: find your fit** (Pro) | ` skin-denim` | Five questions lead to a cut. |
| **Page: a thousand days** | ` skin-denim` | One pair of jeans on a slider, from new to worn. |
| **Page: what a repair costs** (Pro) | ` skin-denim` | A calculator for repairs. |
| **Page: sizes** | ` skin-denim` | How to measure, and a table of sizes. |
| **Page: about** | none | The story, the people and the history. |
| **Page: shops** | none | Address and opening hours of each shop. |
| **Page: read the label** (Pro) | none | A care label with signs to press. |
| **Page: questions** | none | Questions and answers in groups. |
| **Page: contact** | none | The contact form with the three houses. |
| **Page: elements** | none | Every building block on one page. |
| **Fashion page** | none, or a skin | Every other page: header, content, footer. |

**Fashion page** is the default layout. A menu item without an Astroid Layout uses it. The lists of coats, looks, models and jeans, the journal and the login page are made this way.

Layouts marked with *Pro* have a section that needs [Astroid Pro](#pages-with-astroid-pro).

### Skins

| Page Class | Look |
| --- | --- |
| none, or ` skin-atelier` | The coat house, with a narrow serif display font. |
| ` skin-show` | The show, in turquoise and red with a heavy italic display font. |
| ` skin-denim` | The denim brand, in indigo with a wide, heavy display font. |

A skin works on every menu item, also on a list of TZ Portfolio. Each skin has a light and a dark side, which the visitor switches in the header.

### Change what is on a page

1. Go to **System → Site Template Styles**, open **Fashion** and click **Template Options**.
2. Open **Layout**. You see the list of layouts.
3. Click the title of a layout to open it in the [Layout Builder](../layout-builder/layout-builder.md).
4. Click the **Edit** button of a widget, change its settings and click **Save changes**.
5. Click **Save**.

![The layouts of Fashion in Template Options](/img/astroid-templates/fashion-layouts.png)

Fashion adds three widgets of its own to the Layout Builder: **Pattern**, **Runway** and **Denim**. You find them under **Fashion** when you add an element. Their settings are listed in [Fashion widgets](#fashion-widgets).

![The Fashion widgets in the "Select an Element" dialog](/img/astroid-templates/fashion-add-element.png)

:::tip
An update of Fashion does not replace the layouts of your site. To keep a copy of a layout anyway, use **Export**, see [Import/Export Layout](../layout-builder/multi-layouts.md#16-importexport-layout).
:::

## Home pages

The three home layouts have no component area, so the content of the menu item is not shown. The widgets of the layout make the whole page.

1. Create a menu item of the type **Articles → Featured Articles**. A **Single Article** works too.
2. Choose **Home: Atelier**, **Home: Show** or **Home: Denim** in **Astroid Layout**.
3. Enter the **Page Class** of the layout.
4. To make it the first page of the site, set **Default Page** to **Yes**.

You do not need all three. Delete the menu items of the houses that you do not use.

### Home: Atelier

| Section | Widgets | What to change |
| --- | --- | --- |
| The making of a coat | [Pattern](#pattern) | The four steps and their sentences. |
| The coats | [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), Projects | The category of your coats. |
| Forty-one hours | [Raw HTML](../widgets/advanced/raw-html.md) | How the hours of a coat are spent. |
| The workshop | Raw HTML, Heading, Text, [Button](../widgets/utilities/button.md) | Photo, address and opening hours. |
| What people say | Heading, Text, Raw HTML | The quotes. |
| Draft a pattern | Raw HTML | The link to the page with the pattern. |

### Home: Show

| Section | Widgets | What to change |
| --- | --- | --- |
| The pit | [Runway](#runway) | The name of the show and the category of your looks. |
| The line | [Runway](#runway) | The same category. |
| Countdown | Heading, [Countdown](../widgets/utilities/countdown.md) (Pro) | The date of the show. |
| The designers | Heading, Raw HTML | Names and texts. |
| The evening | Heading, Text, Raw HTML, Button | Place, times and photo. |
| The models | Heading, Text, Projects | The category of your models. |

### Home: Denim

| Section | Widgets | What to change |
| --- | --- | --- |
| Denim to rub | [Denim](#denim) | The word that is sewn into the cloth. |
| The jeans | Heading, Text, Projects | The category of your jeans. |
| The gusset | Raw HTML, Heading, Text | A detail that you are proud of. |
| A thousand days | [Denim](#denim) | The days and their pictures. |
| What people say | [Testimonials](../widgets/utilities/testimonials.md) | The quotes. |
| Repairs | Raw HTML | The link to the page with the repairs. |

The **Projects** widget belongs to the plugin **TZ Portfolio for page builders**. You find it under **TZ Portfolio** when you add an element.

## Coats, looks, models and jeans

They are articles of TZ Portfolio. A site made with the quickstart has the categories, fields and layouts below already.

![A list of coats made with TZ Portfolio](/img/astroid-templates/fashion-coats.jpg)

### 1. Create the categories

Go to **Components → TZ Portfolio → Categories** and create a category for each kind that you need: **Coats**, **Looks**, **Models** or **Jeans**. Choose the matching group in **Group Field**, so that every article in the category gets the right fields.

### 2. Assign the article layouts

The template brings one TZ Portfolio layout for each kind: **Fashion - Coat**, **Fashion - Look**, **Fashion - Model card** and **Fashion - Jeans**.

1. Go to **TZ Portfolio → Layouts** and open the layout.
2. Open the tab **Categories Assignment** and tick your category.
3. Save the layout.

### 3. Add an article

1. Go to **TZ Portfolio → Articles** and click **New**.
2. Enter the name as the **Title** and write the text.
3. Choose the **Main Category**, the **Group Field** and **Image** as the **Media Type**.
4. Add the picture on the **Image** tab.
5. Fill in the fields on the **Fields** tab.
6. Save the article.

:::tip
Use a WebP or PNG picture with a transparent background. The cloth, the large number or the runway then shows behind the coat or the person.
:::

![The fields of a coat](/img/astroid-templates/fashion-coat-fields.png)

### Fields of a coat

| Field | What you enter |
| --- | --- |
| **Swatch** | The cloth behind the picture: Heron, Jay, Thrush, Rook, Owl, Robin, Starling, Sandpiper or Magpie. |
| **Cloth** | The cloth in words, for example `Soft twill, blue`. |
| **Weight** | In g/m². |
| **Hours of work** | A number. |
| **Buttons** | For example `Two, and a belt`. |
| **Lining** | Rust, Bone, Moss, Violet or Bark. |
| **Price** | In euros, without the sign. |

The button **Order one in this cloth** on the page of a coat opens the page *Order a coat* with this cloth chosen.

![The page of a coat](/img/astroid-templates/fashion-coat-page.jpg)

### Fields of a look

| Field | What you enter |
| --- | --- |
| **Look number** | The place in the show. The looks are sorted by it. |
| **Designer** | The name of the designer. |
| **Worn by** | The name of the model, written exactly like the title of the model's article. The look and the model then link to each other. |
| **Comes out at** | The time in hours, minutes and seconds, for example `19:33:30`. |
| **Fabric** | A few words. |
| **Picture shows** | **The whole look** or **Half of it**. |

![The fields of a look](/img/astroid-templates/fashion-look-fields.png)

You enter a look once. It then appears on the runway of **Home: Show**, in the line of people below it and in the running order.

### Fields of a model

| Field | What you enter |
| --- | --- |
| **Height** | In centimetres. |
| **Shoe size** | A number. |
| **Lives in** | A city. |
| **Walk** | A few words about how the model walks. |
| **First show** | A year. |

### Fields of a pair of jeans

| Field | What you enter |
| --- | --- |
| **Cut** | Straight, Tapered, Wide, Flared, Slim, Barrel or Jacket. |
| **Waist** | Low, Middle or High. |
| **Denim** | The weight in oz. |
| **Colour** | A few words. |
| **Sizes** | A range such as `28 to 40` or `XS to XXL`, or a list with commas. |
| **Price** | In euros, without the sign. |

:::caution
Do not rename the fields. The template tells the four kinds apart by them: an article with a **Swatch** is a coat, with a **Look number** a look, with a **Height** a model and with a **Cut** a pair of jeans. If you create a field by hand, write its title exactly as in the tables.
:::

For more about fields, see [Fields](https://docs.tzportfolio.com/custom-fields/fields) in the TZ Portfolio documentation.

### 4. Create the list pages

1. Create a menu item of the type **TZ Portfolio → Portfolio**.
2. Select your category in **Choose a Category**.
3. Leave **Astroid Layout** on the default.
4. On the **Basic Options** tab set **Show Filter** to **Hide**, set the **Article Limit** and choose the **Columns**. The demo shows 1 column on phones, 2 on tablets and 4 on large screens.
5. Enter the **Page Class** of the skin.

![A list of coats as a menu item](/img/astroid-templates/fashion-menu-portfolio.png)

The page of a single coat or look needs no menu item. Visitors open it from the list.

## Order a coat, draft a pattern

These two layouts have no component area. The title and the text of the page are in the [Pattern](#pattern) widget, so edit them there and not in the article.

### Order a coat

![A coat with its cloth, lining, collar and buttons, and the price](/img/astroid-templates/fashion-order-a-coat.jpg)

1. Create a **Single Article** menu item with the layout **Page: order a coat**.
2. Open the layout in Template Options and edit the **Pattern** widget. Enter your own cloths, options and prices.
3. Enter your contact page as the **Link** of the button. See [Links to the contact form](#links-to-the-contact-form).

The visitor chooses the cloth, the lining, the length, the collar, the buttons and the belt. The button opens your contact form with these choices and the price in the message. Nothing is ordered or paid until you answer.

### Draft a pattern

![A skirt pattern from three measurements](/img/astroid-templates/fashion-draft-a-pattern.jpg)

1. Create a **Single Article** menu item with the layout **Page: draft a pattern**.
2. Edit the **Pattern** widget: the texts, the unit at the start and the measurements that are filled in at the start.

The visitor enters waist, hip and length and downloads the pattern as a PDF. The measurements stay in the browser.

:::note
Tell your visitors to print the PDF at 100 % and to measure the test square of 5 cm before they cut. The lines are the seams, without seam allowance.
:::

## Pages of the show

The page *Running order* reads the looks from TZ Portfolio. Create a **Single Article** menu item with the layout **Page: the running order** and the **Page Class** ` skin-show`, then choose the category of your looks in the [Runway](#runway) widget.

![The running order of the show](/img/astroid-templates/fashion-running-order.jpg)

The page *The looks* is a [list page](#4-create-the-list-pages) with the category **Looks**, the page *Models* is one with the category **Models**.

## Other pages

| Page | How it is made |
| --- | --- |
| A thousand days | Layout **Page: a thousand days** with the [Denim](#denim) widget. |
| Sizes | Layout **Page: sizes**. How to measure, the size picker and the table are in [Raw HTML](../widgets/advanced/raw-html.md) widgets. |
| About | Layout **Page: about**: Raw HTML, [Heading](../widgets/typography/heading.md), [Text](../widgets/typography/text.md), [Grid](../widgets/utilities/grid.md) and a timeline (Pro). |
| Shops | Layout **Page: shops**: one section for each shop. |
| Questions | Layout **Page: questions**: three [Accordion](../widgets/utilities/accordion.md) widgets. |
| Elements | Layout **Page: elements**: use it as a style guide of your site. |
| People | A menu item of the type **TZ Portfolio → Addon - Team**. It needs the add-on **Team & Credits**. |
| My list | A menu item of the type **TZ Portfolio → Addon - Shortlist**. It shows what the visitor has marked with a heart. |
| Journal | A menu item of the type **Articles → Category Blog**. See [Blog Options](../menu-settings/blog-options.md) and [Article Listing Options](../article-blog/article-listing-options.md). |
| Contact | A menu item of the type **Contacts → Single Contact** with the layout **Page: contact**. |
| Log in | A menu item of the type **Users → Login Form**. |
| Page not found | The template shows its own page. See [Error Page](../miscellaneous/error-page.md) to use your own text. |
| Offline page | An empty hanger and the days until you open. Set the date as described in [Offline Page](../miscellaneous/offline-page.md). |

![One pair of jeans over a thousand days](/img/astroid-templates/fashion-a-thousand-days.jpg)

### Links to the contact form

Many buttons of the demo open the contact form with a message that is filled in already. You can do this with any button:

1. Find the **ID** of the menu item of your contact page in the last column of the list under **Menus**.
2. Enter this link in the button, with your own ID and text. A semicolon separates the parts of the message:

```text
index.php?Itemid=141&order=Ticket; Standing; €25
```

The form is shown when **Contact Form** is set to **Show** for the contact or for its menu item. Joomla only sends mail after you have set it up in **System → Global Configuration → Server**.

## Pages with Astroid Pro

:::info
This part needs [Astroid Pro](../astroid-pro/pro-features.md), a separate plugin. Without it these sections stay hidden, and everything else in Fashion works the same.
:::

| Where | Widget | What to change |
| --- | --- | --- |
| **Home: Show** | [Countdown](../widgets/utilities/countdown.md) | The date of the show. |
| **Page: fittings and evenings** | [Events](../widgets/utilities/events.md) | The dates. Each one links to the [contact form](#links-to-the-contact-form) with its name and date. |
| **Page: tickets** | [Pricing Table](../widgets/utilities/pricing-table.md) | One widget for each ticket, with the class `fa-ticket`. |
| **Page: find your fit** | [Finder](../widgets/utilities/finder.md) | The questions and, as results, your cuts. |
| **Page: what a repair costs** | [Estimator](../widgets/utilities/estimator.md) | The repairs and their prices. Keep the class `fa-calc`: it takes the choices and the total to the contact form. |
| **Page: read the label** | [Hotspot](../widgets/media/hotspot.md) | The signs of the label and their explanations. The class is `fa-carelabel`. |
| **Page: about** | [Horizontal Timeline](../widgets/utilities/horizontal-timeline.md) | The years. |

You enter the classes in the **Custom Class** field of the widget.

![Fittings and evenings, by month](/img/astroid-templates/fashion-fittings.jpg)

![What a repair costs](/img/astroid-templates/fashion-repairs.jpg)

## Fashion widgets

To add a widget, click **Add Element** in a column of the Layout Builder and open **Fashion**.

For a link to a page of your own site, enter `index.php?Itemid=123`, where `123` is the **ID** of its menu item. For another site, enter the full address.

### Pattern

A coat or a skirt pattern, in three layouts.

![The settings of the Pattern widget](/img/astroid-templates/fashion-widget-pattern.png)

| Layout | What it shows |
| --- | --- |
| **The making of a coat, by scrolling** | The pieces of a coat that come together while the visitor scrolls. |
| **A coat to put together** | The coat with cloth, lining, length, collar, buttons and belt to choose, and its price. |
| **A pattern from your own measurements** | A skirt pattern with a PDF to download. |

**Title**, **Tag of the title**, **Text**, **Text of the button** and **Link** are the same in each layout. The other settings depend on the layout:

| Setting | What it does |
| --- | --- |
| **What happens** | Four steps, one on each line: `Word \| Sentence`. |
| **When the coat is done** | The text at the end of the scroll. |
| **Cloths** | One cloth on each line: `Name \| file \| price extra \| words`. The file is one of `heron`, `jay`, `thrush`, `rook`, `owl`, `robin`, `starling`, `magpie` or `sandpiper`, or the path of your own seamless picture. |
| **Price of the coat** | The price before the extras. |
| **Linings** | One lining on each line: `Name \| value`. The values are `rust`, `bone`, `moss`, `violet` and `bark`. |
| **Lengths**, **Collars**, **Buttons in a row**, **Buttons** | One option on each line: `Name \| value \| price extra`. Change the names and the prices, and keep the values: `short`, `knee`, `long` for the length, `notch`, `wide`, `stand` for the collar, `single`, `double` for the rows and `horn`, `pearl`, `brass`, `black` for the buttons. |
| **Price of the belt** | Added when the visitor chooses the belt. |
| **Unit at the start** | The unit that the pattern opens with. |
| **Waist**, **Hip**, **Length** | The measurements at the start, in centimetres. |

### Runway

The looks of a show, in three layouts.

![The settings of the Runway widget](/img/astroid-templates/fashion-widget-runway.png)

| Layout | What it shows |
| --- | --- |
| **The visitor is the photographer** | Looks walk down the runway and the visitor takes photographs of them. The film ends as a contact sheet. |
| **All looks in a line** | Everybody in the order of the show. |
| **The running order** | Each look with its time, designer and model. |

| Setting | What it does |
| --- | --- |
| **TZ Portfolio category** | The category with the looks. Categories below it are included. |
| **How many looks, 0 for all** | |
| **Title**, **Tag of the title**, **Text** | |
| **Photographs on the film** | From 4 to 24. |
| Two buttons | A text and a link for each. |

The widget shows nothing until there is an article with a **Look number**. The photographs stay in the browser of the visitor.

![The contact sheet with the photographs of the visitor](/img/astroid-templates/fashion-contact-sheet.jpg)

### Denim

| Layout | What it shows |
| --- | --- |
| **Denim to rub** | Raw denim that fades where the visitor rubs it, with a word sewn into it. |
| **One pair through the years** | One pair of jeans on a slider. |

| Setting | What it does |
| --- | --- |
| **Title** | In **Denim to rub** this is the word that is sewn into the cloth. Keep it short. |
| **Tag of the title**, **Text** | |
| **Days** | One picture on each line: `Day \| path of the picture \| A few words`. |
| Two buttons | A text and a link for each. |

## Header, footer and template options

| Part | Where you change it |
| --- | --- |
| Header and footer of all pages | The [Sub Layouts](../layout-builder/sub-layouts.md) **Fashion header** and **Fashion footer**, under **Template Options → Layout → Sub Layouts**. |
| Logo and favicon | [Logo Options](../header/logo-options.md) and [Favicon](../basic-settings/favicon.md). |
| Menu | See [Header Modes](../header/header-modes.md), [Sticky Header](../header/sticky-header.md), [Megamenu](../menu-settings/megamenu.md) and [Off Canvas Menu](../header/off-canvas-menu.md). |
| Icons next to the menu | A **Custom** module in the position `header-tools`. |
| Sign-up form in the footer | The [Form Builder](../widgets/utilities/formbuilder.md) widget in **Fashion footer**. It mails to `newsletter@example.com`: change the **Recipient Email** to your own address. |
| The three houses in the footer | A Raw HTML widget in **Fashion footer**. |
| Links in the footer | **Menu** modules in the positions `footer-1` to `footer-4`, and a **Custom** module with the legal line in the position `footer`. |
| Light and dark mode | [Color Mode](../basic-settings/color-mode.md). |
| Fonts | [Typography](../styling/typography.md). The display fonts of the skins come with the template. |
| Social links | [Social Profile](../miscellaneous/social-profile.md). |
| Cookie notice | [Cookie Consent](../miscellaneous/cookie-consent.md). |
| Your own CSS | [Custom CSS](../custom-code/custom-css.md). |

## Good to know

- Coats, tickets, fittings and repairs are a request, not a shop. The choice goes into the contact form and you answer it. The template has no cart, no payment and no booking engine.
- **My list**, the photographs of the runway and the rubbed denim are kept in the browser of the visitor.
- All animation stops for visitors who ask their device for less motion.
- The contact and the forms of the quickstart use addresses at `example.com`. Replace them with your own.
- The free version of TZ Portfolio holds a limited number of articles. The demo uses 39. See [tzportfolio.com](https://tzportfolio.com/pricing.html) for the plans.
