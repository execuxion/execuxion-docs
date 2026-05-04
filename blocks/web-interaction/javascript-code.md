---
title: "Javascript Code Block"
description: "Execute your JavaScript code on the website."
---

# Javascript Code Block

Execute your JavaScript code on the website.

**Timeout:** JavaScript code execution timeout, default to 20000ms (20 seconds). If it reaches the timeout, the workflow will continue to execute the next block.

**Execute Every New Tab:** This will execute the JavaScript code every time Execuxion creates a new tab or switches a tab. When this option is enabled, the JavaScript code block no longer requires an active tab to work and built-in functions like `automaRefData`, `automaNextBlock`, etc., will not be available.

**Execution Context:** Refer to: [Javascript Execution Context](https://docs.automa.site/reference/javascript-execution-context.html)

## JavaScript Code

There're several built-in functions that you can call within the code.

### automaNextBlock(data, insert?)

The `automaNextBlock` function is used to instruct the workflow to continue executing the next block.

- **data:** You can use the `data` parameter to insert data into the table. It accepts either an object or an array of objects, and the keys in the object must be defined in the table.

- **insert:** The `insert` parameter controls whether to insert the data into the table and defaults to `true`. Alternatively, you can pass an object with the following optional properties:
  - `insert`: Whether to insert data into the table.
  - `nextBlockId`: A string specifying the ID of the next block to navigate to.
  - `replaceTable`: Replace the workflow table values with those passed in the first parameter.

**Examples:**

```javascript
// Insert data into the table
automaNextBlock({ title: 'Something', count: 200 });

// Alternatively, insert an array of objects
automaNextBlock([{ title: 'Foo', count: 300 }, { title: 'Bar', count: 200 }])

// Continue execution to a specific block by providing nextBlockId
automaNextBlock({ title: 'Hello' }, { nextBlockId: '4dxcxa3' })
```

This function allows you to control the workflow and manipulate the data that gets inserted into the table as you move to the next block.

### automaSetVariable(name, value)

The `automaSetVariable` function is used to set the value of workflow variables.

- **name:** The name of the variable you want to set.

- **value:** The value you want to assign to the variable. It can be a string, an array, an object, or any valid data type.

**Examples:**

```javascript
// Set a variable with a string value
automaSetVariable('name', 'John Doe');

// Set a variable with an array value
automaSetVariable('prices', [200, 1000, 4000, 900, 200]);

// Set a variable with an object value
automaSetVariable('profile', { firstName: 'John', lastName: 'Doe' });
```

This function allows you to define and assign values to workflow variables, making it possible to work with dynamic data in your workflow.

### automaRefData(keyword, path)

The `automaRefData` function is used to access workflow data, including tables, variables, and more.

- **keyword:** The keyword that specifies the type of data you want to access, such as 'table,' 'globalData,' 'loopData,' or 'variables.'

- **path:** The path or key to the specific data you want to retrieve. This can include row indices, column names, or variable names, depending on the data type you're accessing.

**Examples:**

```javascript
// Get the first row of the table
const firstRow = automaRefData('table', '0');

// Get the last row of the table
const lastRow = automaRefData('table', '$last');

// Get the "name" column on the first row of the table
const nameOnFirstRow = automaRefData('table', '0.name');

// Get the global data of the workflow
const globalData = automaRefData('globalData');

// Get the iteration data of the loop data block
const loopData = automaRefData('loopData', 'loopId');

// Get the value of the "text" variable
const textValue = automaRefData('variables', 'text');
```

The `automaRefData` function provides a way to access and retrieve specific data within your workflow, making it versatile for working with various data sources.

### automaFetch(type, resource)

The `automaFetch` function is used to make an HTTP request in the app background, helping to avoid Cross-Origin Resource Sharing (CORS) issues.

- **type:** The response type of the request, which can be one of two values: 'text' or 'json'. This determines the format of the response.

- **resource:** The resource you want to fetch, specified as an object containing properties like 'url,' 'method,' and 'body' for the HTTP request.

**Examples:**

```javascript
// Make an HTTP request to fetch JSON data
automaFetch('json', { url: 'https://api.example.com' }).then((result) => {
    console.log(result);
})

// Make an HTTP POST request with JSON data
automaFetch('json', {
    url: 'https://api.example.com',
    method: 'POST',
    body: JSON.stringify({
        title: 'Hello world',
    }),
})
```

The `automaFetch` function is particularly useful for making requests in the app background and is capable of handling various HTTP methods and response types, ensuring smooth interactions with remote resources.

### automaResetTimeout()

The `automaResetTimeout` function is used to reset the execution timeout.

## Preload Script

The "Preload Script" feature allows you to load a JavaScript file before executing the JavaScript code in your workflow. This is helpful when you need to include external scripts for your automation.

- **URL:** You specify the URL of the JavaScript file that you want to load in this field. The specified script will be loaded and available for use in your automation.

These functionalities are useful for managing the execution of your workflows and integrating external scripts seamlessly into your automation processes.
