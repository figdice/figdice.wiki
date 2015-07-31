The Expressions are what you place in FigDice evaluated [[attributes|The-FigDice-XML-markup]] and in curly braces `{ }` in [[ad-hoc blocks|The-ad-hoc-evaluation]].

They are evaluated by the system during the template run-time phase. An expression leads to one single resulting value, which can be of any data type.

FigDice implements a powerful expression engine based on the principle that the author of a template must not be concerned with the nature of the data, nor bothered with any programming language syntax.

This principle results in a very simple yet robust syntax, which provides a way to use homogeneous data available in the [[Universe]], perform operations with them, control the iterations of loops, etc.

An Expression is made of arithmetical, logical and string operations on data elements ([[Paths|Path]]) present in the [[Universe]], and on literal strings, numerical and boolean values, as well as [[Function|Built-in-Functions]] calls.