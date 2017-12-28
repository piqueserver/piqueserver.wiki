## Config.json

( Modified slightly from the [pyspades wiki page](https://github.com/infogulch/pyspades/wiki/Config-Dot-Txt). )

`config.json`, the main server configuration file, is a text file in [JSON](http://www.json.org/) format. You can edit it with any text editor such as Notepad++, nano, gedit, vim, emacs...

Warning to new users: do not use office software such as Microsoft Word or Libreoffice for editing, since they don't
like plain text files, and using Notepad on Windows is _not recommended_ (it messes with the formatting, and will
probably display in one long line of text).

The default configuration will include a working example `config.json` to use as a base for working off.

In the JSON format, each parameter contains a key name (for example "name", "map", or "max_players") followed by the data, followed by a comma at the end. So a single entry looks like this

    "name" : "pyspades server",

Make sure to have exactly one comma at the end of every entry except the last. *If you have a missing comma in the middle, multiple commas, or an extra comma at the end, piqueserver will be unable to read the config and give tons of error messages when you run it.* It will try to give you an indication in the message of what and where the problem is though, so don't panic!

So here is an explanation of each paramater in the config file:


### name

This is the name of the server given to the server browser(the AoS play page, 50D, Spadille, etc.) It is also accessible in the MOTD text with the keyword :

    %(server_name)s

### motd

This text is the "message of the day," shown when players join the game. 
Each comma-separated line corresponds to a line shown in the in-game chat.

           "Welcome to %(server_name)s! See /help for commands.",
            "Map is %(map_name)s by %(map_author)s.",
            "(server powered by pyspades)"

Each of the special keywords (**%(server_name)s** etc.) corresponds to other parameters(server name, the map title and author).

### help

This is the text shown by the /help command. If not defined, /help will just display a list of the available commands.

### rules

This is the text shown by the /rules command.

### tips

A line picked at random from this text will be shown every tip_frequency minutes.

### tip_frequency

How often the tip will be shown, in minutes. 0 means no tips. Default 5.

### max_players

The maximum number of players on the server. Don't go over 32 players; the AoS client is not designed to support more. Default 32.

### max_connections_per_ip

Limits how many players can connect from the same IP address. 0 disables this limit. Default 0.

### cap_limit

The number of intel captures before the game is won. Default 10.

### map

The name of a map to play, without the ".vxl" extension. The VXL files are stored in **<pyspades root>/maps**. If there is a .txt file with the same name it will be used to provide a title, author, and map metadata.

pyspades has a random map generator which can be accessed with the map name "random".

### respawn_time

The number of seconds before a player respawns. Default 5.

### master

'true' allows your server to connect to the master server and be shown on server browsers. 'false' disables this, if you want a private game.

### ip_getter

Optional setting defining a custom url to use to find the server's public ip address. Eg. `"ip_getter": "https://api.ipify.org"`. If this is set to an empty string, IP getting is disabled.

Note: this url must return solely the ip address in the response body.

### friendly_fire

true (without quotes) enables friendly fire.
false (without quotes) disables friendly fire.
"on_grief" (with quotes) emulates vanilla AoS behavior: friendly fire is on after block destruction.

### grief_friendly_fire_time

The number of seconds a player is vulnerable to friendly fire in "on_grief" mode.

### teamswitch_interval

Forces players to wait a number of minutes before being able to switch back again after they switched teams.

0 disables the cooldown.
"never" completely disables team switching, and you only get to pick a team when you join.

### passwords

User accounts and their associated passwords. When playing, a player may log into an account by typing 

    /login <password> 

Pyspades provides two types of accounts currently: "admin" and "trusted". Each account can have a list of passwords:

    "admin" : ["password","sesame","watermelon"],
    "trusted" : ["semisecret","coolness"]

You can use different passwords for different people, so that the server may be easily secured if one of them turns rogue or loses the password.

The admin account can use all the admin commands and is safe from votekicking. Trusted users cannot be votekicked, but do not have any other powers.

### scripts

Pyspades ships with a set of scripts you can use to customize the features of your server. They are loaded in order, "on top of" each other.

See [[Scripts]] for more.

### ssh

This controls [ssh](http://en.wikipedia.org/wiki/Secure_Shell) access to the server.

### status_server

This enables functionality that returns game status(players, teams, scores, etc.) as JSON data when an HTTP GET is requested.

### server_prefix

When the server sends messages to users, the message is prefixed with the characters in server_prefix.

### user_blocks_only

Controls whether users can affect the map's initial blocks.

### logfile

The file where the server log is recorded. Relative paths are resolved relative to the configuration directory. For example if the logfile is `./logs/log.txt`, this will be in the `logs` subdirectory of the config directory.

### balanced_teams

If 0, any permutation of teams is allowed. If 1 or greater, team balance is enforced with the algorithm:

    abs(green_team_players - blue_team_players) <= balanced_teams

### login_retries

The number of /login attempts allowed before users are auto-kicked. Default 3.

### votekick_percentage

The required votes to succesfully votekick a player, as a percentage of the total amount of players in the server. Default 25 (percent).

### votekick_ban_duration

The duration in minutes of a sucessful votekick ban. 0 means votekicks will only kick and not ban.

### irc

Enables an IRC chatbot that reports server events in the given channel.

### rollback_on_game_end

If true and the rollback script is included, when a match ends (cap limit hit) a rollback of the entire map automatically begins, restoring it to its original state.
