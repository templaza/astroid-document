---
sidebar_position: 40
---

# Schedule

The **Schedule** widget shows the programme of a conference, festival, school or gym. You add sessions, and the widget arranges them by room, by day or as a simple list. Visitors can star the sessions they want to attend and save their plan as a calendar file.

:::info
Available since Astroid **4.0.3**.
:::

<!-- TODO: screenshot -->

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Schedule** in the **Utility** category.
4. Add your sessions as schedule items (see [Schedule items](#schedule-items)).

## Layouts

The widget offers three layouts for the same sessions:

| Layout | What it shows |
| --- | --- |
| **By room** | The sessions are arranged per room. |
| **By day** | The sessions are grouped under the date of each day. |
| **List** | All sessions in one simple list. |

On a small screen the layouts fall back to a list, so the programme stays readable on a phone.

<!-- TODO: screenshot of each layout -->

## Schedule items

Each session is one schedule item. A session can show:

- a **title**,
- the **time** of the session,
- the **person** who gives it, with a picture when one is set,
- a **track**,
- a **link**, which is placed on the title.

:::note
Links that would run a script (such as `javascript:`) are not printed. This applies to links in all widgets since Astroid 4.0.3.
:::

<!-- TODO: add the table of options from schedule_item.xml and its language file (label and description of each option). -->

## Schedule settings

<!-- TODO: add the table of options from schedule.xml and its language file (label, default and description of each option). Do not list options that are not in these files. -->

## Visitor features

### Star sessions and build a plan

Every session has a star button. A visitor clicks it to add the session to their own plan, and clicks it again to remove it. Starred sessions get a different background, so the plan is easy to see in the programme.

### Save the plan as a calendar file

Visitors can save their plan as a calendar file and open it in their calendar app. The widget shows a short line about the plan next to the button.

### The "now" marker

A session that is running at the moment is outlined and marked as **now**. Visitors can see at a glance what is on.

### Clash highlighting

Sessions that overlap in time are shown with a striped background. This helps visitors notice when two sessions they are interested in take place at the same time.

### Switching and filtering

The bar above the programme lets visitors switch between rooms or days. When tracks are used, they appear as buttons with the color of the track. Sessions that do not match the choice are dimmed.

<!-- TODO: confirm in schedule.xml which of these bar features can be turned on or off, and add them to the settings above. -->

## Notes

- You can enter sessions in any order.
- The starred sessions are kept for the visitor and are not changed for other visitors.
- After updating to Astroid 4.0.3, click **Clear Cache** in Template Options so the new widget styles are loaded.
