---
title: "Tables and Variables"
description: "A comparison of tables and variables in Execuxion covering data types, value insertion, and storage behavior."
---

# Tables and Variables

## Table vs. Variable

Tables and variables in Execuxion serve the common purpose of storing information or values extracted from web pages. However, they differ in some key aspects:

1. **Data Type:**

   - **Table:** In a table, each column enforces a strict data type. For instance, if you attempt to insert text into a column with a number data type, Execuxion will automatically convert the text into a number before insertion. Tables are structured, and data within them must adhere to predefined data types.

   - **Variable:** Variables, on the other hand, are more flexible in terms of data types. They are not associated with any specific data type. This means you can store text, numbers, objects, arrays, or any other type of data within a variable without any enforced conversion. Variables are versatile and do not impose strict data type constraints.

2. **Inserting Value:**

   - **Table:** When inserting a value into a table, the value is added as a new row at the end of the selected column. This means that each new value will extend the column vertically. For example, if you have the following table:

     | name     | price |
     |----------|-------|
     | t-shirt  | 1000  |
     | pants    | 2000  |

     After inserting a value, the table might look like this:

     | name     | price |
     |----------|-------|
     | t-shirt  | 1000  |
     | pants    | 2000  |
     | 5000    |

   - **Variable:** In the case of variables, when you assign a new value to a variable, the existing value is overwritten with the new value. Variables do not accumulate or append values in the same way tables do. When you update a variable, it replaces the previous value entirely.
