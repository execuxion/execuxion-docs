---
title: "Workflow Settings"
description: "Configure custom settings on each workflow including execution mode, error handling, debug mode, and workflow events."
---

# Workflow Settings

It's possible to set custom settings on each workflow from the workflow > settings menu.

## 1. General

- On workflow error: Select what to do when an error occurs in the workflow.
- Workflow execution: Choose whether to run the workflow in the popup dashboard or in the background.
- Workflow notification: Toggle whether to show a notification when the workflow execution ends.
- Debug mode: Execute the workflow using the Chrome DevTools Protocol.
- Autocomplete: Enable autocomplete in the input of a block.
- Reuse the last workflow state: Use the state data (table, variables, and global data) from the last execution.
- Save workflow log: Save the logs of the workflow.
- Show executed block on the web page: Show the block that the workflow is currently executing on the webpage. This setting only shows blocks in the "Web interaction" category, like the Click Element and the Forms block.
- Workflow public Id: The public ID of the workflow, which you can use when executing the workflow using a Javascript CustomEvent.

## Workflow Execution

Some features that are not available and advantages when selecting "popup" or "background" when running the workflow:

| Name/Features          | Popup          | Background        |
|------------------------|----------------|--------------------|
| Max running time       | No limit       | ~5 Minutes         |
| Required popup window | ✅             | ❌                |
| JS Background Execution| ✅             | ❌                |
| JavaScript Expression  | ✅             | ❌                |
| Clipboard Block        | ✅             | ❌                |

## 2. Table

- Insert into the default column: Insert data into the default column if there's no column selected in the block or when the column doesn't exist.
- Default column name: The name of the default column.

## 3. Blocks

- Block delay: Add delay before executing each of the blocks.
- Tab load timeout: Maximum time to load the tab in milliseconds.

## 4. Workflow Events

Workflow events allow you to perform actions when an event occurs within the workflow.

### Available Events

- Finish (success): Fires when the workflow finishes executing with a success status.
- Finish (failed): Fires when the workflow finishes executing with a failed status.

### Available Actions

- HTTP Request: Send an HTTP request.
- Execute JS Code: Execute JavaScript code.

### Available Data

You can access data like the workflow logs, status, error message, etc. using the workflow keyword inside an expression or the automaRefData function within the action.

### Data Type

```typescript
interface Workflow {
  status: "success" | "error";
  logs:
    | {
        type: "error" | "success";
        description: string;
        name: string;
        blockId: string;
        timestamp: number;
        activeTabUrl: string;
        duration: number;
        id: number;
      }[]
    | null;
  errorMessage: string | null;
}
```

### Examples

- Expression:

```
{{ workflow.logs }}
```

- automaRefData:

```javascript
console.log(automaRefData('workflow', 'logs'))
console.log(automaRefData('workflow', 'status'))
```
