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

You can always access the rest of the [[Universe]] by means of an **absolute** path.


~~~~xml
<tbody>
    <tr fig:walk="/aCollection">
        <td fig:text="subProperty"></td>
        <td fig:text="/absolute/data"></td>
    </tr>
</tbody>
~~~~
