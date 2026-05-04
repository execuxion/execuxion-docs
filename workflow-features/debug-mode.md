---
title: "Debug Mode"
description: "Debug Mode lets Execuxion emulate user actions through the Chrome DevTools Protocol instead of the JavaScript API."
---

# Debug Mode

Debug Mode is a feature in Execuxion

When the debug mode is enabled, Execuxion will use Chrome Devtools Protocol API (or "CDP" for short) to emulate user actions like clicking and typing instead of using JavaScript API. The debug mode is only available in the chromium version of Execuxion.

## Activate Debug Mode

There are two ways to activate the debug mode. The first is by going to the workflow settings, and the second is by going to the block settings. When you enable the debug mode in the workflow settings, Execuxion will use the CDP API for the entire block.

- **Workflow Settings**
![Workflow Settings](WorkflowSettingsImage)

And if you only want to use the debug mode in a specific block, you can enable it in the block settings.

- **Block Settings**
![Block Settings](BlockSettingsImage)

## When to Use It

You can use the debug mode when you want to type text on a website, but the text field uses a WYSIWYG editor, for example, typing a tweet in the editor or writing a message in Discord using the Forms block.

Or when you want to perform a click action using an X and Y coordinate using the Trigger Event block. Execuxion isn't able to emulate typing or clicking in these situations using the JavaScript API.
