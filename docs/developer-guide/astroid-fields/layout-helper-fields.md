---
sidebar_position: 7
---

# Layout Helper Fields

Fields that organise the settings dialog but do not hold a user setting: `astroidgroup`, `astroidheading`, `astroiddivider` and `astroidhidden`.

## astroidgroup

Declares a group inside a tab. Other fields join the group with the `astroidgroup="…"` attribute. The group is shown with a coloured heading line; fields are listed under it in XML order.

```xml
<field type="astroidgroup" name="content_options" title="Content" description="Text shown under the group title"/>
<field astroidgroup="content_options" type="astroidtext" name="heading" label="Heading"/>
```

| Attribute | Description |
| --- | --- |
| `name` | The group id that fields refer to. Must be unique in the widget (it is also saved as an empty setting). |
| `title` | Heading of the group. Without it the group has no heading. |
| `description` | Small text under the heading. |

The order of the groups, how fields without a group are placed, and the built-in groups you can reuse are explained in [How Widget Forms Work](./overview.md#groups-organise-fields-inside-a-tab).

![Groups in a tab](/img/developer-guide/astroid-fields/groups.png)

## astroidheading

A heading with an optional description, placed between fields. Use it to split a long group without starting a new group.

```xml
<field type="astroidheading" name="link_heading" title="Link" description="Where the button goes"/>
```

| Attribute | Description |
| --- | --- |
| `title` | Heading text. If it is empty, `label` is used. |
| `description` | Small text under the heading. |

## astroiddivider

A horizontal line between fields.

```xml
<field type="astroiddivider" name="divider_1"/>
```

The "Layout helpers" group below contains an `astroidheading` followed by an `astroiddivider`:

![astroidheading and astroiddivider](/img/developer-guide/astroid-fields/astroidheading-divider.png)

`astroidheading` and `astroiddivider` are saved with an empty value. Give them unique names like any other field.

## astroidhidden

Not shown in the dialog. Its `default` is saved with the widget. See [Text & Choice Fields](./text-and-choice-fields.md#astroidhidden).

```xml
<field type="astroidhidden" name="settings_version" default="2"/>
```
