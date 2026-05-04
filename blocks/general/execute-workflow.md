---
title: "Execute Workflow"
description: "Run another workflow from inside the current workflow, optionally passing variables and global data."
---

# Execute Workflow

The "Execute Workflow" block allows you to execute another workflow within your current workflow. Here are the key components of this block:

## Select Workflow

Choose the workflow you want to execute from your existing workflows.

## Global Data

You can choose to overwrite the Global Data of the selected workflow with the data from your current workflow.

## Execute Id

This is an identifier you can use to access the executed workflow inside expressions. For example, if you set the Execute Id to "myExecution," you can access the executed workflow's table and variables as follows:

```
{{ workflow.myExecution.table }}
```

Replace "myExecution" with the Execute Id you've defined.

## Insert All Current Workflow Variables

You can choose to insert all variables from the current workflow into the workflow that will be executed.

## Insert Current Workflow Variables

If you only want to insert specific variables from the current workflow into the workflow that will be executed, you can list them and separate them by commas.

Please ensure to write in English language.
