---
sidebar_position: 3
---

# Banner Options

The Banner is a prominent section at the top of your page, ideal for highlighting welcome messages, announcements, or calls to action.

## 1. Enable / Disable the Banner

**🔘 Show Banner:**
- Turn this ON by selecting **"Yes"** in the **"Enable banner"** setting
- When disabled, the banner and all its content will be hidden

## 2. Banner Title & Subtitle

> Only visible when Banner is enabled

**📌 Title:**
- Enter your main headline (e.g., “Welcome to Our Website”)
- HTML in the title still works. The title follows the text filter of your user group, in the same way as the text of an article (available since 4.0.2):
    - Users whose group has **no filtering** (unfiltered HTML) can save any markup
    - All other users can only save the markup that their text filter allows. Any other markup is removed when the menu item is saved

**📝 Subtitle:**
- Enter a short description under the title

**🔤 Title Tag (HTML):**
- Choose a heading tag for the title: h1–h6 (h1 is largest)

**🎨 Text Color:**
- Choose separate colors for title and subtitle text

:::tip Review Banner Titles saved before 4.0.2
Before Astroid 4.0.2, the Banner Title was not subject to the text filter of the user group. If you do not trust every user who can edit menu items, review the Banner Titles that were saved before the update.
:::

## 3. Background Color & Image

**🌈 Background Color:**
- Choose a solid color background (optional if using an image)

**🖼️ Background Image:**
- Upload or choose an image for the banner background
- After setting the image, you can configure:
    - **Image position** (e.g., Center Top, Right Bottom)
    - **Repeat** (useful if the image is small)
    - **Size**: “Cover” stretches image to fit the banner
    - **Attachment**: fixed or scrolls with the page
    - **Overlay color**: transparent layer for better text readability

## 4. Size & Layout

**📏 Banner Height:**
- Use values like `400px` or `50vh` (half screen height)

**🎨 Custom CSS Class:**
- Advanced: add your own class name for custom styling

**📦 Container Type:**
- `container`: fixed width
- `container-fluid`: full width
- default: uses theme default layout

## 5. Call-To-Action (CTA) Buttons

You can add multiple CTA buttons like “Learn More” or “Contact Us”.

Each button allows:

- **Text:** label for the button
- **Link:** URL or page it directs to
- **CSS Class:** default is `btn btn-primary`
- **Target:** same tab or open in new tab

## 6. Display Options

**Where should the banner show?**

- **All pages**
- **Only current page**

## Security Notes

As of Astroid 4.0.2, the other banner options and the Astroid options of a menu item are escaped or validated. Values that are not valid for an option may not be saved or displayed as entered.

## Tips for Best Results

- Use a semi-transparent overlay to make text more readable over background images
- Ideal height: 300px to 600px
- Don’t overcrowd with too many buttons — 1–2 is plenty
- If you do not trust every user who can edit menu items, review the Banner Titles that were saved before Astroid 4.0.2

## Conclusion

Astroid’s Banner feature helps you create a professional and engaging header section without any coding knowledge. It's easy to customize and adds impact to your site’s first impression.
