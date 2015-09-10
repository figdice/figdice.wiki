A Filter is a component that you can use to post-process the rendered form of a tag. You invoke the filter on any tag of your template, with [[fig:filter]] attribute:

~~~~xml
<div fig:filter="\yourapp\filters\WordCountFilter">
    ...
</div>
~~~~

The above example will render the `<div>` normally, but then as soon as its output is ready, it will invoke your class `\yourapp\filters\WordCountFilter`, which implements `\figdice\Filter`, to give you an opportunity to transform the text to display or do any other treatment of your choice.

The engine first calculates the rendering of the tag with its attributes and descendants, and then passes to the Filter the resulting outer HTML. The Filter responds with an altered version of the input.

In particular, you can also use a Filter to modify static HTML content, or to capture portions of your document for any use that suits you.

See [Filter.php](../blob/master/src/figdice/Filter.php) interface.
