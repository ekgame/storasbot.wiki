# Command usage
All commands use the `$` prefix or `@StorasBot` mention. For example: `$help bin` or `@StorasBot help bin` will both print the `bin` command usage. Later, there may be an option to change the prefix to some other character(s).

If you ***misspell or misuse*** a command and the bot replies with an error message, you can ***edit the message*** (by pressing the up-arrow on your keyboard) and it will be executed again. 

# Commands
|Command|Alias|Description|Example|Required permission|
|---|---|---|---|---|
|`bin <arguments>`| |Interaction with the bin function.|`bin random`|*Contextual*|
|`eval <expression/code>`|`exec`|Executes a JavaScript expression or some code.|`eval 2 + 2`|Everyone|
|`help <command> [<flags>]`|`?`|Shows the usage and description of a command.|`help bin`|Everyone|
|`prune <number> [<user>]`|`clear`|Removes a *number* of recent message. Optionally, you can provide the user who's messages you want to delete.|`prune 5 @ek`|Manage messages|
|`osu/taiko/catch/mania <user>[,<user>,...]`|`oss, ctb`|Shows osu! standard user info. Optionally, specify multiple users (separated by comma) to compare their stats.|`osu ekgame, Cookiezi`|Everyone|
|`roll`|`dice`|Generates a random number between 1 and 100.|`roll`|Everyone|
|`roll <max>[ <max> ...]`|`dice`|Generates a random number between 1 and *max*. Multiple maximums may be separated by spaces.|`roll 10 100`|Everyone|
|`roll <n>d<max>[ <n>d<max> ...]`|`dice`|Generates <n> random numbers between 1 and *max*. Multiple of these may be separated by spaces. You can mix the "<n>d<max>" and "<max>" in the same command. |`roll 4d20 500 2d7 20`|Everyone|
|`server`|`guild`|Displays some information about the server.|`server`|Everyone|
|`track <arguments>`||Manage osu! leaderboard tracking.|`server`|*Contextual*|
|`xkcd [<id>]`||Shows a specified xkcd commic. If there is no id specified, a random one will be shown.|`xkcd 518`|Everyone|
