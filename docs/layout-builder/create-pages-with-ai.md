---
sidebar_position: 8
---

# Create pages with AI (Beta)

In **Astroid 5** you can describe a page in your own words and let an AI build it in the [Front-end Builder](./front-end-builder.md). The AI does not write code. It arranges the widgets that are turned on on your site and fills them with text, and the result is a draft: nothing changes on your site until you save.

This feature is a **Beta**. The pages it makes are a starting point that you check and finish yourself.

<!-- TODO: screenshot of the "Create a page with AI" dialog with the outline of a page -->

## What you need

- Astroid 5 with the Astroid component. See [The Astroid component](./astroid-component.md).
- An API key of an AI provider. Astroid 5 works with **Claude (Anthropic)**. You create the key in your own account at the provider, and you pay the provider for what you use. TemPlaza does not charge for this feature and does not see your key.
- The permission **Use AI (Beta)** for the users who may use it.

## Turn it on

1. Go to **Components → Astroid** and open **Options**.
2. Open the tab **AI (Beta)**.
3. Set **Create pages with AI** to **Yes**.
4. Choose the **AI provider**.
5. Paste your key into **API key**. The key is shown as dots, and it is only used on your server for the requests to the provider.
6. Leave **Model** and **Effort** as they are, or change them (see the table below).
7. Open the tab **Permissions** and allow **Use AI (Beta)** for the user groups that may create pages with AI.
8. Click **Save & Close**.

| Option | What it does |
| --- | --- |
| **Create pages with AI** | Shows **New with AI** in the lists of layouts and **Create with AI** in the Front-end Builder, for the users who have the permission. |
| **AI provider** | The service that writes the pages. |
| **API key** | The key of your account at the provider. |
| **Model** | The model of the provider, by its ID. The default is `claude-opus-5-5`. A smaller model is cheaper and faster, and makes simpler pages. |
| **Effort** | How much the model thinks before it answers: **Low**, **Medium** (default) or **High**. Low is faster and cheaper. High takes longer and may be cut off by the time limit of your server. |

## Create a page

You can start in two places:

- In **Components → Astroid → Page Layouts**, click **New with AI**. Astroid creates a new layout and opens it in the Front-end Builder.
- In the Front-end Builder of a layout you already have, click **Create with AI**.

Then:

1. Under **Describe the page you want**, type what the page is for and what it should contain. For example: *a landing page for a yoga studio, with the classes, the teachers, the prices and a contact form*. The buttons after **Start from:** (Company, Product, Portfolio, Contact) fill in an example that you can change.
2. Choose the **Language of the page**.
3. Click **Suggest an outline**. The AI answers with the page section by section.
4. Check the outline. You can change the name of a section and what it says, reorder the sections, remove one or click **Add a section**.
5. Click **Generate page**. The sections are built one after the other and appear in the page as they are ready. **Stop** ends the run and keeps the sections that are already there.
6. Edit the page like any other layout, then click **Save**.

If a section cannot be built, you see why and you can click **Try again** for that section.

The whole run is one step for **Undo**: one click takes all the new sections out again.

## What to check after the AI has finished

- **Texts.** The AI invents them from your description. Check names, prices, addresses and every claim about your business.
- **Images.** Image fields get the sample images of Astroid. Replace them with your own.
- **Forms.** A contact form made by the AI has its fields, but check the Email Settings of the [Form Builder](../widgets/utilities/formbuilder.md) widget, above all the **Recipient Email**.
- **Links and buttons.** Point them to your real pages.

## Time and cost

The AI builds one section per request, so a longer page takes longer and costs more. As a guide, a page of six sections with Claude Opus 5.5 at effort Medium took about one minute and cost about 0.20 USD in our test in December 2026. Your numbers depend on the model, the effort, the number of widgets on your site and the prices of the provider.

## What is sent to the provider

Astroid sends the description you type, the language of the page and the list of the widgets of your site with their fields. It does not send the content of your site, user data or settings. Tell your editors not to type personal or confidential data into the description.

## Free or Pro

Creating a page with AI is part of the free Astroid Framework. When Astroid Pro is installed, the AI can also use the Pro widgets.
