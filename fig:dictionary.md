#### `fig:dictionary` Tag

Imports a Language File in the current template.
See [[Internationalization]].


### Attributes
`file` : required, static.
The name of the [[language file|Dictionary]], relative to the Translation Path and Language folders specified to the [[View]] via its methods [[setTranslationPath|View]] and [[setLanguage|View]].

`name` : optional, static
The alias you assign to the language file within the template, for future reference in [[fig:trans|fig:trans-Tag]] tags.

If you do specify a name, the corresponding dictionary file is loaded under its name as high as possible in the tree of [[inclusions|fig:include]] (without overwriting the same name). This makes the dictionary available to the outer template if declared inside an included template.

If you do not specify a name, the dictionary is loaded locally only, and does not go beyond the end of the template in which it is declared.


`source` : optional static.
This attribute specifies the language code for which you wish to avoid the loading of the [[dictionary|Dictionary]] file.
If the [[View]]'s language is set to this language code, the dictionary won't load and all the [[fig:trans|fig:trans-Tag]] tags in your template, which use this dictionary (by its alias) will skip the look-up phase, and render their inner content directly.

### Example
~~~~xml
<fig:dictionary name="Product" file="product.xml" />
~~~~