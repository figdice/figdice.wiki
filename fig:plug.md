#### `fig:plug` Attribute

Provides content for an already defined [[fig:slot]].

### Value
The name of the placeholder.


### Discussion
Invoking `fig:plug` for a non-existing slot, has no effect. The directive is then simply ignored.

The location of your `fig:plug` call has no consequence: the slot that is being populated, remains at the location where it was declared.

When you plug something into a slot, the complete `fig:plug` node is used: its rendered contents, and its envelope tag and rendered attributes.

#### Context of execution
*Since version 2.3*

`fig:plug`s are rendered in the context of their actual location (loop iterations, available [[Universe]] data, etc.)
The produced result is injected into the corresponding [[slots|fig:slot]] at the end of the template's rendering life-cycle, but the contents of each plug were calculated in place.

*Prior to 2.3*

The rendering of a `fig:plug`is done at the very end of the rendering process. It takes place in the global [[context|Iterations-and-Context]], not in that of the corresponding slot. The [[Universe]] available to the engine when rendering a `fig:plug` contains everything that has been [[mounted|fig:feed]] by the time the engine reaches the end of the template.

If you wish to obtain the pre-2.3 behaviour with a more recent version of FigDice library, you can use an option at [[View]] construction time:

~~~~php
$view = new View([View::GLOBAL_PLUGS]);
~~~~


#### Append or replace

By default, a `fig:plug` replaces (overwrites) the [[fig:slot]]'s default or previous content. If you use several `fig:plug` directives for the same plug name, only the last one (during the rendering flow) ends up in the slot.
You can modify this behavior with the help of the [[fig:append]] flag, by specifying `fig:append="true"` next to the `fig:plug` attribute. In this case, the previous contents in the slot are kept, and your plug call concatenates new content to the previous one.

### Examples

~~~~xml
<head>

  <!-- Provide a placeholder for page-specific styles inside the head section -->
  <!-- This placeholder contains some default styles which are to be overwritten
       by subsequent fig:plug calls. -->
  <style fig:slot="styleSlot">
    body { background-color: white; }
  </style>
</head>
~~~~

If nothing is plugged in `styleSlot`, the document will contain the above `<style>` section in its `<head>`.

Let's push some page-specific styles later on, anywhere in the template (and/or included templates):

~~~~xml
<style fig:plug="styleSlot">
  body { background-color: silver; }
</style>
~~~~

Then the resulting `<head>` section will no longer contain the default style section, but rather this one above.


Now, suppose that you want to aggregate several style sections: you can turn on the `fig:append` flag on the plug:

~~~~xml
<style fig:plug="styleSlot" fig:append="true">
  li { color: red; }
</style>
~~~~

In this case, the resulting `<head>` section becomes:

~~~~html
<head>
  <style>
    body { background-color: silver; }
  </style>
  <style>
    li { color: red; }
  </style>
</head>
~~~~

Note that this creates **two** `<style>` sections inside the `<head>` node, because the two plugs are on a visible `<style>` envelope. At each `fig:plug` invocation, the full contents (including envelope and attributes) are used.

If you wish to obtain the following result, by using several appending plugs:

~~~~html
<head>
  <style>
    body { background-color: silver; } /*will always be here*/
    li { color: red; }
    a { color: pink; }
  </style>
</head>
~~~~

you can use this construct:

~~~~xml
<head>
  <style>
    body { background-color: silver; } /*will always be here*/
    <fig:mute fig:slot="styleSlotWithoutEnvelope" />
  </style>
</head>

<fig:mute fig:plug="styleSlotWithoutEnvelope">
    li { color: red; }
</fig:mute>

<fig:mute fig:plug="styleSlotWithoutEnvelope" fig:append="true">
    a { color: pink; }
</fig:mute>
~~~~
