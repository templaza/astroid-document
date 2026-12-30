---
sidebar_position: 4
---

# Dynamic Content

## Requirement

Dynamic Content is a premium feature that requires the Astroid Pro Package. So if you're interested in grabbing this feature to build your website content, let's [upgrade Astroid](https://astroidframe.work/pricing) to enjoy!

After installing the Astroid Pro Package, please go to Manage > Plugins > Search for the plugin and make sure it's enabled. 

![enable-astroid-pro.png](/img/astroid-pro/enable-astroid-pro.png)

## Dynamic Content Settings

Please go to Site Template styles > Edit a template style > Layout > Edit a widget > Advanced Tab. You can see **Dynamic Content Settings** there.

There are 3 main content sources available: Articles, Categories, and Users. 

![dynamic-content-tab.png](/img/dynamic-content/dynamic-content-tab.png)

* Source: Choose a content source.
* Filter by categories: Choose categories to filter the content.
* Start: Set the starting point.
* Quantity: Limit the number of articles displayed.
* Order By: Choose an order option.
* Direction: Choose descending or Ascending.

:::note[Article access]
Available since Astroid 4.0.2. Dynamic Content shows an article only to visitors who can also access the category of that article, like in Joomla. If a visitor has no access to the category, the articles of that category are not shown to this visitor.
:::

## Joomla custom fields (Astroid 5 only)

:::warning[Astroid 5 only]
Custom fields work only with **Astroid 5** or newer. In Astroid 4 the lists hold only the standard fields of articles, categories and users.
:::

The custom fields of Joomla are in the lists too: the fields of articles, of categories and of users. You can show them in a widget and use them in conditions. Only fields that the visitor is allowed to see are shown.

## Adding Conditions

![add-conditions.png](/img/dynamic-content/add-conditions.png)

You can add one or more conditions to filter the content in your personalized way.

* Fields: There are different fields available for each content source (Articles, Categories, and Users) you chosen above. Select one and input the detailed conditions.
* Condition: Choose a condition in the drop-down list.
* Value: Set the value of the condition. 

:::tip[For example]
If you select the Articles source, then you would like to filter articles having more than 70 hits. You can choose the field: "Articles - Hits", condition: "Greater Than", and Value: 70.
:::

You can add one or more conditions by clicking on the the button "Add condition".
From the first condition, you can choose the condition AND or OR

* The "AND" will only work when the both conditions are true and will short circuit if the first operand is false.
* The "OR" will return true when one or both of the two conditions is true, and will short circuit if the first item is true.

![and-or-condition.png](/img/dynamic-content/and-or-condition.png)

After choosing the content source and adding the conditions, move to the General tab and continue the configuration.

For each Heading and Content field, you can click on the Dynamic icon to choose a suitable element available on the drop-down.

![choose-dynamic-field.png](/img/dynamic-content/choose-dynamic-field.png)

> Dynamic Content has already supported for all the Astroid Widgets, in order to help you showcase the content in a flexible and effortless way. 

## Dates of Timeline items

Available since Astroid Pro 1.3.4. In the **Timeline** and **Horizontal Timeline** widgets, the date fields of each item (**start date** and **end date**) support Dynamic Content. Click on the Dynamic icon next to a date field to choose a suitable element from the drop-down, in the same way as for the Heading and Content fields.

<!-- TODO: screenshot -->

:::note[Dates that cannot be read]
In the Horizontal Timeline, a date that cannot be read as a date is shown as text. For example, with an older version of Astroid, Dynamic Content gives a text such as "Published: 29 December 2026" for a date, and this text is shown as it is.
:::

## Security: links from Dynamic Content

Available since Astroid Pro 1.3.4. Links that Pro widgets print from Dynamic Content values, including a text custom field, are checked before they are output. A link that would run a script, such as one starting with `javascript:`, `data:` or `vbscript:`, is not output.

This applies to 16 widgets, including Art Slider, Articles Listing, Hotspot, Marquee, Pricing Table and Timeline.

:::warning[Update recommended]
Astroid Pro 1.3.4 is a security release. If you use Dynamic Content to fill links in Pro widgets, please update.
:::

## Troubleshooting

### Articles disappeared after updating to 4.0.2

Astroid 4.0.2 is a security release. Since this version, Dynamic Content shows articles only to visitors who can access the category of the article. If articles disappear from a widget after the update, check the following settings of their category:

* **Access level:** Make sure the access level of the category is one that the visitor can use. For example, a category set to a level the visitor does not have will hide its articles from this visitor.
* **Status:** Make sure the category is published. In the Articles widget, articles of categories that are not published are no longer shown.

You can change both settings in Content > Categories.
