---
title: "HTTP Request Block"
description: "Make HTTP requests with custom headers, body, and response handling inside a workflow."
---

# HTTP Request Block

This block allows you to make an HTTP Request. Here's what you can configure:

- **Method:** Specify the request's method (GET, POST, etc.).
- **URL:** Enter the URL of the request.
- **Content type:** Define the Content-Type(https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type) header for the request.
- **Headers:** Add any headers(https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) required for the request.
- **Body:** Provide the payload for the request.
- **Fallback:** Specify what should be executed when the HTTP request fails or encounters an error.

## Response

This section deals with handling the response of the request:

- **Response type:** Choose the type of response, with JSON being the default.
- **Data path:** Specify the dot notation to access data within the response. For example, if the response contains the following data:

```json
{
	"status": 200,
	"data": {
		"name": "Prices",
		"values": [
			{ "id": 1, "value": 4000 },
			{ "id": 2, "value": 24000 }
		]
	}
}
```

You can access the "values" array by writing "data.values" as the path. To get the value of the first item in the "values" array, use "data.values.0."

**Info:** You can input "$response" if you want to access all the HTTP Response data, including fields like status, statusText, and the entire response data.

- **Assign to variable:** Decide whether to assign the value to a variable or not.
- **Variable name:** Specify the name of the variable to store the response value.
- **Insert to table:** Choose whether to insert the value into a table.
- **Select column:** Define the column in which the value will be inserted.

## Form Data

When using the "multipart/form-data" as the header, the request body is sent as FormData(https://developer.mozilla.org/en-US/docs/Web/API/FormData). In this case, you must follow this format when writing the body:

```json
[
	["name", "value"],
	["name 2", "value 2"]
]
```

In the "value" field, you can write the absolute path of a file on your local computer or the URL of the file you want to upload. For example:

```json
[
	["audio", "C:\\Downloads\\files\\music.mp3"],
	["image", "https://example.com/image.png"]
]
```

## Writing Expressions Inside the Body

When writing expressions inside the body to access data like variables or tables, consider the following rules to ensure the body is valid JSON and to avoid the "Content body is not valid JSON" error:

- **String value:** If the value you're referencing is a string, wrap the mustache tag inside double-quotes. For example:

```json
{
	"name": "{{variables.name}}",
	"email": "{{variables.email}}"
}
```

- **Multiline string value:** If the value contains a string with a new line, add an exclamation mark "!" before writing the keyword of the data. For example:

```json
{
	"longText": {{!variables.article}}
}
```

**Info:** These rules are not required when using JavaScript Expressions.

- **Other values:** If the value you're referencing is an object, array, or similar data, you can directly write the mustache tag inside the body. For example:

```json
{
	"profile": {{variables.userProfile}}, // { name: 'John Doe', email: 'john@example.com' }
	"stats": {{variables.stats}} // [10, 200, 87, 21]
}
```

If you're using JavaScript Expressions, wrap the expression inside the `$stringify` function:

```json
{
	"profile": {{$stringify(variables.userProfile)}},
	"stats": {{$stringify(variables.stats)}}
}
```
