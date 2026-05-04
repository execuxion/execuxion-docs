---
title: "Workflow Parameters"
description: "Workflow parameters let you define dynamic values that can be input each time you run a workflow."
---

# Workflow Parameters

Workflow parameters in Execuxion allow you to define dynamic values that can be input every time you run a workflow. This is particularly useful when you have a workflow that performs repetitive tasks, but with different input values on each run. Instead of manually editing the workflow to change these values, you can add parameters to make the workflow more flexible.

## Adding a Parameter

To add a parameter to your workflow, follow these steps:

1. Open the workflow you want to add a parameter to.

2. Click the edit button on the Trigger block. This block is where you can specify the parameters for your workflow.

3. In the Trigger block editor, click the "Parameters" button.

4. Next, click the "Add parameter" button. This is where you define the parameter details.

## Defining Parameter Details

When adding a parameter, you have several options to define its behavior:

- **Parameter Name:** You can provide a name for the parameter that describes its purpose, such as "keyword."

- **Parameter Type:** You can specify the type of the parameter. For example, it could be a text field, a number, or another data type, depending on your needs.

- **Default Value:** You can set a default value for the parameter. This value will be used if you don't provide a specific input when running the workflow.

## Using Parameters

When you run the workflow, a popup will appear, prompting you to input the value for the parameter. This input value will be used as the dynamic data in your workflow.

These parameters are inserted as variables in the workflow, and the variable name matches the parameter name you defined. For instance, if you created a "keyword" parameter, you can access its value within your workflow using a mustache tag, like this: `{{ variables.keyword }}`.
