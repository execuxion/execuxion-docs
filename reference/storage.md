---
title: "Storage"
description: "Persistent storage for tables, variables, and credentials shared across Execuxion workflows."
---

# Storage

The storage is a space used to store persistent data for tables and variables. is a feature in Execuxion

- **Tables:**
  To add a table to the storage, click the "Add table" button. Define the name and columns for the table. To use the table in a workflow, open the workflow table and click the "connect to a storage table" button.

  ![Adding Storage Table](image-link-to-add-storage-table)

  ![Connecting Storage Table](image-link-to-connect-storage-table)

  {% hint style="info" %}Learn more about tables on the Table page.{% endhint %}

- **Variables:**
  You can add a variable from the variables page in the storage or from a workflow. Every variable's name in storage must start with a double dollar sign ($$) to differentiate it from a workflow variable. For example, when adding or updating a variable from a block.

$$email

  Access the variable in a block like this:

{{ variables@$$email }}

  {% hint style="info" %}Learn more about variables on the Variable page.{% endhint %}

- **Credentials:**
  This section is used to store encrypted credentials. Once added, you can access these credentials in a workflow using the `secrets` keyword inside the mustache tag. For example: `{{ secrets@credentialName }}`.
