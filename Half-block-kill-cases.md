You could technically walk on half-blocks with something like air underneath without getting killed;
That's why the `#rootlinked:halves` tag exists.
The tag contains slabs and stairs.

To prevent this, in addition to checking the block below you, Rootlinked checks if the block inside of you is inside this tag. If the check succeeds, you die.

Some half-blocks are not included in the tag:
- Beds: Including it would make sleeping impossible. That means you can walk on beds if you have a walkable block below it.
- Snow layers: They are also part of the walkable tag, which means that you would both be able to walk and not walk on it, which just doesn't make sense.