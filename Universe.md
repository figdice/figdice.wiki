The Universe is the entire set of data made available to a FigDice template.

It is organised in a tree of key-value pairs, where each value can be a dictionary collection on its own. FigDice [[expressions|Expression]] use the [[Path]] notation to refer to structured data present at any level in the Universe.

The Universe is constructed by:

- Using the [[fig:feed]] tag inside the template, to bring data from the outside world,
- Using the [[fig:mount]] tag inside the template, to rearrange data that are already contained in the Universe,
- Calling the mount method of the [\figdice\View](http://www.figdice.org/reference/class-figdice.View.html) class from the outside world to push data into the template.

These three ways lead to the creation of top-level keys in the Universe.

The Universe is shared with all the included sub-templates during the rendering cycle.
An addition to the Universe, by the above "inside" methods, at any inclusion level, becomes also available to the parent templates and all subsequently included files.