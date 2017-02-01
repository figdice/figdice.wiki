The [[Universe]] contains data that the template can use.

These data are structured in a descending tree of key-value pairs, like a multi-level-depth PHP associative array, very similar to the entries in a filesystem tree.

Therefore the Template's expressions interrogate the Universe's data by using a filesystem-like, slash-separated notation:
~~~~
/path/to/some/data
~~~~

The keys are **case sensitive**.

Integer numbers are valid keys, especially when accessing the elements of an indexed array:
~~~~
/books/3/title
~~~~

In order to access top-level keys (see [[Universe]]), the Path starts with a leading Slash `/`.
For sub-keys of the current context, in an iteration or in a macro call, the Path directly starts with the sub-key name.
~~~~
author/firstName
~~~~

If a requested key does not exist, the result is empty. There is no error in descending an non-existing path: querying sub-keys of a non-existing path returns empty successfully.


#### Dots

There are two special keys, used to access the current item in an [[iteration|Iterations and Context]], and the parent loops' items in nested [[fig:walk]] loops: the simple-dot `.`, and the double-dot `..`.

The simple-dot `.` is generally used to express the current iteration when it contains an immediate value; that is, inside a [[fig:walk]] where each value is not a dictionary on its own, but rather a scalar value which you wish to use in [[fig:text]] for example.

~~~~
<!-- array('red', 'green', 'yellow') -->
<tr fig:walk="/colors">
    <td fig:text="."></td>
    <!-- <td>red</td>  <td>green</td>  <td>yellow</td>   -->
</tr>
~~~~

The double-dot `..` lets you go up one loop's level, and then access the sub-keys of the parent item from here.

~~~~
<!-- Outer loop on books -->
<tr fig:walk="/books">
    <td fig:text="author/name"></td>
    <td>
        <ul>
        <!-- inner loop on book's chapters -->
            <li fig:walk="chapters">
                <!-- Each iteration of the inner loop displays
                a field from the running item (chapter name),
                and a field from the outer loop's current 
                item (book's title). -->

                Chapter <span fig:text="name"/>
                Book <span fig:text="../title"/>, 
            </li>
        </ul>
    </td>
 </tr>
~~~~

It should be noted that, outside any loop, the dot `.` symbol refers to the **full top-level universe**. It is an array by nature, whose keys are the mounting points (the union of all your targets).


#### Path and Objects

A Feed class can also return objects, in addition to plain associative arrays. On objects, the Path interprets key names as public getter methods of the object, according to the following naming pattern:

For key: `keyName`

the getter method must be:
~~~~
public function getKeyName()
~~~~
or
~~~~
public function isKeyName()
~~~~

The Object oriented way has higher priority over the associative array way. When both a getter method and a public property exist for the interrogated key, the getter method is used. If both `get...()` and `is...()` are defined on the object, the `get` method is used by the Path expression.

> Attention:

The Path can only access public members on objects. If the object has a non public member corresponding to the key name, the Path will return null.

> Magic:

If a class is able to process a `getXxx()` method through its magic `__get` or `__call` methods, but without explicitly defining the method, then the *getter* is not visible to the FigDice engine, unless you declare the method in the Php Doc Block of the class:

~~~~php
/**
 * Offers 'something' to the Universe.
 * @method string getSomething()
 */
class MyClass {...
}
~~~~

#### Aggregate arrays

There is a special case when working with zero-based indexed arrays: when you access the name of an item's key directly below the array name, instead of accessing the key relatively in an iteration, or through the item's index number, you actually construct an ordered set of all the values contained in that same sub-key of all the items in the array.

Example:

In the following JSON-noted indexed array, every item is an object presenting a common member `commonProperty`.

~~~~
/data = [
	{ commonProperty: 3 },
	{ commonProperty: 5 },
	{ commonProperty: 4 }
]
~~~~

Then the result of `sum( /data/commonProperty )` is `12`.


This special usage of the Path makes it possible to work with Aggregate functions, either built-in or user-defined.
