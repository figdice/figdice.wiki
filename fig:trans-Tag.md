#### `fig:trans` Tag

This tag inserts a translatable string, given the specified key and [[dictionary|Dictionary]].

You can pass parameters by either extended attributes ([[expressions|Expression]]), or [[fig:param]] children.

You can specify an optional `source` language attribute, which will save the engine from attempting to translate if you specified inner content to `fig:trans` in this language (but will still perform the parameter substitution).

In the current version, there is no run-time check to avoid infinite inclusion loops.

### Attributes
`source` : optional, static
The language of the inline content.

`dict` : required, static
The alias of the [[dictionary|Dictionary]], loaded by [[fig:dictionary]] in which to look for the key.

`key` : optional, static
The key for which to search internationalized version in the [[View]]'s target language.
If the key is not specified, the engine will use the inner contents of the `fig:trans` tag as the key.

### Example
~~~~xml
	<fig:trans dict="Errors" key="MINIMUM_CHARS_EXPECTED" source="en" minChars=" 20 " >
		Please enter at least <b>{minChars}</b> characters.
	</fig:trans>
~~~~

### See Also
[[fig:trans|fig: trans-Attribute]] Attribute