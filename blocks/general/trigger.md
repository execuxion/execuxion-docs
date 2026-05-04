---
title: "Trigger Block"
description: "Starting block that defines how a workflow is triggered: manually, on schedule, by shortcut, or via JS event."
---

# Trigger Block

This block is the starting point where the workflow will start executing. You can configure how the workflow should be triggered using this block.

## Trigger Type

- **Manually:** Manually trigger the workflow by clicking the play (▶️) button.
- **Interval:** Execute the workflow at defined intervals. You can specify the interval and the delay before executing the workflow in the provided input.
- **On a specific date:** Execute the workflow on a specific date and time.
- **On a specific day:** Execute the workflow on a specific day and time.
- **On browser startup:** Execute the workflow when the browser profile that has this extension installed starts up.
- **Cron job:** Use a cron expression(https://docs.oracle.com/cd/E12058_01/doc/doc.1014/e12030/cron_expressions.htm) to schedule the workflow execution.

## Context Menu

Execute a workflow via the context menu (right-clicking). When a workflow is executed via the context menu, several variables will be injected into it:

- $ctxElSelector: The selector of the element where you right-click.
- $ctxTextSelection: The selected text.
- $ctxMediaUrl: The source URL of a media element (image, video, or audio).
- $ctxLink: The URL if you right-click on a link.

To use this trigger, you must grant Execuxion permission to use the context menu. This trigger has two options:

- The workflow name in the context menu: This option allows you to set when the workflow appears in the context menu. If none of these options are selected, it will appear every time the context menu is displayed.
- When visiting a website: Execute the workflow when you're visiting a website that matches the URL or the RegEx that you input. If you check the "Use regex" checkbox, the value you input will be treated as a RegEx.

## Keyboard Shortcut

Execute the workflow using a keyboard shortcut. You can specify the keyboard shortcut by clicking the record (⏺️) button and pressing the key that you want to use. By default, the shortcut doesn't work when the cursor is on an input element, so to prevent this behavior, you can check the "Active while in input" checkbox.

{% hint style="info" %}The keyboard shortcut only works when you're on a website. If the website URL starts with chrome:// or chrome-extension://, the keyboard shortcut won't work.{% endhint %}

## Trigger Using JS CustomEvent

You can programmatically trigger a workflow using JavaScript CustomEvent(https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent), which you can embed in your website. For example:

```javascript
// Using workflow Id
window.dispatchEvent(new CustomEvent('execuxion:execute-workflow', {
	detail: { id: 'workflow-id' }
}));

// Using workflow publicId
window.dispatchEvent(new CustomEvent('execuxion:execute-workflow', {
	detail: { publicId: 'public-id' }
}));
```

In the `detail` property, you must define the `id` or the `publicId` of the workflow you want to execute. You can define the `publicId` of the workflow in the workflow settings.

And to add variables to that workflow, add a `data` property inside the CustomEvent property:

```javascript
// Using workflow Id
window.dispatchEvent(new CustomEvent('execuxion:execute-workflow', {
	detail: { 
		id: 'workflow-id',
		data: {
			variables: {
				name: 'John Doe',
				search: 'Hello world'
			}
		} 
	}
}));
```

{% hint style="info" %}If the `execuxion:execute-workflow` event is not working, you can replace it with `__execuxionExecuteWorkflow`.{% endhint %}
