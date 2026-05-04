---
title: "Insert Data Block"
description: "Insert additional data into the table or variables, including file content from a path or URL."
---

# Insert Data Block

**Insert additional data into the table or variables**

- **Import file:**
  Insert the file content into a variable or the column of the table. To use this feature, you must allow Execuxion to access the file URLs:

  - Go to `chrome://extensions`
  - Find Execuxion app and click the "Details" button
  - Scroll down and enable the "Allow access to file URLs" option

  Inside the value text field, you can either input the absolute path of the file or the URL of the file. For example:

  - **Absolute Path:**
    - Windows: `C:\Users\Public\Documents\testing.docx`
    - MacOS: `/Users/Josh/Desktop/docs.pdf`

  - **URL:**
    - [https://example.com/files/document.pdf](https://example.com/files/document.pdf)
    - [https://example.com/words.txt](https://example.com/words.txt)

  ![Import File Content](image-url)

- **Inserting Multiple Table Rows:**
  To insert multiple table rows into a column, separate each value with a double vertical bar (`||`). For example:

  ```
  value 1 || value 2 || value 3
  ```
