The value of a **static** attribute is used as is, without any modification.

An **evaluated** attribute is handled by the FigDice [[Expressions|Expression]] engine, and it is the result of the evaluation that is used as the attribute value. In general, evaluated attributes are FigDice directives (as in [[fig:cond]]).

The third form of attribute is called **ad hoc**: where you should normally use a static attribute, you can still make it contain evaluated parts, which you place between braces `{ }`. The engine evaluates each expression in braces, in order of appearance, and replace the term in the static string with the result of the evaluation, to build up the final attribute value.

~~~~xml
<option
  id="opt_{ position() }_country"
  value="{countryCode}"
  fig:text="countryName" />
~~~~

In this example, the `id` attribute will be rendered into something like `opt_12_country`.<br>
The `value` attribute, which is normally static too (as an non-FigDice, HTML attribute), receives the evaluation of the `countryCode` [[path|Path]].<br>

Ad hoc expressions behave exactly the same as standard FigDice expressions. In particular, you can use built-in functions, user-defined functions, and any path and operator.

The number of evaluated parts in an ad hoc attribute is not limited.

The attributes of `fig:` tags are either static, or evaluated.<br>
The direct parameters in [[macro calls|fig:call]], ie the additional attributes of HTML tags that carry the [[fig:call]] attribute, are evaluated. All other attributes of the document (in particular the usual attributes of legitimate HTML tags) are ad hoc.

As of v3.1.0,in addition to Ad Hoc, a normally static attribute can be an [[Inline Conditional Attribute]].
