# The Feeds in FigDice

## Inversion of control

In FigDice, the templates are at the center of the story.
Different pages inside an application will show different kinds of information. We think that the person who authors a Web page, is the one who should decide what to display, and how.

FigDice enables the writing of reusable, embeddable widgets or components (see: Slots and Macros), which makes it easy for the HTML author to decide to put them in various locations without the need to modify the Controller that prepared the View.
In fact, in FigDice, it is not the Controller that prepares the View! The Controller's role is to provide the View with a collection of parametric, reusable "beans", called Feeds, that a template can choose to activate in order to pull data inside the view, under the symbolic name that the template decides for itself.

Each feed is represented by a separate class, and is dedicated to a particular task, such as:

- provide the list of articles in a blog's category
- provide the contents of the current shopping cart
- return the detailed user's profile
- provide the top 10 ordered products in the past hour

and so on.

The template authors may decide to add the widget of their choice, no matter the URI or the context of the page.
The application developers might, in turn, prepare as many atomic feeds as requested by the Web authors, with the appropriate caching strategy, so as to be reused efficiently across the application.

## The Feed class

The template invokes a feed via the [[fig:feed]] tag, by specifying its class, and arguments.
A `Feed` class derives from abstract [Feed](../blob/3.x/src/figdice/Feed.php) and implements the `run()` method, whose return value (of any type you wish) is loaded into the view's [[Universe]] under the symbolic name specified in the feed tag.

## Feed Factories

A Feed class is instantiated on demand, if and when a Template file invokes it.
Most of the time, a Feed class relies on some dependencies (such as: database connection, caching layer and so on) and it is not enough for the FigDice engine to just construct a `new` instance.

The role of the [Feed Factories](../blob/3.x/src/figdice/FeedFactory.php) is to supply FigDice with Feed instances by handling the dependency wiring.

You create a `FeedFactory` instance and register it with the [View](../blob/3.x/src/figdice/View.php) by calling `registerFeedFactory(FeedFactory $factory)`.
Your factory is in charge with the creation of the Feed instances that correspond to an array of class names (the class invoked by the [[fig:feed]] tag). If your factory does not handle a particular class, it simply returns null to let the engine chain the other registered factories.


