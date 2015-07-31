#### `fig:filter` Attribute

Use this attribute to invoke a [[Filter]] of your choice on the holding tag. The engine will render the tag sub-tree normally first, and then invokes your class for you to apply any textual transforms.

### Value
_Static_ Name of the [[Filter]] class to invoke.

### Example
FigDice Template:
~~~~xml
<div fig:filter="myapp\AllLinksInCapsFilter">
  ... <a href="#">this should be all caps</a>
</div>
~~~~

Filter class:
~~~~php
    public function transform($buffer)
    {
        return preg_replace( /*capitalize any text inside an <a>...</a> tag */ );
    }
~~~~

### Discussion
See [[Filter]] for more details.