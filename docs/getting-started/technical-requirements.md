---
sidebar_position: 2
---

# Technical Requirement
## Requirements:
- Joomla: 4.4, 5.x, 6.x
- PHP: 8.2, 8.3, 8.4 or 8.5
- Mysql: 8.0+ or Maria DB 10.4+

Astroid 4.0 supports Joomla 4.4, 5 and 6 on PHP 8.2 – 8.5. Earlier Joomla 4 releases (4.0 – 4.3) are not listed as supported.

:::info Future Joomla versions
The Joomla major version check in Astroid now supports future Joomla versions (10 and later), so Astroid keeps working when Joomla moves to a two-digit major version.
:::

:::info[PHP 8.5]
Astroid Framework 3.6.3 and 4.0.0 are compatible with PHP 8.5. Use Joomla 5.4 or newer with PHP 8.5: Joomla 4.4 itself triggers many PHP deprecation notices on this version, and its administrator can fail to load when error display is turned on.
:::

## PHP Specifications:
- max_execution_time = 300
- max_input_time = 300
- max_input_vars = 2000
- memory_limit = 512M
- post_max_size = 10M
- upload_max_filesize = 10M

## Browser Support
- Chrome 64+
- Firefox 58+
- Edge 14+
- Safari 10+
