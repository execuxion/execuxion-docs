---
title: "Variables"
description: "Variables let you store and access values throughout an Execuxion workflow with optional prefixes for storage and arrays."
---

# Variables

Variables play a crucial role in Execuxion workflows by allowing you to store and access values throughout the entire workflow. They serve as containers for data, making it easy to manipulate and reuse information acquired during the automation process.

## Variable Name

When naming a variable in Execuxion, you have the freedom to choose any name that suits your needs. However, it's recommended to avoid including spaces, the "@" symbol, or brackets ("[]") in the variable name. This helps ensure that you can seamlessly access the variable within mustache tags, which are used to reference variables within blocks.

## Variable Prefix

Execuxion employs prefixes or symbols in the names of variables or commands to convey specific functions or purposes. Two common prefixes are:

- **$$ Prefix:** Variables with the "$$" prefix signify that the variable is stored in the storage. This means the variable's value can be set, accessed, or shared across different parts of your workflow.

  *Example: $$variableName*

  (For more information, you can refer to the "Storage" section within Execuxion.)

- **$push Prefix:** When you use the "$push:" prefix, you're essentially instructing Execuxion to treat the variable as an array. This prefix is particularly useful when you want to convert a variable's data type into an array. If the variable already contains a value, that value becomes the first item in the newly created array. Moreover, when you assign a new value to the variable, instead of replacing the existing value, Execuxion appends the new value to the array.

  To illustrate this with an example, let's say you're iterating through elements in a workflow. During each iteration, you extract the text from an element using the "Get Text" block and wish to store that text in a variable. You can create a variable with the "$push:" prefix, such as "$push:texts". Here's what happens:

  - On the first iteration, the "texts" variable value becomes ["Text 1"].
  - On the second iteration, it becomes ["Text 2"], and this pattern continues for subsequent iterations.

This comprehensive explanation outlines the critical role of variables in Execuxion and provides insights into naming conventions and prefixes used to manage and manipulate data efficiently within your workflows.
