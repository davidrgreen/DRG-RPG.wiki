In an effort to make styling the game interface easy I'm aiming to give everything its own class so you can target specific elements without fighting CSS specificity too much. It loosely follows BEM rules, for the most part. I've grouped and listed the CSS classes below.

**Note:** Currently the plugin only loads bare bones CSS that I've used during testing, but all these CSS classes are available to use.

# CSS - Table of Contents
- [Main Menu Buttons](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#main-menu-buttons)
  - [Specific Buttons in the Main Menu](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#specific-buttons-in-the-main-menu)
- [Player Info](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#player-info)
  - [Player Identity](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#player-identity)
  - [Player Stats](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#player-stats)
    - [HP](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#hp)
    - [MP](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#mp)
    - [All Stats](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#all-stats)
    - [Individual Stats](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#individual-stats)
- [Main Game Window](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#main-game-window)
  - [Room / Map Screen](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#room--map-screen)
    - [Specific Room Action Lists](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#specific-room-action-lists)
  - [Combat Screen](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#combat-screen)
    - [Combat Buttons](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#combat-buttons)
    - [Combat Skills](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#combat-skills)
    - [Enemies](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#enemies)
      - [Target Specific Enemies](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#target-specific-enemies)
    - [Combat Results](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#combat-results)
  - [Items Screen](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#items-screen)
    - [Equipment List](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#equipment-list)
    - [Items / Inventory List](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#items--inventory-list)
  - [Achievements Screen](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#achievements-screen)
- [Room Environments](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#room-environments)
- [Notifications](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#notifications)
  - [Types of Notifications](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#types-of-notifications)
- [Processing Bar](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#processing-bar)

## Main Menu Buttons
- **drgrpg-mainMenu** - Main menu container.
- **drgrpg-mainMenu__button** - Every button in the main menu.
- **drgrpg-mainMenu__button--active** - The button corresponding to the currently viewed screen.
- **drgrpg-mainMenu__button--disabled** - Menu buttons in disabled state. (probably only ever Map).
- **drgrpg-mainMenu__button--notice** - Menu button's corresponding screen has received updated data, but the view was not switched, so buttons in this state notify the player there has been an update to check.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Specific Buttons in the Main Menu
- **drgrpg-mainMenu__map**
- **drgrpg-mainMenu__combat**
- **drgrpg-mainMenu__items**
- **drgrpg-mainMenu__journal**
- **drgrpg-mainMenu__skills**

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

## Player Info
- **drgrpg-playerInfo** - Container for the player identity and player stats sections.

### Player Identity

- **drgrpg-playerIdentity** - Container for the player avatar, name, and guild.
- **drgrpg-playerAvatar** - The image tag of the player avatar.
- **drgrpg-playerName** - Player's name.
- **drgrpg-playerGuild** - Player's current guild and guild level. 

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Player Stats

- **drgrpg-playerStats** - Container for the player HP, MP, and stats.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### HP

- **drgrpg-playerHPContainer** - HP container. As the player loses HP more of this is shown, so it is both a container and its background color represents lost HP.
- **drgrpg-playerHP** - Bar representing current HP. Easiest modification is changing its background color.
- **drgrpg-playerHPNumber** - Container for the HP text label and number of HP.
- **drgrpg-playerHPNumber__label** - By default it HP:
- **drgrpg-playerHPNumber__value** - The current and max HP text. - 50/50

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### MP

- **drgrpg-playerMP** - Bar representing current MP. Easiest modification is changing its background color.
- **drgrpg-playerMPNumber** - Container for the HP text label and number of MP.
- **drgrpg-playerMPNumber__label** - By default it is MP:
- **drgrpg-playerMPNumber__value** - The current and max MP text. - 50/50

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### All Stats

- **drgrpg-playerStats__label** - Affects the label of every player stat.
- **drgrpg-playerStats__value** - Affects the value of every player stat.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Individual Stats

Each stat can have the CSS for its label and value manipulated individually.

- **drgrpg-playerStats__str__label**
- **drgrpg-playerStats__str__value**
- **drgrpg-playerStats__dex__label**
- **drgrpg-playerStats__dex__value**
- **drgrpg-playerStats__int__label**
- **drgrpg-playerStats__int__value**
- **drgrpg-playerStats__attack__label**
- **drgrpg-playerStats__attack__value**
- **drgrpg-playerStats__defense__label**
- **drgrpg-playerStats__defense__value**
- **drgrpg-playerStats__xp__label**
- **drgrpg-playerStats__xp__value**
- **drgrpg-playerStats__gold__label**
- **drgrpg-playerStats__gold__value**

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

## Main Game Window

- **drgrpg-lookingAt** - Contains the main game screen. Its content changes to display the current room, items, combat, or whatever needs to be shown.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Room / Map Screen

- **drgrpg-roomDescription** - The room's description, as well as the text shown when interacting with a room object (examine, talk to, etc.)
- **drgrpg-roomActions** - Container for all the possible actions shown in the room.
- **drgrpg-roomActions__header** - The headers for every group of room actions.
- **drgrpg-roomActions__list** - All the lists of room actions (this is the ul element).
- **drgrpg-roomActions__list__item** - All the items in lists of room actions (this is the li element).
- **drgrpg-huntButton** - Hunt button.
- **drgrpg-huntButton--noHunting** - The hunt button when no monsters are available to hunt.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Specific Room Action Lists

- **drgrpg-roomActions__exit__header**
- **drgrpg-roomActions__exit_list**
- **drgrpg-roomActions__examine__header**
- **drgrpg-roomActions__examine_list**
- **drgrpg-roomActions__action__header**
- **drgrpg-roomActions__action_list**
- **drgrpg-roomActions__npc__header**
- **drgrpg-roomActions__npc_list**

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Combat Screen

#### Combat Buttons
- **drgrpg-combatButtons** - Container for the hunt, flee, and pause buttons.
- **drgrpg-combatButtons__button** - All combat buttons.
- **drgrpg-huntButton** - Hunt button.
- **drgrpg-huntButton--noHunting** - The hunt button when no monsters are available to hunt.
- **drgrpg-pauseButton** - Pause button.
- **drgrpg-pauseButton--paused** - The pause button in a paused state.
- **drgrpg-fleeButton** - Flee button.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Combat Skills
- **drgrpg-combatSkills__header** - The header for combat skills. Says "Use a Skill:" by default.
- **drgrpg-combatSkills** - The list (ul element) of skills player can use in combat.
- **drgrpg-combatSkills__skill** - The list items (li element) in the Combat Skills list.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Enemies
- **drgrpg-enemies** - List of all enemies being faced in combat (ul element).
- **drgrpg-enemy** - Item (li element) in list of enemies.
- **drgrpg-enemy--defeated** - Enemy has been defeated.
- **drgrpg-enemy__name** - Enemy's name.
- **drgrpg-enemy__image** - Enemy's image.
- **drgrpg-enemyHPContainer** - HP container. As the enemy loses HP more of this is shown, so it is both a container and its background color represents lost HP.
- **drgrpg-enemyHP** - Bar representing current HP.
- **drgrpg-enemyHPNumber** - Container for the HP text label and number of HP.
- **drgrpg-enemyHPNumber__label** - By default it HP:
- **drgrpg-enemyHPNumber__value** - The current and max HP text. - 50/50

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

##### Target Specific Enemies
- **drgrpg-enemy__0** - First enemy, first item (li element) in list of enemies.
- **drgrpg-enemy__1**
- **drgrpg-enemy__2**
- **drgrpg-enemy__3**
- **drgrpg-enemy__4**
- **drgrpg-enemy__5** - Sixth enemy

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Combat Results
The combat results are shown after a battle is completed. Different types of result messages can be styled differently.

- **drgrpg-combatResults** - Container for the combat results.
- **drgrpg-combatResults__header** - Header above the combat results.
- **drgrpg-combatResults__message** - All messages shown in combat results.
- **drgrpg-combatResults__message--monsterDefeated** - Message for monster being defeated.
- **drgrpg-combatResults__message--playerFlee** - Message for player fleeing the battle.
- **drgrpg-combatResults__message--playerDefeated** - Message for player being defeated.
- **drgrpg-combatResults__message--playerSkillUsed** - Message for player using a skill in combat.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Items Screen

#### Equipment List

- **drgrpg-equipmentList__header** - Header above the equipment list.
- **drgrpg-equipmentList__item__slot** - Name of the equipment slot.
- **drgrpg-equipmentList__item__name** - Name of the equipped item.
- **drgrpg-equipmentList__item__stats__label** - Label for all of equipped item's stats.
- **drgrpg-equipmentList__item__stats__value** - Value of all of equipped item's stats.
- **drgrpg-equipmentList__item__stats__attack__label** - Attack stat's label.
- **drgrpg-equipmentList__item__stats__attack__value** - Attack stat's value.
- **drgrpg-equipmentList__item__stats__defense__label** - Defense stat's label.
- **drgrpg-equipmentList__item__stats__defense__value** - Defense stat's value.
- **drgrpg-equipmentList__item__link** - All links shown beside an equipped item.
- **drgrpg-equipmentList__item__unequip** - Unequip link.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

#### Items / Inventory List

- **drgrpg-itemsList__header** - Header above the inventory list.
- **drgrpg-itemsList** - List of all items (ul element).
- **drgrpg-itemsList__item** - Individual items in inventory (li element).
- **drgrpg-itemsList__item__count** - How many of this item are in player's inventory.
- **drgrpg-itemsList__item__name** - Name of the item.
- **drgrpg-itemsList__item__link** - All links shown beside the item.
- **drgrpg-itemsList__item__equip** - Equip link.
- **drgrpg-itemsList__item__drop** - Drop link.
- **drgrpg-itemsList__item__stats__label** - Label for all of item's stats.
- **drgrpg-itemsList__item__stats__value** - Value of all of item's stats.
- **drgrpg-itemsList__item__stats__attack__label** - Attack stat's label.
- **drgrpg-itemsList__item__stats__attack__value** - Attack stat's value.
- **drgrpg-itemsList__item__stats__defense__label** - Defense stat's label.
- **drgrpg-itemsList__item__stats__defense__value** - Defense stat's value.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Achievements Screen
Player is shown all achievements, but if they have not earned the achievement they will only be shown the achievement title and a placeholder such as '---' in place of the achievement's content.

- **drgrpg-achievementList__header** - Header above the achievements list.
- **drgrpg-achievementList** - List of achievements.
- **drgrpg-achievementList__achievement** - Individual achievement.
- **drgrpg-achievementList__name** - Name of the achievement.
- **drgrpg-achievementList__name--new** - Name of a newly earned achievement It is only in this state the first time the achievements list is viewed after earning the new achievement.
- **drgrpg-achievementList__name--unearned** - Name of an unearned achievement.
- **drgrpg-achievementList__content** - Content/description of the achievement.
- **drgrpg-achievementList__content--new** - Content of a newly earned achievement.
- **drgrpg-achievementList__content--unearned** - Content of an unearned achievement. This will be the placeholder defined in the JS. --- by default.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

## Room Environments
Each room is assign an environment type, and that in turn assigns a CSS class to the page's body tag. This allows customizing the style of every element on the page based on the environment type the player is currently within. The CSS class format is drgrpg-environment-{name}

- **drgrpg-environment-cave** - Cave
- **drgrpg-environment-city** - City
- **drgrpg-environment-Field** - Field
- **drgrpg-environment-Forest** - Forest
- **drgrpg-environment-indoors** - Indoors
- **drgrpg-environment-sky** - Sky
- **drgrpg-environment-snow** - Snow
- **drgrpg-environment-space** - Space
- **drgrpg-environment-underwater** - Underwater

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

## Notifications

- **drgrpg-notifications** - Container for all notifications.
- **drgrpg-notifications__message** - The container of an individual notification.
- **drgrpg-notifications__message__text** - The text of the notification.
- **drgrpg-notifications__dismissLink** - The dismiss link for the notification. This should be noticeable, though clicking anywhere on the notification will dismiss it.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

### Types of Notifications
Each notification is assigned a different type.

- **drgrpg-notifications__message--error** - General errors.
- **drgrpg-notifications__message--goodNews** - General good news.
- **drgrpg-notifications__message--guild** - Pertains to player guild.
- **drgrpg-notifications__message--skill** - Pertains to player skills.
- **drgrpg-notifications__message--achievement** - Pertains to earning an achievement.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)

## Processing Bar
This is the bar that is displayed along the top of the screen when the game is waiting for the next turn to occur.

- **drgrpg-processingBar** - The entire processing bar.
- **drgrpg-processingBar--error** - Processing bar is in an error state. Probably had trouble contacting the server.

[back to top](https://github.com/davidrgreen/DRG-RPG/wiki/Customizing-the-Interface-with-CSS#wiki-content)