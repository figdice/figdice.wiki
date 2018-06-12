A normally static attribute (as in `<table width="100%">`) can become an **Inline Conditional Attribute** if its content is in the shape: `"|condExpr|valExpr|"`.

In this case, the `condExpr` is an [[Expression]] evaluated at run-time. If *true*, the `valExpr` expression is evaluated and becomes the value for the attribute. If *false*, the attribute is not rendered on the tag.