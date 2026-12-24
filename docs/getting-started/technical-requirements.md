---
sidebar_position: 2
---

# Technical Requirement
## Requirements:
- Joomla: 4.4, 5.x, 6.x for Astroid 4; **5.x, 6.x for Astroid 5**
- PHP: 8.2, 8.3, 8.4 or 8.5 (PHP 8.5 requires Joomla 5.4 or newer)
- Mysql: 8.0+ or Maria DB 10.4+

:::warning[Astroid 5 does not run on Joomla 4]
If your site uses Joomla 4, stay on Astroid 4 until you have updated Joomla. See [what needs Astroid 5](./astroid-5-only.md).
:::

:::info[PHP 8.5]
Astroid Framework 3.6.3, 4.0.0 and 4.0.1 are compatible with PHP 8.5. Use Joomla 5.4 or newer with PHP 8.5: Joomla 4.4 itself triggers many PHP deprecation notices on this version, and its administrator can fail to load when error display is turned on.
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
