#### `fig:trans` Attribute

This optional attribute is only available on the root node of a template. It is ignored on any other tag.

It defines a default value for the omitted optional `source` attribute of any [[fig:trans|fig:trans-Tag]] tag in the current template.

### Value
**Static**: the default language for all the [[fig:trans|fig:trans-Tag]] lookups whose `source`attribute is omitted, in the current template.


### Example



### Discussion
The `source` attribute on a [[fig:dictionary]] tag, tells the engine to not even bother loading the dictionary file if `source` is equal to the target language of the [[View]].

In this case, a [[fig:trans|fig:trans-Tag]] would render its unprocessed content with no translating.

However, sometimes you still need to use short key codes for longer display text, even in the target language. It is no longer possible then to define a `source` on the [[fig:dictionary]] tag, as it would break the "translation" of the key code. And yet you don't want to specify a `source` attribute on _every_ [[fig:trans|fig:trans-Tag]] in the template, just for the few whose content is not defined inline but through a key code instead.

This is when you would use the `fig:trans` Attribute on the root node, and you would omit the `source` Attribute on the [[fig: dictionary]] Tag, in order to still load Dictionary file even though it is for same language as [[View]]'s, but then (......)
