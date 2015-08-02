#### `fig:walk` Attribute

This attribute creates a loop on a collection.

The holding tag itself along with and all its children, are repeated once per item in the collection.

The directive is similar to the PHP `foreach` construct. See also [[Iterations and Context]].

### Value
[[Expression]].
The collection on which to iterate.

### Example
~~~~xml
<ul>
  <li fig:walk="/products"> <span fig:text="productName" />  </li>
</ul
~~~~


### Discussion
It is important to note that the envelope tag, to which you give the `fig:walk` attribute, is part of the loop.

**Caution**: Note that a [[fig:cond]] on the envelope tag, is executed once _before_ `fig:walk`. It means that if the condition is false the loop isn't run at all. On the contrary, the [[fig:text]] directive is part of the loop: it is executed at each iteration, in the [[Context|Iterations and Context]] of the current element.


~~~~xml
<ul>
    <li fig:cond="/shouldRunLoop == true" fig:walk="/arrayOfItems" fig:text="itemPrice"></li>
</ul>
~~~~


**Iterating on Objects**

You can pass a PHP object as the result of the expression in a `fig:walk` loop, but the current limitation is that the object must implement the [[Countable|http://www.php.net/manual/en/class.countable.php]] SPL interface.

If you pass an object that does not implement this interface, _even if it implements Traversable_, then the loop consists in one single iteration, whose context is the object itself.