## Steps to Follow

There are several aspects of the game's interface that can be modified with JavaScript. To do follow a couple steps.

1. Use the autostart="false" parameter with the drgrpg-main-window shortcode, so it will be [drgrpg-main-window autostart="false"].

2. Enqueue your own JS file using WP's [wp_enqueue_script](https://codex.wordpress.org/Function_Reference/wp_enqueue_script) function. You'll need to make sure to set the $deps parameter to 'drgrpg-script' to ensure your JS file loads after the plugin's JS file.

To avoid JS errors, especially if your script loads on pages where you're not using the drgrpg-main-window shortcode, you'll need to wrap all your JS that will be interacting with the plugin in the following:

```js
if ( typeof DRGRPG != 'undefined' ) {

    // Insert your code here.

    // Initialize the game.
    jQuery( document ).ready( DRGRPG.init );
}
```

All the following code examples would go where you see //Insert your code here.

## Configure the Interface's Text
The DRGRPG.updateTranslation function will allow you to change the text shown in much of the game. The most basic use of it is simply replacing one string with another. After showing a few examples below, all the available strings will be listed along with their default values.

### Most Basic Example

```js
DRGRPG.updateTranslation( {
  'playerHPLabel' : 'Health: ',
  'playerMPLabel' : 'Magic: ',
});
```

This changes the the label on the player's HP bar from 'HP: ' to 'Health: ' and the label on the player's MP bar from 'MP: ' to 'Magic: '. Note the space following the colon. The space is not required, but it looks better in most cases. I left it up to you to insert the space in many instances to give more flexibility.


### Variables

Some strings accept variables in order to use information from the server. The variables are always in the format {{variable}}. These variables are specific to each piece of text using them.

```js
DRGRPG.updateTranslation( {
  'guildLevelLabel': 'Level {{level}} {{name}}',
});
```

In this case {{name}} is the name of the guild you're currently a member of and {{level}} is your level in the guild. Note: You're not required to use the available variables if for some reason you don't want them.

### Random Text
If you pass in an array of strings then the game will randomly pick one of the messages from the array each time the text is needed. This can be combined with variables like in the following example.

```js
DRGRPG.updateTranslation( {
  'monsterDefeated': [
    '{{name}} was defeated. You receive {{xp}} XP and {{gold}} gold.',
    'You beat {{name}} and receive {{xp}} XP and {{gold}} gold for your violence...I mean efforts.',
    'Yes you beat a monster but I am not showing any info. Variables not required.',
  ]
});
```

## List of Text Able to be Changed

I don't have time to provide explanations for every piece of text, but have included a copy of the text you're able to change in the game using DRGRPG.updateTranslation().

```js
'mainMenu_Map': 'Map',
'mainMenu_Combat': 'Combat',
'mainMenu_Items': 'Items',
'mainMenu_Skills': 'Skills',
'mainMenu_Achievements': 'Achievements',
'fleeButton': 'Flee Battle',
'huntMonsters': 'Hunt for Monsters',
'noMonstersToHunt': 'Nothing to Hunt',
'achievementsHeader': 'Your Achievements',
'haveNewAchievements': '{{number}} New Achievements!',
'unearnedAchievement': '---',
'skillsHeader': 'Your Skills',
'guildLevelLabel': 'Rank {{level}} {{name}}',
'roomObjects_examine_header': 'Examine:',
'roomObjects_action_header': 'Take Action:',
'roomObjects_npc_header': 'Talk To:',
'roomObjects_exits_header': 'Move:',
'entireRoom': 'entire room',
'roomObjectList_examine_header': 'Examine:',
'roomObjectList_examine_description': 'Examining ',
'roomObjectList_action_header': 'Take Action:',
'roomObjectList_action_description': 'Attempting action ',
'roomObjectList_npc_header': 'Talk to:',
'roomObjectList_npc_description': 'Talking to ',
'pauseGame': 'Pause Game',
'unpauseGame': 'Unpause Game',
'playerHPLabel': 'HP: ',
'playerMPLabel': 'MP: ',
'playerStats_str': 'STR: ',
'playerStats_dex': 'DEX: ',
'playerStats_int': 'INT: ',
'playerStats_attack': 'Attack: ',
'playerStats_defense': 'Defense: ',
'playerStats_xp': 'XP: ',
'playerStats_gold': 'Gold: ',
'enemyHPLabel': 'HP: ',
'dismissNotification': 'dismiss notice',
'processingActions': 'Processing actions...Minimum wait between turns of 3 seconds',
'processingError': 'Error contacting server. Attempting again...',
'combatRecapTitle': 'Recap of Previous Battle:',
'noCombatResultsYet': 'No battle results yet received since you loaded the game.',
'monsterDefeated': [
	'{{name}} was defeated. You receive {{xp}} XP and {{gold}} gold.',
	'You beat {{name}} and receive {{xp}} XP and {{gold}} gold for your violence...I mean efforts.'
],
'playerDefeated': 'You were defeated by {{monster}} but manage to escape.',
'playerFleeBattle': 'You flee the battle!',
'dropConfirmation': 'Are you sure you want to drop your ',
'emptyInventory': 'You don\'t have any items in your inventory.',
'inventoryTitle': 'Your Inventory',
'equipmentSlotsTitle': 'Your Equipment Slots',
'equipmentSlotLabels_helmet': 'Helmet: ',
'equipmentSlotLabels_necklace': 'Necklace: ',
'equipmentSlotLabels_bodyarmor': 'Bodyarmor: ',
'equipmentSlotLabels_weapon': 'Weapon: ',
'equipmentSlotLabels_shield': 'Shield: ',
'equipmentSlotLabels_leggings': 'Leggings: ',
'equipmentSlotLabels_boots': 'Boots: ',
'itemLabels_attack': 'Attack: ',
'itemLabels_defense': 'Defense: ',
'unequipItemLink': 'unequip',
'equipItemLink': 'equip',
'dropItemLink': 'drop',
```