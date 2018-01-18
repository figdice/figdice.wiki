A FigDice template is primarily an XML file, which contains a piece of HTML or an entire HTML document, with some restrictions such as the need to comply to well-formed XML.

The tags and attributes of FigDice make it possible to control the behavior of the template rendering engine to generate the output according to your logics and data.

The following tags and attributes are supported:

- [[fig:append]]
- [[fig:attr]]
- [[fig:auto]]
- [[fig:call]]
- [[fig:case]]
- [[fig:cdata]]
- [[fig:cond]]
- [[fig:dictionary]]
- [[fig:doctype]]
- [[fig:feed]]
- [[fig:filter]]
- [[fig:include]]
- [[fig:macro]]
- [[fig:mount]]
- [[fig:mute]]
- [[fig:param]]
- [[fig:plug]]
- [[fig:slot]]
- [[fig:text]]
- [[fig:trans|fig:trans-Tag]] Tag
- [[fig:trans|fig:trans-Attribute]] Attr
- [[fig:void]]
- [[fig:walk]]


FigDice defines a namespace called **`<fig: >`** by default, which can be renamed by declaring it in the root node of the XML document:

    xmlns:xyz="http://www.figdice.org/"

In this case, the instructions become `xyz:cond`, `xyz:walk` and so on.