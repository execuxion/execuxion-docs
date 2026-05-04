---
title: "Condition Builder"
description: "Reference for the Condition Builder used to construct conditional statements inside Execuxion workflows."
---

# Condition Builder

Condition Builder is a feature in Execuxion it facilitate the creation of condition statements within a workflow. They are instrumental for controlling the flow using blocks like Conditions or While Loop. The "Add condition" button is used to incorporate condition statements into your workflow.

### Value

To specify the value for comparison, expressions can be written inside the text field.

### Value Prefix

This prefix convention indicates the data type of a value, allowing for seamless value type conversions. For instance, the "string::" prefix converts a value to a string type, and "number::" converts it to a numeric type. for exp: "number::30"

### Available Prefix

- `string:::` converts the value to a string.
- `json:::` converts the value to JSON.
- `number:::` converts the value to a number.
- `boolean:::` converts the value to a boolean.

### Code

Enables the use of JavaScript expressions.

### Data Exists

Used to check if workflow data (variables, tables, etc.) exists. For example, checking the `name` variable with `variables.name` or `variables@name`.

### Element Conditions

- Element Selector: Specifies the CSS selector or XPath of the element.
- Element Text: Retrieves the text element.
- Element Exists
- Element Not Exists
- Element Visible
- Element Visible in Screen
- Element Hidden in Screen
- Element Attribute Value

### Purpose

Condition builders are essential for constructing dynamic workflows by providing a user-friendly interface for creating conditional statements.
