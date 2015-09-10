A Function is a component that you can invoke in an [[Expression]], just as you would call a PHP function.

### FigFunction

You write your custom functions by implementing the [FigFunction](../blob/master/src/figdice/FigFunction.php) interface, whose only method is `evaluate( )`.

The arguments it receives are:
- the current node on which the Expression is attached,
- the number of arguments in the function call,
- an array with the function's actual arguments (after FigDice evaluation of each one, in calling order).

The ViewElement object in the first argument of your FigFunction implementation, is used mainly for error handling purposes.

To make your [[View]] aware of the your User-Defined Functions, you must use a [FunctionFactory](../blob/master/src/figdice/FunctionFactory.php) object.

### FunctionFactory

A [FunctionFactory](../blob/master/src/figdice/FunctionFactory.php) is an object that you create by deriving the parent abstract class, and which is responsible for instantiating the FigFunction objects as needed by your templates. The engine invokes the `create( )` method of your [FunctionFactory](../blob/master/src/figdice/FunctionFactory.php), which should return an instance against a function name, or null if your factory is not responsible for the given name.
