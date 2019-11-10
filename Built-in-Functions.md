In the FigDice [[Expression]] language you can call functions, using a syntax similar to that of the C language.

All the arguments are Expressions. Depending on the function's semantic, they can be of various types: strings, numeric, boolean, or even data collections or XML nodes.

During a function call, all the arguments are evaluated beforehand, and then passed to the function.

Functions names are case-sensitive.

In addition to the Built-in Functions, you can develop your own [[User-defined Functions]] using the provided API.

The built-in functions are described in the following tables.

### Functions operating on collections
| Function | Description |
|----|---|
**count** ( `<indexed array>` ) | Returns the number of items in the specified collection.
**countif** ( `<indexed array>` ) | Returns the number of items in the specified collection, or empty string if the count is 0.
**sum** ( `<indexed array of numbers>` ) | Returns the sum of the numbers in the array.
**sum** ( `<array>/<common property>` ) | If you have an array of objects with a common property which you wish to sum up, you can use the sum( ) function, specifying the array slash the property. Those objects which don't have the prop, or whose said prop is not a number, won't be taken into account in the summation. See commit [6449282](https://github.com/gabrielzerbib/figdice/commit/6449282afe4340c8c6e4ab18b2a027cbbaaee5cd) for details.

### Functions operating on iterations

These functions do not have any arguments. They can only be called within a fig:walk loop.
They run on the current item of the iteration, and there is no way to call these functions on outer loops' items from within a nested loop.

In nested loops, if you need to use iteration functions on outer loop's items, you must capture their values using [[fig:mount]].

| Function | Description |
|----|---|
**even** () | Returns true when the 1-based position of the current iteration is an even number.<br>Returns false otherwise. |
**first** () | Returns true at the first iteration of a loop.<br>Returns false in all other iterations.
**key** () | When the loop is running on an associative array, returns the key of the current item.
**last** () | Returns true at the last iteration of a loop.<br>Returns false in all other iterations.<br>Equivalent to: `not( first() )`
**odd** () | Returns true when the 1-based position of the current iteration is an odd number.<br>Returns false otherwise.<br>Equivalent to: `not( even() )`
**position** () | Returns the current 1-based index of the running iteration.

### Functions operating on scalar values
| Function | Description |
|----|---|---|
**const** ( `expression` ) | Looks up the PHP const value defined by the specified name, and returns its value.<br>The lookup is guarded: an undefined const will not cause failure (but returns false instead).<br><br>Class consts can be looked up with the scope operator `::`, as in:<br>`const ( 'MyClass::MYCONST' )`<br>The mechanism of evaluation of the literal outcome of the expression, as being the name of a constant, is highly language-dependent.<br>**Caveat:** In a FigDice string literal, the backslash `\` is the escape character for the single-quote `'`. In order to input a backslash character, you must escape it, thus double the `\\`. Therefore, when you need to use a namespaced class' const, you have to double all the namespace-component-separators.<br>*Example:* ` const('\\my\\package\\MyClass::MYCONST') `
**default** ( `tentativeExpression`, `defaultValue` ) | Use the specified `tentativeExpression`, unless it evaluates to false (if the [[path]] does not exists, for example), in which case use the `defaultValue` instead.
**format_number** (`number` [, `decimals` [, `decPoint` [, `thousandSep` ]]] ) | Returns a numeric value formatted with the specified number of decimal digits, symbol for decimal point, and symbol for thousands separator.<br>The first argument is mandatory, the others are optional.<br><br>`decimals` defaults to 2.<br>`decPoint` defaults to comma ','.<br>`thousandSep` defaults to space ' '.
**format_timestamp** |  | 
**GET** ( `string` ) | Returns the value of the specified URL parameter from the HTTP GET request.<br>Returns empty if the parameter does not exist.
**htmlentities** ( `string` ) | Returns the escaped version of the parameter, by converting all applicable characters to HTML entities.
**if**  ( `condition`, `thenExpression`, `elseExpression` ) | This function acts as the ternary operator. If `condition` is true, returns `thenExpression`. If false, returns `elseExpression`.
**not** ( `expression` ) | This function is the logical Not operation. It evaluates the logical expression and returns it negation.
**php** ( `funcName` [, `arguments...` ] ) | Executes an arbitrary PHP function, given its name. All the remaining arguments are evaluated by FigDice and their result passed to the PHP function.
**range** ( `n` ) | Returns an array of n elements with numbers from 1 to n. Useful to make simple "for" loops in your templates. | 
**substr** ( `string`, `start` [, `length` ] ) | Your usual substring function. `start` is zero-based. If `length` is omitted, the function returns the right part of the `string`. | 


### XML-related Functions
| Function | Description |
|----|---|
**xml** ( `complex data` ) | This function is a bit special: it expects an XML node as parameter, and returns a handle on the underlying XML structure, to be used with `xpath`.<br>The primary usage of the `xml` function, is when you need to pass complex XML data to a macro, or when you need to process some parts of your own template in a programmatic way.<br><br>It is necessary to capture the result of this function in a variable, via the fig:mount directive.<br><br>**Caveat:** The `xml` function wraps automatically your XML data in a `<xml>` root tag. You must take it into account in your `xpath` strings.| 
**xpath** ( `xml handle`, `xpath string`, [ `context` ] ) | Performs XPath search on the specified XML handle (the return value of the `xml` function).<br><br>Depending on the XPath string you provide, this function can return either a scalar value, or anoter piece of complexe data (a collection of XML nodes), which you can capture again (with `fig:mount`) and use as the optional `context` in subsequent calls to `xpath`.| 