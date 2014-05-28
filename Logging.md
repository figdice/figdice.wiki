The various FigDice internal classes will occasionally output some logging information: to inform you if something went wrong in some of the [[Built-in Functions]], or to let you know about missing translations in your [[Dictionaries|Dictionary]].

Logging in FigDice is provided by the [PSR3](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md) interface. This means that you can use any implementation you like, such as [Monolog](https://github.com/Seldaek/monolog). Yet, the Psr\Log package is only a suggested dependency of the FigDice project: if the package is not available, then the default behavior of FigDice is to ignore logging.

In practice, whenever you need to activate the FigDice logging features, you have to provide your own implementation of the [LoggerFactoryDelegate](http://www.figdice.org/reference/class-figdice.LoggerFactoryDelegate.html) interface, by calling the static method:

~~~~php
LoggerFactory::setDelegate( $yourLoggeFactoryDelegateInstance );
~~~~

The LoggerFactoryDelegate instance which you provide, has one unique role: it can supply a PSR3 LoggerInterface instance for any given Class name the FigDice library may request.

This means that, should a `Dictionary` object try to output some logs, it will ask the [LoggerFactory](http://www.figdice.org/reference/class-figdice.LoggerFactory.html) static to supply a LoggerInterface instance for the `Dictionary` class (via your LoggerFactoryDelegate singleton
). Your LoggerFactoryDelegate can decide, based on the class name, what kind of LoggerInterface to supply (and which configuration for the instance). Therefore you will be able to turn on the logging related to [[i18n|Internationalization]] classes, for example, and off for the [[Built-in Functions]].



This approach enables a soft coupling between the FigDice library and your logging system: because most of the internal FigDice objects are created during the rendering phase, you cannot directly pass them a LoggerInterface instance through the Psr\Log\LoggerAwareInterface mechanism. Instead, the Factory and its Delegate singleton (which you provide) will create the bridge together.

Additionally, you are free to implement any logging mechanism in any of your custom components ([[Feeds|Feed]], [[User-defined Functions|Function]] etc.) because you keep control of how these instances are created, through their Factories. Therefore you can work either with the Psr\Log\LoggerAwareInterface or with FigDice's LoggerFactoryDelegate.
