---
title: "Upload File Block"
description: "Upload a file into an HTML <input type=\"file\"> element on a web page."
---

# Upload File Block

The Upload File Block allows you to upload a file into an HTML `<input type="file">` element on a web page.

- **Element selector:** Specify the selector for the `<input type="file">` element you want to interact with.

- **File path:** Provide the file you want to upload, which can be in one of the following formats:

    - **Absolute Path:** For example, on Windows: `C:\Users\Public\Documents\testing.docx`, or on MacOS: `/Users/Josh/Desktop/docs.pdf`.

    - **URL:** You can provide the URL of the file you want to upload, such as `https://example.com/files/document.pdf`.

    - **Base64:** If you want to upload a file in base64 format, you need to specify it in the following format: `filename|file mime|base64`. For example, `landscape.png|image/png|data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAB4AA...`.

## Requirements

To use this block successfully, you must allow Execuxion to access files by enabling the "Allow access to file URLs" option in your desktop app settings.

- Open chrome://extensions
- Find Execuxion and click the "Detail" button
- Scroll down and enable "Allow access to file URLs"

## Find the Upload File Selector

In many cases, the `<input type="file">` element is hidden, so you can use the Element Picker to select it. You can also use the Recording feature to find and interact with the upload file element.

1. Start the recording.
2. Upload a file.
3. Stop the recording.
4. Clean up other blocks like the Click Element Block that opens a file picker window, as they are not required when using the Upload File Block.

{% hint style="info" %}
This block requires an active tab to function, so use the Active Tab Block or New Tab Block before using it.
{% endhint %}
