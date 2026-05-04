---
title: "Forms Block"
description: "Get or fill the value of a form element (input, select, checkbox, and radio)."
---

# Forms Block

Get or fill the value of a form element (input, select, checkbox, and radio).

**Element Selector:** Element selector.

**Get Form Value:** Get the value of the form element.

**Assign to Variable:** Whether to assign the value into a variable or not.

**Variable Name:** Name of the variable to assign the value.

**Insert to Table:** Whether to insert the value into the table or not.

**Select Column:** The column where the value will be inserted.

**Form Type:**
- Text Field
  - **Value:** The value for the text field element like `<input>` and `<textarea>` or an element that has a `contenteditable` attribute.
  - **Clear Form Value:** Clear the value of the text field element before inserting the new one.
  - **Typing Delay:** Add delay when inserting each of the characters of the value. When set to 0, the value is inserted at once.
- Select
  - **Value:** The value for the `<select>` element. To select a specific option for the select element, you can input it with the value of the option you want to select.
- Checkbox & Radio
  - **Selected:** Whether the checkbox or radio element is selected or not.

{% hint style="info" %}
This block will not work without an active tab. Because of that, use the Active Tab block or New Tab block before using this block.
{% endhint %}
