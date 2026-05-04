---
title: "Functions"
description: "Reference list of built-in functions available in Execuxion expressions, all prefixed with $."
---

# Functions

All built-in functions always start with the prefix `$`, for example, `$funcName(param);`. Here is a reference list of available functions in Execuxion.

## $date(date, dateFormat?)

Get or format a date. This function takes two parameters, with the second parameter being optional.

If you want to format the current date, you can directly pass the `dateFormat` as the first parameter, like `{{ $date('DD-MMMM-YYYY') }}`, and the output would be `14-January-2022`. You can find all available date formats on the day.js(https://day.js.org/docs/en/display/format#list-of-all-available-formats) page.

For the `date` parameter, see the valid date formats on the MDN page.

### Examples

- `$date("DD MMMM YYYY")` returns `14 January 2022`
- `$date("DD-MM-YYYY, hh:mm A")` returns `14-01-2022, 02:24 PM`
- `$date("relative")` returns `A few seconds ago`
- `$date("timestamp")` returns `1651118110948`

You can also provide a specific date as the first parameter:

- `$date("2005-06-07", "DD MMMM YYYY")` returns `07 June 2005`
- `$date("1977-04-01T14:00:30", "DD-MM-YYYY, hh:mm A")` returns `01-04-1977, 02:00 PM`
- `$date("14 January 2021", "relative")` returns `A year ago`
- `$date("14 January 2021", "timestamp")` returns `1610553600000`

## $randint(min?, max?)

Generate a random number. You can change the range of the random number by inputting the `min` and `max` parameters.

### Examples

- `$randint()` returns a random number, for example, `30`
- `$randint()` returns a random number, for example, `14`

- `$randint(0, 10)` returns a random number within the specified range, for example, `4`
- `$randint(0, 10)` returns a random number within the specified range, for example, `7`

## $getLength(str)

Get the length of a string or array.

### Examples

- `$getLength("testing")` returns the length of the string, for example, `7`

- `$getLength([table])` returns the length of an array or table, for example, `14`

- `$getLength([table.1.text])` returns the length of the "text" column on the second row, for example, `5`

## $randData(expression)

A function to generate random data based on the provided expression. Supported expressions include:

- `?l`: lowercase letter
- `?u`: uppercase letter
- `?d`: digit
- `?f`: uppercase letter + lowercase letter
- `?s`: symbol
- `?m`: uppercase letter + digit
- `?n`: lowercase letter + digit
- `?a`: any character

You can combine these expressions to create custom random data. For example, `$randData("?d?d")` generates a random digit, such as `89`, and `$randData("?d?u?s?l?l?s?a?m")` generates a random sequence like `4C%ee^MF9`.

### Examples

- `$randData("?d?d")` generates `89`.

- `$randData("?l?l?l?d?d@gmail.com")` generates `wal29@gmail.com`.

- `$randData("?d?u?s?l?l?s?a?m")` generates `4C%ee^MF9`.

## $multiply(value, multiplyBy)

This function is used to multiply a given value by another value.

### Examples

- `$multiply(5, 2)` multiplies `5` by `2`, resulting in `10`.

- `$multiply([variables.variableName], 0.3)` multiplies the value stored in `variables.variableName` by `0.3`, for example, resulting in `20.7`.

## $increment(value, incrementBy)

This function is used to increment a given value by another value.

### Examples

- `$increment(10, 2)` increments `10` by `2`, resulting in `12`.

- `$increment(72, 2)` increments `72` by `2`, resulting in `74`.

## $divide(value, incrementBy)

This function is used to divide a given value by another value.

### Examples

- `$divide(22, 7)` divides `22` by `7`, resulting in approximately `3.142857142857143`.

- `$divide(10, 2)` divides `10` by `2`, resulting in `5`.

## $subtract(value, incrementBy)

This function is used to subtract a given value by another value.

### Examples

- `$subtract(80, 7)` subtracts `7` from `80`, resulting in `73`.

- `$subtract(11, 2)` subtracts `2` from `11`, resulting in `9`.

## $replace(value, search, replace)

This function is used to replace a specific string search within the given value with another replacement string.

### Examples

- `$replace("hello world!", "world", "everyone")` replaces the string "world" with "everyone" in the text, resulting in "hello everyone!"

- `$replace("hello world!", "hello", "hi")` replaces the string "hello" with "hi" in the text, resulting in "hi world!"

## $toLowerCase(value)

This function is used to convert a given value to lowercase.

### Examples

- `$toLowerCase("HELLO WORLD!")` converts the text "HELLO WORLD!" to "hello world!".

- `$toLowerCase("hELLO wORLD!")` converts the text "hELLO wORLD!" to "hello world!".

## $toUpperCase(value)

This function is used to convert a given value to uppercase.

### Examples

- `$toUpperCase("hello world!")` converts the text "hello world!" to "HELLO WORLD!".

- `$toUpperCase("hELLO wORLD!")` converts the text "hELLO wORLD!" to "HELLO WORLD!".

## $modulo(num, divisor)

This function calculates the remainder or signed remainder of a division between a number and a divisor.

### Examples

- `$modulo(13, 5)` calculates the remainder when dividing 13 by 5, resulting in 3.

- `$modulo(-13, 5)` calculates the signed remainder when dividing -13 by 5, resulting in -3.

- `$modulo(4, 2)` calculates the remainder when dividing 4 by 2, resulting in 0.

- `$modulo(-4, 2)` calculates the signed remainder when dividing -4 by 2, resulting in -0 (which is equivalent to 0).

## $filter(data, syntax)

This function allows you to filter and query a JavaScript object using JSONPath syntax. Execuxion uses the JSONPath library for querying.

**Parameters:**

- `data`: The JavaScript object to query.
- `syntax`: The JSONPath syntax for filtering. (here's the documentation for JSONPath https://github.com/dchester/jsonpath#jsonpath-syntax)

### Examples

Suppose you have a variable named `colors` with the following values:

```json
[
	{ color: "red", value: "#f00" },
	{ color: "green", value: "#0f0" },
	{ color: "blue", value: "#00f" },
	{ color: "cyan", value: "#0ff" },
	{ color: "magenta", value: "#f0f" },
	{ color: "yellow", value: "#ff0" },
	{ color: "black", value: "#000" }
]
```

You can use the `$filter` function to extract specific data from this variable using JSONPath:

- `{{ $filter([variables.colors], "$..color") }}` returns `['red', 'green', 'blue', 'cyan', 'magenta', 'yellow', 'black']`.

- `{{ $filter([variables.colors], "$..value") }}` returns `['#f00', '#0f0', '#00f', '#0ff', '#f0f', '#ff0', '#000']`.

You can also use JS Expressions to achieve the same results:

- `!!{{ $filter(variables.colors, "$..color") }}` returns `['red', 'green', 'blue', 'cyan', 'magenta', 'yellow', 'black']`.

- `!!{{ $filter(variables.colors, "$..value") }}` returns `['#f00', '#0f0', '#00f', '#0ff', '#f0f', '#ff0', '#000']`.

## $stringify(value)

This function is used to convert a JavaScript value into a JSON string.
