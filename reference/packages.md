---
title: "Packages"
description: "Encapsulate one or more blocks into reusable Packages that can be shared across Execuxion workflows."
---

# Packages

Packages are a feature in Execuxion

Packages, previously known as block folders, are a way to encapsulate one or more blocks, making them reusable across workflows. For example, if you have a set of email-related blocks and wish to use them in another workflow, creating a package is more efficient than copying and pasting.

- **Creating a Package:**
  There are two ways to create a package:
    - **From Workflow Editor:** Select the blocks, right-click, and choose "Set as package."
    - **From Package Page:** Navigate to the packages page, click "New package," and provide a name and description.

- **Editing a Package:**
  To edit a package, go to the packages page, select the package, and edit it similarly to a workflow. Note that a package doesn't have tables and global data.

- **Set Package as Block:**
  When a package is set as a block, it's treated as such when used inside a workflow. Enable this option in the package settings.

- **Block Inputs & Outputs:**
  Define inputs and outputs by right-clicking on a block's input or output in the package and selecting whether to set it as the package block input or output. You'll see these inputs and outputs when using the package block in a workflow. When you connect a block to a package block input, Execuxion will start execution from the specified input block in the package.
