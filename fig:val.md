#### `fig:val` Tag

(Since v3.2.0)

This tag is a short-hand for `<dummy fig:mute="true" fig:text="expr" />`.
It provides dynamic contents without any tag envelope.

See [[fig:text]].

Its `text` attribute is an [[expression]] whose result is used as textual output.

## Example

Template:
~~~~xml
<div>
  <fig:val text="myVar" />
</div>
~~~~

Output:
~~~~xml
<div>
  12
</div>
~~~~