# Filters
The majority of the game's text is able to be changed through JavaScript, and all of it may be able to in the future, but for now some of the text must be changed with WordPress filters. Combat can also be modified with filters. They are all listed below with examples of their use.

In all the examples, make sure to change prefix_ to the function prefix you're using and 'text-domain' to your text domain.

## General Game Filters

### drgrpg_login_required
Use: Filter the message shown to users when they visit a page using the drg-game-window shortcode they are not logged in.

Example:
```php
function prefix_login_required_message( $message ) {
	return sprintf(
		wp_kses(
			__( 'Sorry, but you have to <a href="%s">login</a> before you can play the game.', 'text-domain' ),
			array( 'a' => array( 'href' => array() ) )
		),
		esc_url( wp_login_url( get_permalink() ) )
	);
}
add_filter( 'drgrpg_login_required', 'prefix_login_required_message' );
```

## Combat Related Filters
Combat will be changing quite a bit in the future, but a few filters exist to alter the damage players and enemies do to each other. This can be used to alter the difficulty level or make admin players take no damage from monsters.

### drgrpg_enemy_attack_power
Use: Alter the power of enemy's attack. This will still be lowered by player's defense.

Example:
```php
function prefix_alter_enemy_attack_power( $attack_power ) {
	return $attack_power * 0.5;
}
add_filter( 'drgrpg_enemy_attack_power', 'prefix_alter_enemy_attack_power' );
```

### drgrpg_player_attack_power
Use: Alter the power of player's normal attacks. This will still be lowered by enemy's defense.

Example:
```php
function prefix_alter_player_attack_power( $attack_power ) {
	return $attack_power * 1.25;
}
add_filter( 'drgrpg_player_attack_power', 'prefix_alter_player_attack_power' );
```

### drgrpg_player_skill_attack_power
Use: Alter the power of player's attacks using skills. This will still be lowered by enemy's defense.

Example:
```php
function prefix_alter_player_skill_attack_power( $attack_power ) {
	return $attack_power * 10;
}
add_filter( 'drgrpg_player_skill_attack_power', 'prefix_alter_player_skill_attack_power' );
```

## Guild Related Filters

### drgrpg_join_new_guild_message
Use: Filter the notification message shown when a player first joins a guild.

Example:
```php
function prefix_join_new_guild_message( $message, $guild_name ) {
	return sprintf(
		__( 'Hey! Welcome to the %s Guild!', 'text-domain' ),
		$guild_name
	);
}
add_filter( 'drgrpg_join_new_guild_message', 'prefix_join_new_guild_message', 10, 2 );
```

### drgrpg_join_old_guild_message
Use: Filter the notification message shown when a player rejoins a guild they were previously a member of.
Example:
```php
function prefix_join_old_guild_message( $message, $guild_name, $guild_level ) {
	return sprintf(
		 __( 'Welcome back to the %s Guild! You\'re still at level %d of course!', 'text-domain' ),
		$guild_name,
		$guild_level
	);
}
add_filter( 'drgrpg_join_old_guild_message', 'prefix_join_old_guild_message', 10, 3 );
```

### drgrpg_leave_guild_message
Use: Filter the notification message shown when a player leaves a guild.

Example:
```php
function prefix_leave_guild_message( $message, $guild_name ) {
	return sprintf(
		__( 'Gonna miss you in the %s Guild, but you can always come back at the same level.', 'text-domain' ),
		$guild_name
	);
}
add_filter( 'drgrpg_leave_guild_message', 'prefix_leave_guild_message', 10, 2 );
```

### drgrpg_new_guild_level_message
Use: Filter the notification message shown when player gains a new guild level.

Example:
```php
function prefix_new_guild_level_message( $message, $guild_name, $guild_level ) {
	return sprintf(
		 __( 'Awesome! You are now level %d in the %s Guild!', 'text-domain' ),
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
```php
function prefix_new_skill_message( $message, $skill_name ) {
	return sprintf(
		__( 'You now know the %s skill.', 'text-domain' ),
		$skill_name
	);
}
add_filter( 'drgrpg_new_skill_message', 'prefix_new_skill_message', 10, 2 );
```

## Item Related Filters

### drgrpg_not_enough_gold_message
Use: Filter the message shown when a player tries to buy an item but doesn't have enough gold.

Example:
```php
function prefix_not_enough_gold_message( $message, $price ) {
	return sprintf(
		__( 'The price is %s gold. Try again when you have more money.', 'text-domain' ),
		$price
	);
}
add_filter( 'drgrpg_not_enough_gold_message', 'prefix_not_enough_gold_message', 10, 2 );
```

### drgrpg_bought_item_message
Use: Filter the message shown when a player successfully purchases a new item.

Example:
```php
function prefix_bought_item_message( $message, $item, $price ) {
	return sprintf(
		__( 'Here you go! You bought a %s for only %s gold.', 'text-domain' ),
		$item,
		$price
	);
}
add_filter( 'drgrpg_bought_item_message', 'prefix_bought_item_message', 10, 3 );
```