---
title: "Expressions"
description: "Expressions allow you to set dynamic values for blocks based on data from tables, variables, loops, and other sources."
---

# Expressions

{% hint style="info" %}
If you're using v1.21.x or below, `{{ keyword@path }}` syntax is still supported in v1.22.x.
{% endhint %}

This feature allows you to set a dynamic value for a block based on data from:

- **table:** Get data from the Table `table`
- **variables:** Get data from the Variables `variables.<variableName>`
- **loopData:** Get the current iteration data of the Loop Data block `loopData.<loopId>`
- **prevBlockData:** Get the data of the previous block `prevBlockData`
- **globalData:** Get the global data of the workflow `globalData`
- **googleSheets:** Get the Google Sheets data `googleSheets.<referenceKey>`
- **activeTabUrl:** Get the active tab URL `activeTabUrl`
- **workflow:** Get the data (Table and Variables) of the workflow that has been executed by the Execute Workflow block `workflow.<executeId>`

Execuxion uses mustache templating and extends it with data from above and functions.

## Writing Expression

To write an expression, you must follow this format `{{ keyword }}` and replace the keyword with one of the above data sources. It allows Execuxion to differentiate between static and dynamic data.

Let's say you have a variable inside the workflow, and the variable name is `socials`; its value is an array of objects. You want to send this variable to an API using the HTTP Request block.

```json
[
  { "name": "GitHub", "url": "https://github.com/AutomaApp" },
  { "name": "Twitter", "url": "https://twitter.com/AutomaApp" },
  { "name": "Discord", "url": "https://discord.gg/C6khwwTE84" }
]
```

You can use the following expression inside the HTTP Request block body:

`{{variables.socials}}`

*HTTP Request block body*

But what if you want to use the `url` property on the first element of the array as a value inside the New Tab block URL? For that, use the following expression:

`{{variables.socials.0.url}}`

*New tab block URL*

`0` in that expression means the first element of the array. And if you want to get the second element of the array, replace it with `1`. Use `2` for the third element, `3` for the fourth element, and so on.

## Access Another Data Inside the Expressions

To access other data inside the expression, you must wrap the expression for accessing the data with a bracket (`[]`). For example, when you want to increment a variable using the `$increment` function or get the table row based on the current index of the loop. You can write the expressions like:

`{{$increment([variables.variableName]}}`

`{{table.[loopData.loopId.$index].columnName}}`
