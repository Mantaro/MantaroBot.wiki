# Misc Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include the symbols <> or {} when executing any command.

**Permissions:**

* **Embed**: Mantaro requires the "Embed links" Discord permission.
* **Reactions**: Mantaro requires the "Add Reactions" Discord permission.



## `~>8ball <question>`
**Description:**<br>
Ask the magic 8ball a question.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `8b`

**Example(s):**<br>
* `~>8ball Will Mantaro ever be consistent?`

## `~>createpoll <-options <options1>,<option2>,..> <-time <time>> <-name <name>> {-image <url>}`
**Description:**<br>
Create a poll with options. The person that created the poll can cancel it by typing `&cancelpoll`. If an url is used then it must be a direct link to the image. The maximum poll runtime is 45 minutes.

**Requirements:**<br>
* This command requires [**Embed** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Misc-Commands#basic-knowledge).

**Alias(es):**<br>
* `poll`

**Example(s):**<br>
* `~>createpoll -options Hi,Bye -time 30s -name Test`

## `~>iam <name>`
**Description:**<br>
Applies a self-assignable role to you or lists all self-assignable roles. Roles have to be added by an Admin one of the `opts` commands.

**Subcommand(s):**<br>
* `list/ls`: This will show you a list of the currently available self-assignable roles on the server.

**Requirements:**<br>
* This command requires a self-assignable role to have been setup on the server.

**Alias(es):**<br>
* `autoroles`

**Example(s):**<br>
* `~>iam Red`
* `~>iam list`

## `~>iamnot`
**Description:**<br>
Removes a self-assignable role from you.

**Requirements:**<br>
* This command requires a self-assignable role to have been setup on the server.

**Example(s):**<br>
* `~>iamnot Red`

## `~>randomfact`
**Description:**<br>
Send a random fact.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `rf`

**Example(s):**<br>
* `~>randomfact`
* `~>rf`
