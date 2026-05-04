---
title: "Workflow Table"
description: "A workflow table stores data retrieved from a website and works similarly to a typed spreadsheet."
---

# Workflow Table

A workflow table in Execuxion serves as a storage system for data retrieved from a website. It functions similarly to a spreadsheet, with the distinction that each column within the table enforces a specific data type.

## Adding Table Column

Before you can populate the table with data, you need to define a column. Follow these steps:

1. Open a workflow, and click the table icon (⏬) located at the top right.
2. Provide the name for the column, and click the "Add" button.
3. Next to the added column, you can select the desired column data type.

You have the choice of four data types: Text, Number, Boolean, Array, and Any.

## Inserting Data

To populate the table with data, you can use blocks designed for extracting information from a website, such as the "Get Text" block and the "Attribute Value" block. Here's how to insert data using these blocks:

1. Click the edit button for the block you're using.
2. Enable the "Insert to table" option.
3. Select one of the predefined columns to which you want to add the data.

Every time you insert data into the table, it is added to the end row of the selected column. For example, if you have filled a table with data like this:

| title     | price | urls                                        | available |
|-----------|-------|--------------------------------------------|-----------|
| Car       | 4000  | ["https://en.wikipedia.org/wiki/Car"]       | true      |
| Motorcycle| 2000  | ["https://en.wikipedia.org/wiki/Motorcycle"]| false     |

When the workflow executes a "Get Text" block and inserts data into the "title" column, the table would appear as follows:

| name       | price | urls                                        | available |
|------------|-------|--------------------------------------------|-----------|
| Car        | 4000  | ["https://en.wikipedia.org/wiki/Car"]       | true      |
| Motorcycle | 2000  | ["https://en.wikipedia.org/wiki/Motorcycle"]| false     |
| Boat       |       |                                            |           |

Within the workflow, the table stores an array of objects in JSON format, as shown below:

```json
[
  {
    "name": "Car",
    "price": 4000,
    "urls": ["https://en.wikipedia.org/wiki/Car"],
    "available": true
  },
  {
    "name": "Motorcycle",
    "price": 2000,
    "urls": ["https://en.wikipedia.org/wiki/Motorcycle"],
    "available": false
  },
  {
    "name": "Boat"
  }
]
```

## Export Table Data

To export the table, you can utilize the "Export Data" block. This allows you to choose the format in which you'd like to export the table data, whether as a "Text," "CSV," or "JSON" file.

This formatting provides a clear and organized explanation of working with workflow tables, including adding, inserting, and exporting data in Execuxion.
