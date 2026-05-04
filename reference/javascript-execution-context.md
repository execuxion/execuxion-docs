---
title: "JavaScript Execution Context"
description: "How Execuxion runs JavaScript in either the Active Tab or Background context, and when to choose each."
---

# JavaScript Execution Context

JavaScript Execution Context is a feature in Execuxion

## Execution Context

Refers to the environment where JavaScript code will execute. Execuxion provides two environments: Active Tab and Background.

## Active Tab

- JavaScript is injected into the active tab.
- Suitable for DOM manipulation and accessing element attributes or text.
- Some websites restrict injecting third-party JS code due to Content Security Policy (CSP).
- Check CSP permissions via Chrome Dev Tools using the provided code:
  ```javascript
  const script = document.createElement('script');
  script.textContent = 'alert("Hello world!")';
  document.body.appendChild(script);
  ```
  - If "Refused to execute inline script..." error appears, third-party code injection is restricted.

## Background

- Executes JS code in a sandbox, independent of the active tab.
- Ideal for code unrelated to DOM operations.
- No requirement for an active tab.
- Useful for debugging with console.log; view output in Execuxion dashboard's Chrome Devtools.

Select the context based on code nature, considering website restrictions and debugging needs.
