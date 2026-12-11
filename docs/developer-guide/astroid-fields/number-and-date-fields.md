---
sidebar_position: 3
---

# Number & Date Fields

Fields for numbers, ranges and dates: `astroidrange`, `astroidfromto` and `astroidcalendar`.

## Responsive values and devices

Several Astroid fields (`astroidrange` with `responsive="true"`, `astroidspacing`, `astroidborder`, `astroidborderradius` and `astroidtypography`) can store a different value per device. They show a device selector with a globe icon next to the input. The device keys and the CSS breakpoints Astroid uses for them are:

| Device key | Applied when the screen is at most |
| --- | --- |
| `global` | all sizes (no media query) |
| `larger_desktop` | 1600px |
| `large_desktop` | 1399.98px |
| `desktop` | 1199.98px |
| `tablet` | 991.98px |
| `landscape_mobile` | 767.98px |
| `mobile` | 575.98px |

You rarely need these keys yourself: the `Astroid\Helper\Style` helpers shown below write the media queries for you.

## astroidrange

A number input with a slider and a unit.

![astroidrange](/img/developer-guide/astroid-fields/astroidrange.png)

```xml
<field type="astroidrange" name="gap" label="Gap" min="0" max="100" step="1" postfix="px" default="20"/>
```

| Attribute | Description |
| --- | --- |
| `min`, `max`, `step` | Limits and step of the slider. Decimals are allowed, e.g. `min="0" max="1" step="0.01"`. |
| `postfix` | Unit shown after the input. Several units separated by `\|` (e.g. `px\|em\|%`) show a unit drop-down; the first one is the default. |
| `responsive="true"` | Adds the device selector, so the user can set a different value per device. |
| `dynamic="true"` | Lets the value come from Dynamic Content (Astroid Pro only). |

With `responsive="true"` and several units:

![astroidrange with responsive and several units](/img/developer-guide/astroid-fields/astroidrange-responsive.png)

```xml
<field type="astroidrange" name="offset" label="Offset" min="0" max="100" step="1" postfix="px|em|%" responsive="true"/>
```

### Saved value

Without `responsive`, the field saves **only the number** (for example `42`). The unit is not saved, so use a single unit in `postfix` and add it in PHP:

```php
$gap = $params->get('gap', 20);
$element->style->child('.my-grid')->addCss('gap', $gap . 'px');
```

With `responsive="true"`, it saves a JSON string with one value and one unit per device:

```json
{
  "global": 3, "larger_desktop": "", "large_desktop": "", "desktop": "",
  "tablet": "", "landscape_mobile": "", "mobile": "",
  "postfix": {"global": "px", "larger_desktop": "px", "large_desktop": "px", "desktop": "px",
              "tablet": "px", "landscape_mobile": "px", "mobile": "px"}
}
```

Pass it to `addResponsiveCSS()`, which writes one rule per device:

```php
$offset = json_decode($params->get('offset', ''), true);
if (is_array($offset)) {
    $element->style->child('.my-box')->addResponsiveCSS('margin-top', $offset, $offset['postfix'] ?? 'px');
}
```

In our test this produced `#fl-… .my-box{margin-top:3px}` in the template's compiled CSS. `$element->style` is described in [Color & Style Fields](./color-and-style-fields.md#writing-css-from-a-widget).

## astroidfromto

Two number inputs for a start and an end value, for example for animations.

![astroidfromto](/img/developer-guide/astroid-fields/astroidfromto.png)

```xml
<field type="astroidfromto" name="move_x" label="Move X" unit="px"/>
```

| Attribute | Description |
| --- | --- |
| `unit` | Text shown after the inputs. It is not saved. |

**Saved value:** a JSON string. Both values are strings.

```json
{"from":"0","to":"100"}
```

```php
$move = json_decode($params->get('move_x', ''), true) ?: ['from' => '', 'to' => ''];
$from = $move['from'];
$to   = $move['to'];
```

## astroidcalendar

A date and time picker.

![astroidcalendar](/img/developer-guide/astroid-fields/astroidcalendar.png)

```xml
<field type="astroidcalendar" name="event_date" label="Event date"/>
```

**Saved value:** a string in the format `yyyy/MM/dd HH:mm`, for example `2026/12/25 18:30`, or an empty string.

```php
use Joomla\CMS\HTML\HTMLHelper;

$date = $params->get('event_date', '');
if ($date !== '') {
    echo HTMLHelper::_('date', str_replace('/', '-', $date), 'DATE_FORMAT_LC2');
}
```

:::note
`astroidcalendar` accepts the attributes of Joomla's calendar field (`format`, `showtime`, `todaybutton` …), but the Layout Builder uses its own date picker and always saves the format above.
:::
