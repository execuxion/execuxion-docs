---
title: "Expressions for Tables and Variables"
description: "Examples of expressions for accessing data inside tables and variables in Execuxion."
---

# Expressions for Tables and Variables

## Examples

Here are some examples of how to write expressions, along with the data structure of the source data.

## Table

The table is stored as an array of objects with the table column as the object key.

```json
[
  { "color": "blue", "value": "#00f" },
  { "color": "cyan", "value": "#0ff" },
  { "color": "magenta", "value": "#f0f" },
  { "color": "yellow", "value": "#ff0" },
  { "color": "black", "value": "#000" }
]
```

- Get the first row of the table.
  - Expression: `{{ table.0 }}`
  - Output: `{ "color": "blue", "value": "#00f" }`

- Get the second row of the table.
  - Expression: `{{ table.1 }}`
  - Output: `{ "color": "cyan", "value": "#0ff" }`

- Get the last row of the table.
  - Expression: `{{ table.$last }}`
  - Output: `{ "color": "black", "value": "#000" }`

- Get the value of the "color" column on the first row of the table.
  - Expression: `{{ table.0.color }}`
  - Output: "blue"

- Get the value of the "value" column on the first row of the table.
  - Expression: `{{ table.0.value }}`
  - Output: "#00f"

## Variables

The variables are stored as an object with the variable name as the object key.

```json
{
  "url": "https://automa.site",
  "numbers": [100, 500, 300, 200, 400]
}
```

- Get the value of the "url" variable.
  - Expression: `{{ variables.url }}`
  - Output: https://automa.site

- Get the value of the "numbers" variable.
  - Expression: `{{ variables.numbers }}`
  - Output: [100, 500, 300, 200, 400]

- Get the first number of the "numbers" variable.
  - Expression: `{{ variables.numbers.0 }}`
  - Output: 100
