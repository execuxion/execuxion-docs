---
title: "Save Assets Block"
description: "Save assets such as images, videos, audio, or files from a URL or media elements on the page."
---

# Save Assets Block

The Save Assets Block is used to save assets such as images, videos, audio, or files from a specified source, which can be either a URL or media elements like image, audio, or video.

- **Type:** Choose where you want to get the assets from, either from a URL or from media elements on the page.

- **URL:** If you select to get assets from a URL, provide the URL of the assets, e.g., `https://example.com/image.png`.

- **Element selector:** If you choose to get assets from media elements, specify the element selector.

- **File name:** Define the filename for the saved assets. You can leave this field blank if you don't want to rename the assets.

- **On conflict:** Determine what action should be taken if the name of the asset file conflicts with an existing file:

    - "uniquify": The browser will modify the filename to make it unique.
    - "overwrite": The browser will overwrite the old file with the newly-downloaded file.
    - "prompt": The browser will prompt the user, asking them to choose whether to uniquify or overwrite.

- **Save items' download ids:** This option allows you to save the download ids of the downloaded assets into a variable or the workflow table. It will return an array of integers. You can pass these download ids to the Handle Download Block if you want to retrieve the file paths of the downloaded assets.

{% hint style="info" %}
This block requires an active tab to work, so make sure to use the Active Tab Block or New Tab Block before using it.
{% endhint %}
