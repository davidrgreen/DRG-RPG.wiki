DRG RPG has a JavaScript hook system similar to WordPress. At certain points the game will encounter a hook, and if an action (function) has been added to the hook it will execute the action.

## Adding an Action to a Hook
Actions are added with the DRGRPG.addAction method. It accepts two arguments - the name of a hook and a function. The most readable way to do this is to create your function and then pass it to the DRGRPG.addAction method like below.

```js
function someFunction() {
    console.log( 'Player got hurt!' );
}
DRGRPG.addAction( 'playerHurt', someFunction );
```

That would execute the function named someFunction every time a turn is successfully completed.

## List of Hooks
More hooks will be added after I test to confirm they are not negatively affecting performance too much.

- **init** - Run once game finishes initializing.
- **successfulTurn** - Runs when a turn is successfully completed.
- **failedTurn** - An error occurred when trying to contact the server to execute a turn.
- **playerMoved** - Run if player moves to another room.
- **roomUpdated** - Run if player has not moved but the game received updated room data.
- **playerHealed** - Run when player's current HP increases for some reason (spell, item, natural healing).
- **playerHurt** - Run when player's current HP is reduced.

## Useful Methods
### DRGRPG.getSelectors()
The game keeps a cache of the selectors it needs to make use of frequently in order to improve performance. You can access this cache (but not write to it) with the DRGRPG.getSelectors() method. You may find it useful when using hooks.

```js
DRGRPG.getSelectors().$lookingAt.html( 'Oops. I just overwrote the main game window.' );
```

DRGRPG.getSelectors() will return an object containing all the selectors. If you use that in your browser's dev console you can see all the selectors. When I have more time I will audit the selectors and list them here. When you see a selector name beginning with a $ it means that is a reference to a jQuery object.