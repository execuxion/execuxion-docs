---
title: "Wait Connections Block"
description: "Wait for parallel or branched flows to finish before continuing the workflow."
---

# Wait Connections Block

The "Wait Connections Block" is used in workflows where multiple blocks are executed in parallel or have branched flows. It allows you to ensure that all the blocks connected to this block have finished execution before proceeding to the next block in your workflow.

Here are the key features of the "Wait Connections Block":

1. **Timeout (milliseconds):** You can set a specific time limit (in milliseconds) for how long this block should wait for all connected flows to finish. The default timeout is 10,000 milliseconds (10 seconds). If the specified timeout is reached and not all flows have finished, the workflow will continue to the next block.

2. **Only Continue a Specific Flow:** When you have a branched workflow (where different blocks execute in parallel), Execuxion creates a new "Worker" for each branch. By enabling this option, you can choose to continue only a specific flow while the other flows remain waiting. This helps prevent multiple executions of the same block.

   ![Branched Workflow](https://example.com/branched_workflow.png)

   In the above image, you can see that the "Wait Connections Block" is used to control which branch should continue executing. Enabling the "Only Continue a Specific Flow" option allows you to select the specific flow you want to proceed.

This block is particularly useful for managing complex workflows with parallel execution paths, ensuring that all parallel tasks are completed before moving on.

If you have any more questions or need further clarification, please feel free to ask.
