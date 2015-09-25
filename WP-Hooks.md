# Filters
The majority of the game's text is able to be changed through JavaScript, and all of it may be able to in the future, but for now some of the text must be changed with WordPress filters. They are all listed below with examples of their use.

In all the examples, make sure to change prefix_ to the function prefix you're using and 'my-theme' to your text domain.

## Guild Related Filters

### drgrpg_join_new_guild_message
Use: Filter the notification message shown when a player first joins a guild.

Example:
```
function prefix_join_new_guild_message( $message, $guild_name ) {
	return sprintf(
		__( 'Hey! Welcome to the %s Guild!', 'my-theme' ),
		$guild_name
	);
}
add_filter( 'drgrpg_join_new_guild_message', 'prefix_join_new_guild_message', 10, 2 );
```

### drgrpg_join_old_guild_message
Use: Filter the notification message shown when a player rejoins a guild they were previously a member of.
Example:
```
function prefix_join_old_guild_message( $message, $guild_name, $guild_level ) {
	return sprintf(
		 __( 'Welcome back to the %s Guild! You\'re still at level %d of course!', 'my-theme' ),
		$guild_name,
		$guild_level
	);
}
add_filter( 'drgrpg_join_old_guild_message', 'prefix_join_old_guild_message', 10, 3 );
```

### drgrpg_leave_guild_message
Use: Filter the notification message shown when a player leaves a guild.

Example:
```
function prefix_leave_guild_message( $message, $guild_name ) {
	return sprintf(
		__( 'Gonna miss you in the %s Guild, but you can always come back at the same level.', 'my-theme' ),
		$guild_name
	);
}
add_filter( 'drgrpg_leave_guild_message', 'prefix_leave_guild_message', 10, 2 );
```

### drgrpg_new_guild_level_message
Use: Filter the notification message shown when player gains a new guild level.

Example:
```
function prefix_new_guild_level_message( $message, $guild_name, $guild_level ) {
	return sprintf(
		 __( 'Awesome! You are now level %d in the %s Guild!', 'my-theme' ),
		$guild_level,
		$guild_name
	);
}
add_filter( 'drgrpg_new_guild_level_message', 'prefix_new_guild_level_message', 10, 3 );
```

## Skill Related Filters

### drgrpg_new_skill_message
Use: Filter the message shown when a player learns a new skill.

Example:
```
function prefix_new_skill_message( $message, $skill_name ) {
	return sprintf(
		__( 'You now know the %s skill.', 'my-theme' ),
		$skill_name
	);
}
add_filter( 'drgrpg_new_skill_message', 'prefix_new_skill_message', 10, 2 );
```

## Item Related Filters

### drgrpg_not_enough_gold_message
Use: Filter the message shown when a player tries to buy an item but doesn't have enough gold.

Example:
```
function prefix_not_enough_gold_message( $message, $price ) {
	return sprintf(
		__( 'The price is %s gold. Try again when you have more money.', 'my-theme' ),
		$price
	);
}
add_filter( 'drgrpg_not_enough_gold_message', 'prefix_not_enough_gold_message', 10, 2 );
```

### drgrpg_bought_item_message
Use: Filter the message shown when a player successfully purchases a new item.

Example:
```
function prefix_bought_item_message( $message, $item, $price ) {
	return sprintf(
		__( 'Here you go! You bought a %s for only %s gold.', 'my-theme' ),
		$item,
		$price
	);
}
add_filter( 'drgrpg_bought_item_message', 'prefix_bought_item_message', 10, 3 );
```