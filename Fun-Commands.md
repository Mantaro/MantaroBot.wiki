# Fun Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include the symbols <> or {} when executing any command.

**Permissions:**

* **Embed**: Mantaro requires the "Embed links" Discord permission.
* **Emotes**: Mantaro requires the "Use External Emojis" Discord permission.
* **Reactions**: Mantaro requires the "Add Reactions" Discord permission.



## `~>anime <name>`
**Description:**<br>
Searches for the anime specified using [Kitsu.io](https://kitsu.io/).
You will be given a list of search results using the indicated anime. After this you will have to type the number related to the option you wish to see more information for.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Fun-Commands#basic-knowledge).

**Alias(es):**<br>
* `animu`

**Example(s):**<br>
* `~>anime One Piece`
* `~>anime Hunter x Hunter`

## `~>character <name>`
**Description:**<br>
Searches for the anime character specified.
You will be given a list of search results using the indicated character. After this you will have to type the number related to the option you wish to see more information for.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Fun-Commands#basic-knowledge).

**Alias(es):**<br>
* `char`

**Example(s):**<br>
* `~>character Luffy`
* `~>character Gon`

## `~>coinflip <times>`
**Description:**<br>
Flip the coin once or multiple times.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>coinflip`
* `~>coinflip 50`

## `~>divorce`
**Description:**<br>
Attend the single life again.

**Requirements:**<br>
* This command requires you to be married beforehand.

**Example(s):**<br>
* `~>divorce`

## `~>love <@mention> {@mention}`
**Description:**<br>
Calculate the love between two people. You can either mention one user (matches with yourself) or two (matches 2 users).

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>love @Kodehawa#3457`
* `~>love @Kodehawa#3457 @Haxiz#4470`

## `~>marry <mention>`
**Description:**<br>
Marry someone. The person you marry also appears on your profile.

**Subcommand(s):**<br>
* `status`: This will show you the status of your marriage.
* `timezone <timezone>`: This will set the shared timezone for your marriage.
* `createletter <content>`: This will create your love letter for your partner.
* `buyhouse <name>`: This will buy a shared house for your marriage.
* `buycar <name>`: This will buy a shared car for your marriage.

**Requirements:**<br>
* This command requires 2 rings to be in your inventory to marry someone.
* The `status` subcommand requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Fun-Commands#basic-knowledge).

**Alias(es):**<br>
* `marriage`

**Example(s):**<br>
* `~>marry @Kodehawa#3457`
* `~>marry createletter This is my letter!`
* `~>marry status`
* `~>marry buyhouse Our House`

## `~>ratewaifu <text>`
**Description:**<br>
Rate your waifu from 0-100.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `rw`

**Example(s):**<br>
* `~>ratewaifu Kode`

## `~>roll {times} {-amount <amount>} {-size <dice size>}`
**Description:**<br>
Roll the dice. The `times` field allows you to use Dice Format or to select how many times a normal dice will roll.<br>
Dice Format is formed like this: `<amount>d<size>` <br>
The other option is to use the `-amount` field to specify how many times the dice will roll, and the `-size` to specify the size of the dice.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>roll`
* `~>roll 5`
* `~>roll -amount 4`
* `~>roll -amount 1 -size 20`
* `~>roll 1d20`
* `~>roll 5d1000`

## `~>waifu`
**Description:**<br>
Manage your waifus. Using the command on its own (no subcommands) will show you a list of your own waifus.

**Subcommand(s):**<br>
* `stats`: This shows you your current waifu status and values.
* `buyslot`: This lets you buy one more waifu slot. You can have a max of 20 slots.
* `claim <mention/id>`: This lets you claim an user as your waifu.
* `optout`: This will opt you out **completely** from the waifu command. **YOU CANNOT UNDO THIS**. You will become unclaimable and you wont be able to claim people either.
* `unclaim <mention/id>`: This lets you unclaim an user. You can also use User ID's to unclaim people you do not share servers with. Check our FAQ on unclaiming ["Unknown Users"](https://github.com/Mantaro/MantaroBot/wiki/FAQ#10--can-i-unclaim-people-who-i-no-longer-share-a-server-with-or-that-show-as-unknown-user-waifu-command) for more help.

**Requirements:**<br>
* This command requires [**Embed** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Fun-Commands#basic-knowledge).
* The `buyslot` subcommand requires you to have enough credits to buy more slots.
* The `claim` subcommand requires that the user you are trying to claim is not claim locked.
* The `unclaim` subcommand requires you to have enough credits to unclaim the user.

**Alias(es):**<br>
* `waifus`

**Example(s):**<br>
* `~>waifu`
* `~>waifu stats`
* `~>waifu buyslot`
* `~>waifu claim @Kodehawa#3457`
* `~>waifu unclaim @Kodehawa#3457`
* `~>waifu optout`
