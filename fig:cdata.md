#### `fig:cdata` Tag

This tag imports arbitrary unparsed contents from an external file.

The specified file is integrated as is at the position of the current tag in the template. It can be of any type, text or binary. In particular, it does not have to be an XML file.

### Attributes
`file` : required, static
The name of the file to load. The path must be relative to the current FigDice file.

### Example

~~~~
<ul>
  <fig:cdata file="unparsed-menu.html" />
</ul>
~~~~