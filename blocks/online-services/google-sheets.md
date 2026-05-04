---
title: "Google Sheets Block"
description: "Get, update, or clear values in a Google Sheets spreadsheet using a service account."
---

# Google Sheets Block

## Access To Spreadsheet

Before using this block, you need to give Execuxion access to the spreadsheet first. There're two ways that you can do that:

1. Share the spreadsheet with the public.
2. Share the spreadsheet with the Execuxion service account.

When you share the spreadsheet with the public, Execuxion only has read access to it. And if you have a plan to update the cell values of the spreadsheet, you need to share the spreadsheet with the Execuxion service account. To do that, open the spreadsheet you want to share, click the share button on the top right, and input service@automa2.iam.gserviceaccount.com.

## Service Account

- Spreadsheet Id: The Spreadsheet Id contains letters, numbers, hyphens, or underscores. And you can find it in the Google Sheets URL.
  Example URL: `https://docs.google.com/spreadsheets/d/10FGdgjWhkFeJ8m-M5WC0zDIMnSqRFuctuZ1CkOr38mY/edit` ID:"10FGdgjWhkFeJ8m-M5WC0zDIMnSqRFuctuZ1CkOr38mY"

## Range

- The range of the values of the cells that you want to get or update. You can define the cells range by using the [A1 Notation](https://developers.google.com/sheets/api/guides/concepts#expandable-1) like `Sheet1!A1:B2` or R1C1 notation like `Sheet1!R1C1:R2C2`.

## Get Spreadsheet Values

- Get the cells values of the spreadsheet.

## Reference Key

- The key for identifying the Google Sheets data.

## Use the First Row as Keys

- Use the first row of the spreadsheet as the object key. For example, when you have a spreadsheet like this:

  | name | age |
  | ---- | --- |
  | foo  | 22  |
  | bar  | 23  |

  With the option disabled, the data is represented as:

    [["name", "age"], ["foo", 22], ["bar", 23]]

  With the option enabled, the data is represented as:
    [{ "name": "foo", "age": 22 }, { "name": "bar", "age": 23 }]

## Accessing Sheets Data

- To access the spreadsheet values from an input of a block, you can use expressions like `{{ googleSheets.referenceKey.path }}` syntax.
  Read more: Expressions

## Update Spreadsheet Values

- Update the cells values of the spreadsheet.

## Value Input Option

- Determines how input data should be interpreted, default to RAW.

- **RAW:** The values the user has entered will not be parsed and will be stored as-is.
- **USER_ENTERED:** The values will be parsed as if the user typed them into the UI. Numbers will stay as numbers, but strings may be converted to numbers, dates, etc., following the same rules that are applied when entering text into a cell via the Google Sheets UI.
  Read more on the [Google developer page](https://developers.google.com/sheets/api/reference/rest/v4/ValueInputOption)

## Data From

- The source of the data for updating the spreadsheet, defaults to table. When using the custom option, the inputted data must be an array of an arrays data type with valid JSON syntax.

## Example

```json
[["name", "age"], ["foo", 22], ["bar", 23, "text"]]
```

## Use Keys as the First Row

- Use the columns as the first row on the spreadsheet.
