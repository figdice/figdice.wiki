## Loops

In FigDice, a loop is achieved by the [[fig:walk]] attribute:

~~~~xml
<tbody>
    <tr fig:walk="/aCollection">
        ....
    </tr>
</tbody>
~~~~

In the above example, the `tr` tree is repeated as many times as the number of items in the collection.
It is important to note that the holding tag itself, is duplicated too.

Inside the loop, the [[expressions|Expression]] are evaluated contextually, **relative** to the current item of the iteration. Imagine that `/aCollection` is a file-system folder containing subfolders. Running `fig:walk="/aCollection"`, is like entering (`cd`) each subfolder of `aCollection` one by one, and using a relative path to refer to subsequent children elements of the current location.

The current item in a loop is called the Context of the iteration.

You can always access the rest of the [[Universe]] by means of an **absolute** [[path|Path]].


~~~~xml
<tbody>
    <tr fig:walk="/aCollection">
        <td fig:text="subProperty"></td>
        <td fig:text="/absolute/data"></td>
    </tr>
</tbody>
~~~~

## Current Element

Inside a loop, the current element is noted with a single dot `.`. If it is a scalar value (for example if you are looping on the PHP array `[8, 25, 14]`, then the [[symbol|Path]] `.` in an [[expression|Expression]] evaluates to respectively `8`, `25`, `14` over the iterations.

If the current element is compound (ie. an object or associative array) then you access its properties by mentioning them direcly or optionally starting the [[relative path|Path]] with `.` (`itemPrice` is equivalent to `./itemPrice` inside a loop).

~~~~xml
<tr fig:walk="/cartItems">
    <td fig:text="./itemPrice" ></td>
</tr>
~~~~

## Associative Arrays

FigDice lets you [[fig:walk]] not only on indexed arrays, but on associative arrays too.

In this case, the current element `.` refers the **value** part of the `foreach`-like loop. You may access the **key** by the [[built-in|Built in Functions]] `key()` function, which works just as its PHP counterpart.

## Loop Functions

In addition to `key()`, there are a number of built-in functions that are meaningful only in the loop context: `first()`, `last()`, `position()`, `odd()` and `even()`, which respectively indicate if the iteration is the first one, last one, give the current **1-based** iteration number, say if this number is odd or even.

## Nested Loops
