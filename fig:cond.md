#### `fig:cond` Attribute

This attribute acts like the `if` statement of the C language.

The value of the attribute is an [[Expression]] which, if evaluated to *false*, discards the tag and all its contents.

### Value
[[Expression]].
If evaluating to **true**: indicates that the tag should be rendered with all its contents.
If **false**, the engine skips the tag and all its contents, including active directives such as [[fig:feed]] or [[fig:include]].

### Example
~~~~xml
<div>
mpty </span>
	<span fig:cond="/data == 12"> Will show only if /data equals 12! </span>
</div>
~~~~