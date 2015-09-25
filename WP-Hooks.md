# Filters
The majority of the game's text is able to be changed through JavaScript, and all of it may be able to in the future, but for now some of the text must be changed with WordPress filters. They are all listed below with examples of their use.

## drgrpg_join_new_guild
Use: Filter the notification message shown when a player first joins a guild.

Example:
```
function yourprefix_join_new_guild( $message, $guild_name ) {
	$joined_guild_message = sprintf(  __( 'Hey! Welcome to the %s Guild!', 'my-theme' ),
		$guild_name
	);
	return $joined_guild_message;
}
add_filter( 'drgrpg_join_new_guild_message', 'yourprefix_join_new_guild', 10, 2 );
```

## drgrpg_join_old_guild
Use: Filter the notification message shown when a player rejoins a guild they were previously a member of.
Example:
```
function yourprefix_join_old_guild( $message, $guild_name, $guild_level ) {
	$joined_guild_message = sprintf(  __( 'Welcome back to the %s Guild! You\'re still at level %d of course!', 'my-theme' ),
			$guild_name,
			$guild_level
		);
	return $joined_guild_message;
}
add_filter( 'drgrpg_join_old_guild_message', 'yourprefix_join_old_guild', 10, 3 );
```