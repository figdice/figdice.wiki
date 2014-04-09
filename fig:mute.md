#### `fig:mute` Attribute

This attribute lets you specify whether the envelope of the holding tag must be rendered or ignored.
The inner contents of the tag are always rendered: only the rendering of the tag itself, with all its attributes, is controlled by `fig:mute`. The value of `fig:mute` is an [[expression]] evaluating to true or false.

### Value
[[Expression]].
If evaluating to **true**, the engine will only produce the inner contents of the tag, omitting the tag itself and its attributes.
If **false**, the outer tag is output, with all its attributes.

### Example
FigDice Template:
~~~~xml
<!-- This div is mute -->
<div fig:mute="true" id="div1" >
  <span>Hello</span>
</div>
<!-- This one is said -->
<div fig:mute="2 * 0" id="div2" > <span>World</span> </div>
~~~~
			
Result
~~~~xml
  <span>Hello</span>

<div id="div2"> <span>World</span> </div>
~~~~			