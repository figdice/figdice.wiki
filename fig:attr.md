#### `fig:attr` Tag

Attaches a dynamic or conditional attribute to the parent tag.

Sometimes (well, often in fact) your tags must hold some attributes only under certain conditions. Although you could give them a dynamic value using `{ }` brackets, it is not enough to decide dynamically whether to show them at all.

The `fig:attr` directive is a non-rendered tag that you place right below a parent tag (ie. immediate child). You specify an attribute name and a value, which will render at the container tag's level. And, because `fig:attr` is a tag, you can associate to it a [[fig:cond]] attribute.

### Attributes
`name` : required, static.
The attribute name in the container tag.

`value` : optional, evaluated.
The dynamic value that you want for your attribute. Notice that, because it is evaluated, if you want to render a string literal as the attribute value, you must enclose it in `' '` single-quotes.
If you don't specify a `value`, the inner contents of the `<fig:attr>` tag is rendered as the attribute's value.

`flag` : optional, evaluated.
If you need an attribute without a value, and without even the equal sign, you can specify the `flag="true"` option.

### Example
~~~~xml
<div>
	<fig:attr name="class" value=" 'success' "  fig:cond="someCond == true" />
</div>
~~~~

renders: (provided that `someCond` evaluates to `true`)

~~~~html
<div class="success">
</div>
~~~~


Or, when using the `flag` indicator:

~~~~xml
<input name="firstname" type="text" fig:void="true">
    <fig:attr name="required" flag="true"/>
</input>
~~~~

gives:

~~~~html
<input name="firstname" type"text" required>
~~~~
