#### `fig:text` Attribute

This attribute provides dynamic contents to the holding tag.

Its value is an [[expression]] whose result is used as the contents of the tag, in place of all its children.

**/!\** CAUTION: All the children are removed, including active tags such as [[fig:include]] or [[fig:feed]].

### Value
-----
An [[expression]] that is evaluated and used as the contents of the tag. The outer envelope itself, is preserved.

### Example
-------
Template:
~~~~xml
<div>
	<!-- Assume that the universe contains a top-level "user" key,
	     with an "email" key below -->
	<span class="myclass" fig:text="/user/email">
		Placeholder text <i>here</i>, 
		will be removed and replaced by the fig:text value.
	</span>
</div>
~~~~

Output:
~~~~xml
<div>
	<span class="myclass" >
		user@domain.com
	</span>
</div>
~~~~