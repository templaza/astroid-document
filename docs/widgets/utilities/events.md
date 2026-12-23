---
sidebar_position: 30
---

# Events

The **Events** widget lists dates with a place, a price, the places left and a booking button. Past dates disappear by themselves.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

![A list of three events](/img/widgets/v5/events.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Events** in the **Utility** category.

## Events

| Setting | What it does |
| --- | --- |
| **Title**, **Text**, **Image**, **Place**, **Price** | |
| **Start**, **End** | In the time zone of the site. Use 00:00 for an event that takes the whole day. Without an end the event is past after the day of its start. |
| **Places Left** | With `0` the event is sold out and has no button. Leave it empty to show nothing. The number does not change by itself. |
| **Button Text**, **Link** | The booking button. |

You can enter the events in any order. The next one is always on top.

## General settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Past Events** | Hide | Hide them, or show them after the upcoming ones. |
| **Number of Events** | 0 | `0` shows all. |
| **Text without Events** | | Shown when no event is left. |
| **Highlight the Last Places** | 5 | Places left are highlighted from this number on. |
| **Add to Calendar Link** | On | Gives visitors a calendar file (.ics). |
| **Data for Search Engines** | On | Adds structured data for upcoming events that have a place. |

## Widget Styles

Choose a **List** or **Cards** as the **Layout**, group a list by month, and set the **Time Format**, the **Button Style** and the **Date Color**.
