# Filters
The majority of the game's text is able to be changed through JavaScript, and all of it may be able to in the future, but for now some of the text must be changed with WordPress filters. They are all listed below with examples of their use.

## drgrpg_join_new_guild
Use: Filter the notification message shown when a player first joins a guild.
Example:
```
function yourprefix_join_new_guild( $message, $guild_name ) {
	return "Hey! Welcome to the $guild_name Guild!";
}
add_filter( 'drgrpg_join_new_guild_message', 'yourprefix_join_new_guild', 10, 2 );
```

## drgrpg_join_old_guild
Use: Filter the notification message shown when a player rejoins a guild they were previously a member of.
Example:
```
function yourprefix_join_old_guild( $message, $guild_name, $guild_level ) {
	return "Welcome back to the $guild_name Guild! You're still at level $guild_level of course!";
}
add_filter( 'drgrpg_join_old_guild_message', 'yourprefix_join_old_guild', 10, 3 );
```