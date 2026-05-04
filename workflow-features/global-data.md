---
title: "Global Data"
description: "Global data lets you define workflow-wide variables that can be reused across multiple blocks via expressions."
---

# Global Data

Global data in Execuxion allows you to define global variables within your workflow. This can be particularly useful when you have multiple instances of a block that require the same domain in their input, for example, multiple "New Tab" blocks with the same URL domain, like "http://dribbble.com". Instead of editing each block individually to change the URL domain, you can define the URL domain in global data like this:

```json
{
  "url": "https://dribbble.com"
}
```

You can then access this global data inside the URL text field of the "New Tab" block using an expression, such as `{{globalData.url}}`.
