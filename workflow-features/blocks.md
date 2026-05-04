---
title: "Blocks"
description: "Blocks in Execuxion are categorized into six main groups, each serving a specific purpose within a workflow."
---

# Blocks

In Execuxion, blocks are categorized into six main groups, each serving a specific purpose:

1. **General**: These blocks perform general actions in the workflow, such as making HTTP requests or executing other workflows.

2. **Browser**: These blocks are used to control the behavior of the browser.

3. **Web Interaction**: To interact with the active tab of the workflow. Before using blocks in this category, you need to use a New Tab or Active Tab block.

4. **Control Flow**: Add logic and control flow to the workflow.

5. **Online Services**: These blocks integrate with various online services and APIs.

6. **Data**: These blocks are used to modify or manipulate workflow variables or tables.

## Block Settings

Every block comes with a menu and settings that can be configured. Here's what you can do with block settings:

### Menu

- To access the block menu, hover your mouse over a block in the editor canvas, and it will appear on top of the block. The menu allows you to:
  - Delete the block
  - Open the current block settings
  - Move the block to the group of blocks by dragging the provided icon
  - Toggle the block's activation (enable/disable)
  - Run the workflow from the current block
  - Access the block properties (you can also double-click on the block)
  - Right-clicking on the block provides additional menu options.

### Settings

- The Block settings enable you to configure the block's execution, error handling, and appearance:
  - In the "General" section, you can enable Debug mode for some specific blocks like the Click Element block and Forms Block.
  - The "On error" section allows you to control how the block handles errors, with options to enable error handling, retry the block if an error occurs, throw an error, continue the workflow execution, or execute a fallback.
  - You can also insert data into tables or variables.
  - The "Lines" section lets you select lines for customization, add labels to connections, animate connections, and change their colors.

## Selecting Blocks

To select blocks, you can use the following methods:
- Press the Ctrl key and click the block.
- Press the Shift key and drag the cursor to select multiple blocks.

## Connecting Blocks

You can connect blocks to one another using various methods:
- Manually, by dragging the output of one block into the input of another.
- By dropping a block onto the output of another block.
- By clicking the block output and input.
- By dropping a block into another block.
