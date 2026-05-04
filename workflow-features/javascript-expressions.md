---
title: "JavaScript Expressions"
description: "Execuxion supports JavaScript inside expressions when prefixed with !! at the start of a text field."
---

# JavaScript Expressions

{% hint style="info" %}Only supported in the chromium-based browser{% endhint %}

Execuxion also supports JavaScript within the expression, but to write JavaScript, you must add !! characters as the first value in a text field of a block. For example, change from "The number is: \{\{variables.number\}\}" to "!!The number is: \{\{variables.number\}\}."

JS Expression

You can use built-in functions just like regular JavaScript functions.

Examples:

Using the built-in function
```javascript
{{$getLength(table)}} // 10

{{$randData("?d?d")}} // 89
```

Get the last table row
```javascript
{{table[table.length - 1].columnName}}
```

Get the current timestamp
```javascript
{{Date.now()}} // 1666237704022
```

Access loop data and index
```javascript
// Loop data
{{loopData.loopId.data}}

// Loop index
{{loopData.loopId.$index}}
```
