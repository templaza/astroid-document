---
sidebar_position: 4
---

# Form Builder

The **FormBuilder Widget** helps you create custom forms like **Contact Us**, **Register**, or **Request Quote** easily—**no coding required**.

---

## 📌 What Can You Do with FormBuilder?

- Create **Contact**, **Feedback**, or **Registration** forms
- Collect information like name, email, message, etc.
- Send form data directly to your email
- Show custom success/failure messages
- Add CAPTCHA to protect from spam
- Customize layout and button design

---

## 🛠️ Step-by-Step Guide

### Step 1: Open Layout Builder
1. Go to your Joomla **Administrator Panel**
2. Navigate to: `System` → `Site Template Styles` → Click on your **Astroid template**
3. Click the **“Template Options”** button
4. Open the **Layout** tab
5. Launch the **Layout Builder**

### Step 2: Add the Form Builder Widget
1. Click on the **+ Add Section** or find the place where you want to add the form builder.
2. Click **+ Add Element** inside a section or column.
3. Select **Form Builder** from the list of widgets.

![add-element.jpeg](../../../static/img/widgets/add-element.jpeg)

![select-utilities.jpg](../../../static/img/widgets/select-utilities.jpg)

---

## 🛠️ Widget Configuration Overview

After you add the FormBuilder Widget to your layout, you’ll see several configuration sections. Here’s what each one does:

---

### 1. 📨 Email Settings

| Field | What it does |
|-------|--------------|
| **Recipient Email** | Where form submissions are sent |
| **From Email** | The "From" email in your inbox |
| **Email Subject** | Subject line of the email, e.g. `{{subject}} \| My Website` |
| **Email Body** | Main message. You can use variables like `{{first-name}}`, `{{message}}` |
| **Email Headers** | Add things like CC, Reply-To (optional) |

![form-builder-email-settings.jpg](../../../static/img/widgets/form-builder-email-settings.jpg)

:::note Placeholders for fields that were not submitted (available since 3.6.2)
You can use `{{field_name}}` placeholders in the **Email Subject**, **Email Body**, and **Email Headers**. If a field of the form was not submitted, its placeholder is replaced with an empty string in the email.

This typically happens with a **Checkbox** group where nothing is ticked, because such a field is not sent with the form at all. Previously, the placeholder (for example `{{interests}}`) appeared literally in the email.
:::

---

### 2. 💬 Submit Messages

| Field | Use |
|-------|-----|
| **Success Message** | What users see after submitting successfully (e.g. *"Thanks! Your message has been sent."*) |
| **Failure Message** | Shown if something goes wrong (e.g. missing required field) |

![form-builder-submit-message.jpg](../../../static/img/widgets/form-builder-submit-message.jpg)

---

### 3. 🔐 Policy Options

| Option | Description |
|--------|-------------|
| **Enable Redirect** | After form is submitted, send user to a thank-you page |
| **Redirect URL** | The page URL to go to after submission |
| **Enable CAPTCHA** | Adds spam protection with a CAPTCHA check |

![form-builder-policy-options.jpg](../../../static/img/widgets/form-builder-policy-options.jpg)

For details on how the CAPTCHA and the other built-in protections work, see [Spam Protection and Security](#️-spam-protection-and-security).

---

### 4. 🎨 Button Options

Customize how your submit button looks.

- **Button Style**: Choose from Bootstrap styles like *Primary*, *Secondary*, *Danger*, etc.
- **Outline Style**: Switch to outlined button look
- **Button Size**: Large, Small, or Default
- **Corner Radius**: Rounded, Square, or Pill
- **Top Margin**: Space above the button

![form-builder-button-options.jpg](../../../static/img/widgets/form-builder-button-options.jpg)

---

### 5. 🧱 Form Layout & Responsive Settings

These settings let you control how the form looks on different screen sizes:

| Setting | Purpose |
|---------|---------|
| **Show Labels** | Show or hide field labels above inputs |
| **Responsive Layout** | Select screen size base: `lg`, `md`, `sm`, etc. |
| **Gutter Settings** | Space between columns and rows (per screen size)

![form-builder-responsive.jpg](../../../static/img/widgets/form-builder-responsive.jpg)

---

### 6. ➕ Adding Form Fields

Use the **Form Elements** section to add your form inputs.

![form-builder-add-element.jpg](../../../static/img/widgets/form-builder-add-element.jpg)

#### Supported Field Types:
- Text
- Email
- Phone
- Textarea (multi-line text)
- Select, Radio, Checkbox (for options)
- Date, Range, Number

**Each field lets you set:**
- **Label**: The name shown to users
- **Field Name**: The technical name used in email template (e.g. `first-name`)
- **Placeholder**: Hint text inside the input
- **Required**: Yes/No
- **Column Size**: Control how wide the field is on desktop, tablet, mobile

#### For Select, Radio, Checkbox:
You can define multiple options, set default selected, etc.

---

## 🛡️ Spam Protection and Security

The Form Builder includes several built-in protections against spam and abuse. Only the CAPTCHA is an option you switch on; the other protections work automatically.

:::info Available since 4.0.0
The single-use CAPTCHA, the submission limit, the honeypot field, and the escaped mail output are part of the security fixes in Astroid 4.0.0. They affect Astroid 3.6.3 and earlier, and 4.0.0-rc1, so update if you still run one of those versions. As always, back up your site before you update.
:::

### Math CAPTCHA

When **Enable CAPTCHA** is turned on in [Policy Options](#3--policy-options), the form uses the built-in math challenge. The challenge is checked strictly:

- **Each challenge can be answered only once.** A challenge that has already been answered cannot be reused to send another submission.
- **A missing challenge always fails.** A submission that arrives without a challenge is rejected, so the CAPTCHA cannot be skipped.

You do not need to configure anything beyond turning the option on.

### Submission Limit

Each visitor can send a form **at most 10 times in 10 minutes**. This limit is always active and cannot be turned off in the widget settings. It prevents a single visitor from flooding your inbox with submissions.

### Honeypot Field

The form contains a **hidden honeypot field** that normal visitors never see or fill in. Simple spam bots that fill in every field they find are caught by it. **No setup is needed**: the field is added to the form automatically.

### Escaped Mail Output

The output of the Form Builder email is **escaped**, so you do not need to do anything extra to make the content of submitted forms safe to include in the message.

:::tip
The honeypot field and the submission limit work together with the CAPTCHA. For public forms, keep **Enable CAPTCHA** turned on for the strongest protection.
:::

---

## 📋 Display Control (Assignment)

Choose **where** your form appears:

- **All Pages**
- **No Pages**
- **Only on Selected Pages** – you choose which menu items

---

## 🧪 Example: Contact Form

> 👤 Fields:
> - Full Name (Text)
> - Email (Email)
> - Message (Textarea)
>
> 📩 Send to: `support@example.com`  
> 🧾 Subject: `Contact Request from {{first-name}}`  
> ✅ Show success message  
> 🔐 Enable CAPTCHA  
> 🌐 Show only on *Contact Us* page

---

## ✅ Quick Tips

- Use variables like `{{email}}`, `{{subject}}` inside your email settings.
- If emails are not received, check your **spam folder** or **email server settings**.
- Always enable CAPTCHA for public forms to block spam.
- See [Spam Protection and Security](#️-spam-protection-and-security) for the protections that are built in, such as the submission limit and the honeypot field.
