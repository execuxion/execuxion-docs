---
title: "Browser Event Block"
description: "Pause the workflow until a specified browser event (tab loaded, created, closed, etc.) occurs."
---

# Browser Event Block

- **Timeout (milliseconds)**: Set the time the workflow should wait for the selected event to be triggered, with a default of 10,000 milliseconds (10 seconds). Once the timeout is reached, the workflow will continue to execute the next block.

## Events

Choose the event you want the workflow to wait for:

- **Tab closed**: Wait for a tab to be closed.
- **Tab loaded**: Wait for the active tab or a tab with a URL matching the specified patterns to be loaded.
- **Tab/Window created**: Wait for a tab or window to be created.
- **Filter**: If you choose "Tab/Window created," you can filter the URL of the newly created tab or window. If the URL matches the one you input or matches a regex you provide, the workflow will continue to execute the specified blocks.
- **Active tab**: Set the created tab or window as the active tab.
- **Window closed**: Wait for a window to be closed.
