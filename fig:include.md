#### `fig:include` Tag

Includes another template file.
The included file must be a valid FigDice template, which can itself include other files.
This is an auto-closed tag. It cannot have inner contents.

The inclusion is done at execution-time. The included file is parsed and rendered as the `fig:include` tag is encountered, as if the file contents were pasted inline in place of the tag.
Consequently, the Context (Universe, Iterations, Macros etc.) is continued in the included file.

In the current version, there is no run-time check to avoid infinite inclusion loops.

### Attributes
`file` : required, static.
The file to include. It **must** be a relative path from the caller template.

### Example
~~~~xml
<div>
	<fig:include file="../header-menu.html.xml" />
	<fig:include file="reporting/macros.html.xml" />
</div>
~~~~