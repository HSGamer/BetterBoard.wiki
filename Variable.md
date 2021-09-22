# Info
* Variable (or sometimes Placeholder) is a special string that will be replaced to a value that is relative to the player.
* Variables can be seen as the string inside curly brackets `{}`. We will see some of these variables in the next section.
* You can use variables in your text by putting them in curly brackets. For example, `Hello {player}!` will say hello to the player, with `{player}` replaced to the player's name.
* You can also use [PlaceholderAPI's placeholders](https://www.spigotmc.org/resources/placeholderapi.6245/) as variables, simply by using its format (`%player_name%` for the player's name, etc).

# Built-in variables
* `{player}` returns the player's name
* `{uuid}` returns the unique id of the player
* `{online}` returns the number of online players
* `{max_players}` returns the max capacity of players in the server
* `{world}` returns the current world of the player
* `{world_env}` returns the environment of the current world of the player
* `{x}` returns the current X position of the player
* `{y}` returns the current Y position of the player
* `{z}` returns the current Z position of the player
* `{bed_world}` returns the current world of the player's bed
* `{bed_world_env}` returns the environment of the current world of the player's bed
* `{bed_x}` returns the current X position of the player's bed
* `{bed_y}` returns the current Y position of the player's bed
* `{bed_z}` returns the current Z position of the player's bed
* `{exp}` returns the experiences (XP) of the player
* `{level}` returns the level of the player
* `{exp_to_level}` returns the required XP to go to the next level
* `{food_level}` returns the food level of the player
* `{ip}` returns the IP address of the player
* `{biome}` returns the current biome in the player's current location
* `{ping}` returns the latency of the player's connection
* `{condition_<expression>}` returns the final value (result) after evaluating the `<expression>`