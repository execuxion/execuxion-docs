---
title: "Workflow Common Errors"
description: "Common errors encountered when running an Execuxion workflow and how to resolve them."
---

# Workflow Common Errors

Some common errors when running a workflow and how to solve it.

1. **Can't find an element with "{selector}" selector:**
   - *Cause:* The element selector doesn't match any elements on the page.
   - *Solution:* Use the Element Exist block to check element existence or enable "Wait for selector" in the options.

2. **Can't find a tab with "{pattern}" patterns:**
   - *Cause:* Match Patterns don't match any tab URLs.
   - *Solution:* Review and correct match patterns following guidelines on the MDN page.

3. **Content body is not valid JSON:**
   - *Cause:* The HTTP Request block's request body isn't in JSON format.
   - *Solution:* Ensure proper JSON formatting or follow guidelines for referencing data in the body.

4. **Can't connect to a tab, use "New tab" or "Active tab" block before using the "{name}" block:**
   - *Cause:* The block requires an active tab to work.
   - *Solution:* Use a New Tab or Active Tab block before the intended block.

5. **"{url}" is an invalid URL:**
   - *Cause:* The inputted value is not a valid URL (must start with http or https).
   - *Solution:* Input a valid URL, e.g., "https://example.com".
