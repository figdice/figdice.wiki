A Filter is a component that you can use to post-process the rendered form of a tag. You invoke the filter on any tag of your template, with [[fig:filter]] attribute:

~~~~xml
<div fig:filter="\yourapp\filters\WordCountFilter">
    ...
</div>
~~~~

The above example will render the `<div>` normally, but then as soon as its output is ready, it will invoke your class `\yourapp\filters\WordCountFilter`, which implements `\figdice\Filter`, to give you an opportunity to transform the text to display or do any other treatment of your choice.

See [Filter.php](../blob/master/src/figdice/Filter.php) interface.
