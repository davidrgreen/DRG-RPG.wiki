In an effort to make styling the game interface easy I'm aiming to give everything its own class so you can target specific elements without fighting CSS specificity too much. I've grouped and listed the CSS classes below.

## Main Menu Buttons
- **drgrpg-mainMenu** - Main menu container.
- **drgrpg-mainMenu__button** - Every button in the main menu.
- **drgrpg-mainMenu__button--active** - The button corresponding to the currently viewed screen.
- **drgrpg-mainMenu__button--disabled** - Menu buttons in disabled state. (probably only ever Map).
- **drgrpg-mainMenu__button--notice** - Menu button's corresponding screen has received updated data, but the view was not switched, so buttons in this state notify the player there has been an update to check.

#### Specific Buttons in the Main Menu
- **drgrpg-mainMenu__map**
- **drgrpg-mainMenu__combat**
- **drgrpg-mainMenu__items**
- **drgrpg-mainMenu__journal**
- **drgrpg-mainMenu__skills**

## Player Identity