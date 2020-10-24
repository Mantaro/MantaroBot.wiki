# Info Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include the symbols <> or {} when executing any command.

**Permissions:**

* **Embed**: Mantaro requires the "Embed links" Discord permission.

**Emotes:**
* 🔧: Commands/subcommands with this emote are mostly technical commands. Its not likely you will have to use these commands as they are mostly for Developers and Helpers on the support server.


## `~>avatar {@mention/username/user tag}`
**Description:**<br>
Grab your own avatar or the given person's avatar.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Example(s):**<br>
* `~>avatar`
* `~>avatar @Kodehawa#3457`
* `~>avatar Kodehawa`

## `~>donate`
**Description:**<br>
Shows all of Mantaro's donation methods.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>donate`

## `~>help {command/category}`
**Description:**<br>
Get all commands or, if you specify a command, get more information on the command specified or if you specified a category, you will see all commands in that category.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Alias(es):**<br>
* `commands`
* `halp`

**Example(s):**<br>
* `~>help`
* `~>help cast`
* `~>help action`

## 🔧 `~>info`
**Description:**<br>
Get Mantaro's technical information.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es)**<br>
* `status`

**Example(s):**<br>
* `~>info`

## `~>invite`
**Description:**<br>
Get the invite necessary to add Mantaro to your server, The support server Invite, and the Patreon URL.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Example(s):**<br>
* `~>invite`

## `~>lang`
**Description:**<br>
Show info on how to change your language and what languages are available.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `language`

**Example(s):**<br>
* `~>lang`
* `~>language`

## `~>music`
**Description:**<br>
This will tell you how to properly use Mantaros music feature.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>music`

## `~>ping`
**Description:**<br>
Check how fast Mantaro is responding.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>ping`

## `~>prefix`
**Description:**<br>
See information about Mantaro's prefix.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>prefix`

## `~>roleinfo {role name}`
**Description:**<br>
Shows info about a given role. If no role is given it will give information on your highest role.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Example(s):**<br>
* `~>roleinfo`
* `~>roleinfo Member`

## `~>season`
**Description:**<br>
See information about how to take part in the seasons.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>season`

## `~>serverinfo`
**Description:**<br>
Check some server stats.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Alias(es):**<br>
* `guildinfo`

**Example(s):**<br>
* `~>serverinfo`
* `~>guildinfo`

## 🔧 `~>shard`
**Description:**<br>
Will tell you the current shard instance your guild is on (used for debugging).

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>shard`

## 🔧 `~>shardinfo`
**Description:**<br>
Check connectivity of all Mantaro shards (You wont really need this unless you are a Dev or Helper for Mantaro.)

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>shardinfo`

## 🔧 `~>stats <subcommand>`
**Description:**<br>
Get some stats about Mantaros VPS, most used commands, join/leave stats for guilds and usages or just general stats for Manataro. You must specify one of the subcommands to get information.

**Subcommand(s):**<br>
* `cmds`: This will show the bot's command usage.
* `nodes`: This will show Mantaro node statistics.
* `category`: This will show the bot's category usage.
* `lavalink`: This will show Lavalink node statistics.
* `usage`: This will show the bot's (and JVM) hardware usage.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Example(s):**<br>
* `~>stats cmds`
* `~>stats category`
* `~>stats usage`

## `~>support`
**Description:**<br>
Gives you a link to the support server.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>support`

## `~>userinfo {@mention/username/user tag}`
**Description:**<br>
Shows information about your or the given person's roles e.t.c.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Example(s):**<br>
* `~>userinfo`
* `~>userinfo @Kodehawa#3457`

## `~>vipstatus {mention}`
**Description:**<br>
Will show you the remaining time in days of your (or someone else) or the guilds premium perks.

**Subcommand(s):**<br>
* `guild`: Will show you the current guild's premium status.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Info-Commands#basic-knowledge).

**Alias(es):**<br>
* `premium`

**Example(s):**<br>
* `~>vipstatus`
* `~>vipstatus @Kodehawa#3457`
* `~>vipstatus guild`
