#### `fig:slot` Attribute

Defines a named placeholder for optional contents which are produced somewhere else in the templates.
The contents are wired in place of slot by means of one or more [[fig:plug]] directives.

### Value
The name of the placeholder.

### Discussion

Note that the envelope tag of the slot (the tag that carries the `fig:slot` attribute) is **automatically mute if you plug contents** into it. Otherwise, in the absence of matching plugs, the default slot contents is displayed, along with its envelope tag.

In case no corresponding `fig:plug` was found at the end of the rendering workflow, the envelope and contents of the `fig:slot` remain there. This is a mean to provide default contents for a slot.

The default contents are overwritten, along with the envelope tag, as soon as there is one [[fig:plug]], even if it is an appending one ([[fig:append]] attribute).

If you do not want defaut contents for your slot, and no envelope, in case there is not corresponding `fig:plug`, you should explicitly mute the slot tag.

### Examples

~~~~xml
<title fig:slot="titleSlot">Welcome</title>
~~~~

In the above example, if nothing is plugged in this slot, the result will be:

~~~~html
<title>Welcome</title>
~~~~

The `<title>` tag here, is the envelope of the slot's default.

On the contrary, if a matching plug is encountered during the template rendering, for example:

~~~~xml
<title fig:plug="titleSlot">Home</title>
~~~~

then the rendered title for the page is:

~~~~html
<title>Home</title>
~~~~

Note that the resulting `<title>` tag, in the example *with* `fig:plug`, is that of the plug, rather than that of the slot, which is then ignored.

