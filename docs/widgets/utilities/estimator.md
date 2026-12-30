---
sidebar_position: 28
---

# Estimator

The **Estimator** widget lets visitors work out a price, a saving or an amount of time from a few questions.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), since version 1.3.2. It works with **Astroid 4 and Astroid 5**.
:::

![A price calculator for cleaning](/img/widgets/v5/estimator.png)

## Add the widget

1. Open **Template Options → Layout**.
2. Click **Add Element** in the column where you want it.
3. Choose **Estimator** in the **Utility** category.

## Questions

| Setting | What it does |
| --- | --- |
| **Type** | **Slider**, **Number field**, **List**, **Choice of buttons** or **Checkbox**. |
| **Question**, **Help Text** | |
| **Lowest Number**, **Highest Number**, **Step**, **Number at the Start**, **Unit** | For sliders and number fields. |
| **Options** | For lists and buttons: one option per line, as `Label \| amount`. |
| **Amount** | For sliders and number fields the amount for each unit, for a checkbox the amount when it is checked. Use a negative number for a discount. |
| **The Amount is** | **Added to the result**, or **A percentage of the result**. |

Options look like this:

```text
One coat | 0
Two coats | 250
```

## Calculation

- **Add up the questions** adds the amounts to the **Base Amount**. Percentages are worked out from that sum.
- **My own formula** uses the **Name in the Formula** of each question, for example `(rooms * 40 + windows * 8) * 1.2`. You can use `+ - * /`, brackets, `min()`, `max()`, `round()`, `ceil()` and `floor()`.

If the formula has a mistake, the result shows a dash and the browser console says what is wrong.

## Result and button

Set the **Result Label**, the text before and after the result (such as `$`), the number of **Decimals** and a **Note**, for example that this is not a binding offer. The **Link** of the button can be a page, or the name of a [Popup](./popup.md) with a form, such as `#offer`.

The result is worked out in the browser. It is not sent to you and it is not a safe source for a payment.

### Text before the Result

An emptied **Text before the Result** is respected: if you clear the field, nothing is shown before the result. The `$` sign is only the default when nothing has been saved for this setting.

:::note
Available since Astroid Pro 1.3.4. In earlier versions an emptied field fell back to `$`.
:::

### Take over a Note

Available since Astroid Pro 1.3.4.

The **Take over a Note** switch is in the button options and is **on by default**. When it is on, and the button has both a text and a link, the button also takes the answers and the result to a text field of the Form Builder. This is useful when the link opens a form, for example a [Popup](./popup.md) with a form, so that you receive the visitor's answers together with the message.

Switch it off if the button should only open its link.

<!-- TODO: screenshot of the Take over a Note switch -->

:::info
This needs a recent Astroid version that supports form notes: **Astroid 4.0.3** or **Astroid 5.0.0-beta4**. With older versions the button still works as a normal link, but the answers are simply not sent.
:::

### Button links

Button links with unsafe schemes, such as `javascript:`, `data:` or `vbscript:`, are not output.
