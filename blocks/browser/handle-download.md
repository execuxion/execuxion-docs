---
title: "Handle Download Block"
description: "Wait for a download to complete, rename the file, resolve conflicts, and capture the saved path."
---

# Handle Download Block

- **Timeout**: Set the duration for which the workflow will wait for the downloaded file to complete. The default is 20,000 milliseconds (20 seconds). If the timeout is reached, the workflow will continue to the next block.

- **Download ID**: Specify the ID of the download item to handle.

- **File Name**: Enter the desired filename for the downloaded file. If you wish to keep the original filename, leave this input blank.

- **On Conflict**: This option specifies what to do if the name of the downloaded file conflicts with an existing file. You have three choices:
  - "uniquify": The browser will modify the filename to make it unique.
  - "overwrite": The browser will overwrite the old file with the newly-downloaded file.
  - "prompt": The browser will prompt the user to choose whether to uniquify or overwrite the file.

- **Wait for the File to be Downloaded**: This option makes the workflow wait for the file to be completely downloaded before proceeding to the next block.

- **Assign to Variable**: You can choose whether to assign the file path of the downloaded file to a variable.

- **Variable Name**: If you select "Assign to Variable," provide the name of the variable to which the file path will be assigned.

- **Insert to Table**: You can choose whether to insert the file path into a table.

- **Select Column**: If you select "Insert to Table," specify the column where the file path will be inserted.
