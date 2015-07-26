Below is the list of the keywords and operators supported by the FigDice [[Expression]] system. Just as in mathematical terms, you can use parentheses `( )` to group sub-expressions or to control operation priority.

| Operator | Description |
|:-------------:|-------------| 
|`+`|	(plus sign) Numerical addition, String concatenation, Unary positive sign.|
|`-`|	(minus sign) Numerical substraction, Unary negative sign.|
|`*`|	(star sign) Numerical multiplication.|
|`div`|	Numerical division (the Slash symbol has a different meaning in FigDice: see Path). Does not raise a Division by Zero error: rather, returns false.|
|`mod`|	Your usual Modulo operator|
|`true`|	The constant True.|
|`false`|	The constant False.|
|`==`|	Test of Equality.|
|`!=`|	Test of Non-equality.|
|`lt`|	Less Than (equivalent to < in many programming langages, but the < symbol is not valid in XML attributes.)|
|`lte`|	Less Than or Equal (equivalent to <= in many programming langages, but the < symbol is not valid in XML attributes.)|
|`gt`|	Greater Than (equivalent to >= in many programming langages, but the > symbol is not valid in XML attributes.)|
|`gte`|	Greater Than or Equal (equivalent to >= in many programming langages, but the > symbol is not valid in XML attributes.)|
|`and`|	Logical And operator|
|`or`|	Logical Or operator|
