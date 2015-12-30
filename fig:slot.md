#### `fig:slot` Attribute

Defines a named placeholder for optional contents which are produced somewhere else in the templates.
The contents are wired in place of slot by means of one or more [[fig:plug]] directives.

### Value
The name of the placeholder.

### Discussion

Note that the envelope tag of the slot (the tag that carries the `fig:slot` attribute) is **automatically mute if you plug contents** into it. Otherwise, in the absence of matching plugs, the default slot contents is displayed, along with its envelope tag.

In case no corresponding `fig:plug` was found at the end of the rendering workflow, the envelope and contents of the `fig:slot` remain there. This is a mean to provide default contents for a slot.

The default contents are overwritten, along with the envelope tag, as soon as there is one [[fig:plug]], even if it is an appending one ([[fig:append]] attribute).

If you do not want default contents for your slot, and no envelope, in case there is no corresponding `fig:plug`, you should explicitly mute the slot tag.


See [[fig:plug]] for further details and examples.

### Examples

~~~~xml
<head>
  <title fig:slot="titleSlot">Welcome</title>
</head>
~~~~

In the above example, if nothing is plugged in this slot, the result will be:

~~~~html
<head>
  <title>Welcome</title>
</head>
~~~~

The `<title>` tag here, is the envelope of the slot's default. (The `<head>` is indicated in the example only for some context.)

On the contrary, if a matching plug is encountered anywhere in the template, for example:

~~~~xml
<title fig:plug="titleSlot">Home</title>
~~~~

then the rendered title for the page remains positioned inside its `<head>` section (no matter the actual location of the `fig:plug` directive within the template's flow), and reads:

~~~~html
<head>
  <title>Home</title>
</head>
~~~~

Note that the resulting `<title>` tag, in the example *with* `fig:plug`, is the one of the plug, rather than that of the slot, which is then ignored.


In order to simply anchor a placeholder for future optional contents, but completely ignored if no matching plugs, you can mute the slot:

~~~~xml
<dummy fig:mute="true" fig:slot="optionalSlot" />
~~~~

If no plug is found for this slot, it will render to nothing. If one or more plugs are found, they will completely replace the placeholder and its `dummy` tag in this example.