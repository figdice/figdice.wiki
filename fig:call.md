#### `fig:call` attribute

This is the calling directive for invoking a [[macro|fig:macro]].


~~~~xml
<dummy fig:call="MyMacro" param1="..." .../>
~~~~

A `fig:call` directive voids the holding tag and its contents: it does not appear in the rendered result. Therefore, it is meaningless to place content inside a tag with the `fig:call` attribute.
A tag with `fig:call` attribute is likely to be auto-closed, but for [[fig:param]] children.

### Value
**static**: the name of the macro to invoke.

### Discussion

If the specified macro is not yet defined when the engine processes the `fig:call`, the call is ignored and does not produce any result.


#### Context of execution


#### Macro parameters


### Examples
