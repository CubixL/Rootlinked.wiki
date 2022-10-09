You could technically walk on half-blocks with something like air underneath without getting killed;
That's why the `#rootlinked:halves` tag exists.
The tag contains slabs and stairs, and snow layers.

To prevent this, in addition to checking the block below you, Rootlinked checks if the block inside of you is inside this tag. If the check succeeds, you die.

The only half-block to not be included in the tag is beds - because including it would make sleeping impossible.
That means you can walk on beds if you have a walkable block below it.