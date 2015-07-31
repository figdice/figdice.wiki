#### `fig:slot` Attribute

Defines a named placeholder for optional contents which are produced somewhere else in the templates.
The contents are wired in place of slot by means of one or more [[fig:plug]] directives.

Note that the envelope tag of the slot (the tag that carries the `fig:slot` attribute) is **automatically mute if you plug contents** into it. Otherwise, if the default slot contents is to be displayed, it comes with its envelope tag.

In case no corresponding fig:plug was found at the end of the rendering workflow,
the contents of the fig:slot remain there. This is a mean to provide default contents for a slot.

The default contents are always overwritten as soon as there is one [[fig:plug]], even if it is and appending one ([[fig:append]] attribute).

### Value
The name of the placeholder.

### Example
~~~~xml
<body>
  [...]
  <dummy fig:slot="justBeforeEndOfBody">
    <script type="text/javascript">
    $(function () {
      // Some default actions to be performed when document is ready,
      // unless a fig:plug overwrites me.
    });
    </script>
  </dummy>
</body>
~~~~