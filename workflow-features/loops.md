---
title: "Loops"
description: "Looping in Execuxion enables you to perform repetitive actions across data, elements, or a fixed number of iterations."
---

# Loops

Looping in Execuxion is a powerful feature that enables you to perform repetitive actions. It's especially useful when you need to process multiple similar items. Execuxion offers several methods for looping:

1. **Loop Data Block**: Use this block to loop through a variable, table, Google Sheets, or custom JSON Array.

2. **Loop Elements Block**: This block is for looping through elements on a web page.

3. **Repeat Task Block**: You can use this block when you want to repeat actions a specific number of times.

Here's how to use these looping methods:

## Using the Loop Data or Loop Elements Block

- It's crucial to include a Loop Breakpoint in your workflow. This tells Execuxion the scope of the loop.
- Inside the Loop Breakpoint, provide the Loop ID from the Loop Data or Loop Elements block.

In this example, the workflow will execute the Forms and Get Text blocks repeatedly based on the number of items. Once all items have been processed, the workflow continues to the Export Data block.

However, if you don't define the loop scope using the Loop Breakpoint, the looping won't work as intended.

## Accessing Loop Items

You can use expressions to access data from the current loop iteration inside the loop scope. For example, use `{{loopData.loopId}}`, replacing "loopId" with the actual Loop ID you provided in the Loop Data or Loop Elements block.

Here's what `{{loopData.loopId}}` returns:

```json
{
  "data": ...,
  "$index": 1
}
```

To access the loop index, you can use expressions like `{{loopData.loopId.$index}}`. To get the loop value, you don't need to include the "data" property, as Execuxion assigns it automatically to expressions. However, if you use JavaScript expressions, make sure to include the data property like `!!{{loopData.loopId.data}}`.

## Using the Repeat Task Block

This block is the simplest way to create loops. Specify how many times you want to repeat the actions and where to start the repetition.

In this example, the workflow will start repeating actions from the Click Element block, and after three iterations, it continues to the New Tab block.

Looping is a valuable tool for automating repetitive tasks efficiently. Whether you're working with data from a Google Sheet, processing web elements, or performing a set of actions multiple times, Execuxion's looping capabilities make it possible.

Please let me know if you need further assistance or have specific questions.
