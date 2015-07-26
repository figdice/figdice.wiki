When writing a [[Path]], you specify the way to reach the value at a particular sub-key in the [[Universe]]. Each path component, separated by a slash `/`, represents one more level in the depth of the data tree.

Yet sometimes you do not know in advance the name of one key, at template-authoring time, but this key itself is in fact the **result of another expression**.

For these situations you can use a **Dynamic Path Component**, by wrapping up the secondary expression in square braces `[ ]` in your Path:
~~~~
/path/to/[ computed/key ]/data
~~~~

This construct is particularly useful when presenting pivot tables, where you need to nest two loops and the keys of the inner collection come from values in the outer collection.

Dynamic Path Components can contain more dynamic parts themselves.
The number of Dynamic components within a path is not limited.