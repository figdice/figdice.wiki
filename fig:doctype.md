#### `fig:doctype` Attribute

This attribute is available only on the root node of a template. If specified on any other node, it is ignored.

This directive tells the engine to produce a `<!doctype>` instruction at the very beginning of the rendered output.

The value printed in the resulting `<!doctype>` instruction, is extracted from the **static** attribute (uninterpreted).

### Example
~~~~xml
<html fig:doctype="html" lang="fr">
  <head> ... </head>
</html>
~~~~

Result:
~~~~html
<!doctype html>
<html land="fr">
  <head> ... </head>
</html>
~~~~

### Discussion
The `fig:doctype` attribute is only available since FigDice 2.2 as a shorthand for the verbose sequence

~~~~xml
<[CDATA[<!doctype html>]]>
~~~~

that had to be used previously. It also makes unnecessary the use of an outer template tag, whose purpose was often solely to contain the said CDATA sequence.

This directive is only useful for HTML rendering, which represents the main use case for FigDice.
