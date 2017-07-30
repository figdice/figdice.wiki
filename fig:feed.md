#### `fig:feed` Tag

It is with this tag that the template invokes a Data Provider ([[Feed]]).
The system instantiates the Feed object given its class name, specified in the `class` attribute.
For more information on loading and instantiation of the provider, see classes: [\figdice\Feed](../blob/3.x/src/figdice/Feed.php) and [\figdice\FeedFactory](../blob/3.x/src/figdice/FeedFactory.php).

The result of the call to the provider object is added to the [[Universe]] of data, as a root branch with name specified in the `target` attribute.

All other attributes of tag fig:feed are passed as parameters to the Feed object.

### Attributes
`class` : required, static
>The fully qualified name of the class to invoke. Alternately, you could specify any conventional string that one of your registered FeedFactory instances know to handle.

`target` : optional static
>The root name by which the loaded data become accessible to the template. The data remain available in the rest of the template execution, immediately after the `fig:feed` tag.
If the root name already exists in the [[Universe]], its contents is replaced.
If the target attribute is omitted, the result of the feed is not captured, but the instance is still executed.

`(any additional attribute)` : optional evaluated
>All other attributes are evaluated and then passed as parameters to the \figdice\Feed object. See the corresponding section for more details on how to retrieve the parameters from within the Feed.
Attention: these additional attributes are evaluated, which means that they are expressions. Therefore, although you can pass numeric literals directly, you should be advised that if you wish to pass string literals they should be wrapped up in single-quotes.

### Example
~~~~xml
<fig:feed class="myapp\userdata\UserFeed" target="user" userID="12" />
~~~~