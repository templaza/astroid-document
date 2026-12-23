---
sidebar_position: 28
---

# Estimator

The **Estimator** widget lets visitors work out a price, a saving or an amount of time from a few questions.

:::info
This widget is part of [Astroid Pro](../../astroid-pro/pro-features.md), from the first release after 1.3.2. It works with **Astroid 4 and Astroid 5**.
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
