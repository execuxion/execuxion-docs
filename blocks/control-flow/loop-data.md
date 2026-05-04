---
title: "Loop Data Block"
description: "Perform looping through data such as tables, numbers, Google Sheets, elements, variables, or custom data."
---

# Loop Data Block

- You can use this block when you want to perform looping through data.

- Loop Through: Select which data you want to loop through. You can choose between options like table, numbers, Google Sheets, elements, variables, or custom data.

- When using the custom data option, ensure that you provide an array of data with JSON syntax. For example:

```json
["one", "two", 3, 4, { "key": "value" }]
```

- When you select the "elements" option, Execuxion will return an array of selectors of the elements that match the selector you inputted. You can use the Loop Data Block with elements to loop through these elements.

- Loop ID: ID to identify the loop. Use this ID when you want to access loop data inside expressions or when using the Loop Breakpoint block.

- Max data: Set the limit of data to loop through.
