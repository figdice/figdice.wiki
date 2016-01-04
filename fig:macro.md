#### `fig:macro` attribute

A macro is very similar to a subroutine in any programming language: it is a block identified by a name, which you invoke with parameters, in order to produce output.

Quite naturally, a FigDice macro is a piece of XML tree.

It is defined by its name: 

~~~~xml
<div fig:macro="MyMacro"> ... </div>
~~~~

In this statement, the FigDice engine defines the macro called `MyMacro`. It does not render this div tree in place: rather, the definition itself produces no output, but the macro can be called from any place in the view, using the [[fig:call]] attribute:

~~~~xml
<div fig:call="MyMacro" />
~~~~

The effect of this call is that FigDice then behaves as if you had pasted inline the piece of tree defined by the macro.

### Discussion

Unlike the [[fig:plug]]/[[fig:slot]] mechanism, the macro call must be already defined by the time of the call instruction -- potentially in an included file.

#### Context of execution

Just like for the [[fig:plug]]/[[fig:slot]] mechanism (since v2.3), a macro call is executed with the current data [[Context|Iterations and Context]] of the [[fig:call]].

In particular, a relative [[Path]] in a FigDice expression inside a macro, refers to the local context of data of the [[fig:call]] instruction.
This makes it possible to call a macro from within a [[fig:walk]], for example.


(Note that, prior to v2.3, plugs were rendered using the global [[Universe]] available at the end of the rendering time. But macros were still using their local context.)

#### Macro parameters

Besides, a macro accepts calling arguments: every non-fig attributes specified at the [[fig:call]] tag level, are passed as arguments to the macro. They are added to the local context, and can be used in the macro as relative names in FigDice [[Expressions|Expression]].

### Example:

~~~~xml
<div fig:call="MyMacro" myparam=" /myVariable " />
~~~~

will invoke the rendering of the macro `MyMacro`, by pushing on the stack of available data the relative symbol `myparam`.

You can pass any number of named arguments. Keep in mind that their values are FigDice evaluated [[Expressions|Expression]]. In particular, arguments can even be complex data structures or objects, as received from a Feed.

Additionally, you can pass more complex variables to a macro call, by using the special child tag: [[fig:param]].
