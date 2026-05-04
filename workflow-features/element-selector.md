---
title: "Element Selector"
description: "The element selector identifies elements on a page when interacting with or extracting data from web pages."
---

# Element Selector

Element Selector is a feature in Execuxion

The element selector is used to identify the elements on the page when interacting or extracting data from the page. For example, if you want the workflow to fill a specific form input on the page using the Forms block, it needs to know which input elements to fill up. With the `input.form-name` selector, it tells the workflow to fill an `<input />` element with `form-name` classes.

In Execuxion, you can select an element using the CSS Selector or XPath expression.

## Block Selector Options

You'll find these options when editing a block that requires an element selector to work, such as the Click Element and the Get Text block.

1. **Multiple**
   - Select multiple elements that match the selector. By default, Execuxion only selects the first element that matches the selector.
   - For example, when using the Get Text block with `p` as the selector. Instead of retrieving text content from the first element that matches the selector, Execuxion will retrieve all the text content from the matched elements.

2. **Mark Element**
   - Mark the element that has been selected. Meaning that the element will not be selected if it has been selected before by the same block.
   - For example, when you have a workflow like this:

   ```
   Workflow example
   ```

   and the Get Text block using `.text` as the element selector, and the website DOM tree.

   ```html
   <div>
     <p class="text" id="1">Text</p>
     <p class="text" id="2">Text</p>
     <p class="text" id="3">Text</p>
     <p class="text" id="4">Text</p>
   </div>
   ```

   When the Get Text block is being executed, it gets the first element that matches the selector which is `<p class="text" id="1">Text</p>` and because the mark element option is enabled, it will mark the element and look like this `<p class="text" id="1" block--block-id>Text</p>`.

   ```html
   <div>
     <p class="text" id="1" block--block-id>Text</p>
     <p class="text" id="2">Text</p>
     <p class="text" id="3">Text</p>
     <p class="text" id="4">Text</p>
   </div>
   ```

   When the Get Text block is executed for the second time, it will do the same thing all over, but instead of selecting the `<p class="text" id="1" block--block-id>Text</p>`, it will select the `<p class="text" id="2">Text</p>` element because the first element has been marked.

3. **Wait For Selector**
   - Wait for the selector to appear on the page. If at the moment of checking the selector, and the selector already exists, the block immediately gets executed. If the selector doesn't appear after the given time in the timeout text field, the workflow will throw an error.

## Generating Selector

If you don't know how to write your own selector, you can use the Execuxion Element Selector or the "Select" button on the block.

## Execuxion Element Selector

In the Execuxion Dashboard, click the button on the sidebar, and Execuxion will inject an element picker into the current page. You can click or press the Space key to select an element. It will automatically generate a selector for the selected element.

## Element picker

And you'll find the "Select an element" button when editing a block. When you click it, it will inject the element picker into the current page, select an element, and click the "Select element" button in the element picker.

## Select an element button

## Custom Selector Syntax

Besides supporting the standard CSS Selector and XPath expression, Execuxion supports a non-standard syntax:

- `iframe-selector |> element-selector`: allows selecting an element inside an iframe element. For example, `iframe.result |> button.primary-btn`.
- `:contains(TEXT)`: select an element based on its text. For example, `p.description:contains("cat")`.
- `shadow-dom-selector >> element-selector`: select an element inside a shadow DOM. For example, `div.app-container >> h1.title`.
