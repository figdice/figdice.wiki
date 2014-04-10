The various FigDice internal classes will occasionally output some logging information, to inform you if something went wrong, or to let you know about missing translations in your [[Dictionaries|Dictionary]] and so on.

Logging in FigDice is provided by the [PSR3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md) interface. This means that you can use any implementation you like, such as [Monolog](https://github.com/Seldaek/monolog). The default implementation (NullLogger) is a required dependency of the FigDice project.

In practice, whenever you need to activate the FigDice logging features, you have to provide your own implementation of the [LoggerFactoryDelegate](http://www.figdice.org/reference/class-figdice.LoggerFactoryDelegate.html) interface, by calling the static method:

~~~~php
LoggerFactory::setDelegate( $yourLoggeFactoryDelegateInstance );
~~~~

The LoggerFactoryDelegate instance which you provide, has one unique role: it must supply a PSR3 LoggerInterface instance for any given Class name the FigDice library may request.

This means that, should a `View` object try to output some logs, it will ask the [LoggerFactory](http://www.figdice.org/reference/class-figdice.LoggerFactory.html) static to supply a LoggerInterface instance for the `View` class (via your LoggerFactoryDelegate singleton
). Your LoggerFactoryDelegate can decide, based on the class name, what kind of LoggerInterface to supply (and which configuration for the instance). Therefore you will be able to turn on the logging related to [[i18n|Internationalization]] classes, for example, and off for the [[Expressions|Expression]] parser.


This approach enables a soft coupling between the FigDice library and your logging system: because most of the internal FigDice objects are created during the rendering phase (sub-[[Views|View]], Tags objects, [[Expression parsers|Expression]] and so on), you cannot directly pass them a LoggerInterface instance through the Psr\Log\LoggerAwareInterface mechanism. The Factory static, and its Delegate singleton (which you provide) creates the bridge.
