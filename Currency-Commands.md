# Currency Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include the symbols <> or {} when executing any command.

**Permissions:**

* **Embed**: Mantaro requires the "Embed links" Discord permission.
* **Emotes**: Mantaro requires the "Use External Emojis" Discord permission.
* **Reactions**: Mantaro requires the "Add Reactions" Discord permission.

**Emotes:**
* 💰: Commands/subcommands with this emote are a [Premium only feature](https://github.com/Mantaro/MantaroBot/wiki/Premium-Perks).

## `~>badges {@mention/username/user tag}`
**Description:**<br>
Shows a list of your own badges or a list of the badges from the given user. A full list of the badges can be found [here](https://github.com/Mantaro/MantaroBot/wiki/Badge-reference-and-documentation).

**Subcommand(s):**<br>
* `info <name>`: If this subcommand is used then it will show information on the specified badge.

**Requirements:**<br>
* This command requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Alias(es):**<br>
* `badge`

**Example(s):**<br>
* `~>badges`
* `~>badges @Kodehawa#3457`
* `~>badges info Miner`

## `~>balance {@mention/username/user tag}`
**Description:**<br>
Returns your current amount of money or the amount of money of the person that was given.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `credits`
* `bal`

**Example(s):**<br>
* `~>balance`
* `~>bal`
* `~>bal @Kodehawa#3457`

## `~>cast <item> {wrench} {-amount <amount>}`
**Description:**<br>
Cast various items. If a wrench isn't specified Mantaro will attempt to cast item with any available wrenches in your inventory.
Different wrenches have different amounts of items they can cast at the same time. For more in-depth information you can go to our [Currency 101 page](https://github.com/Mantaro/MantaroBot/wiki/Currency-101#casting--dust-level).

**Subcommand(s):**<br>
* `ls`: If this subcommand is used then it will show a list of all castable items.

**Requirements:**<br>
* This command requires you to have the items needed to cast the specified item.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `ls` subcommand requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>cast ls`
* `~>cast "diamond pickaxe"`
* `~>cast "comet gem" "sparkle wrench" 10`

## `~>chop`
**Description:**<br>
Use one of your axes to chop down trees.

**Requirements:**<br>
* This command requires you to have an axe equipped.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>chop`

## `~>daily {@mention/-check}`
**Description:**<br>
Claim your Daily credits. You can only claim them once every 24 hours. Mentioning someone will give your daily credits to them instead. The -check flag allows you to check if you daily is ready without claiming it.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `dailies`

**Example(s):**<br>
* `~>daily`
* `~>dailies`
* `~>daily @Kodehawa#3457`

## 💰 `~>dailycrate {-check}`
**Description:**<br>
Allows you to receive a random crate once per day. The -check flag allows you to check if you daily crate is ready without claiming it.

**Requirements:**<br>
* [**This is a Mantaro premium only feature**](https://github.com/Mantaro/MantaroBot/wiki/Premium-Perks).

**Example(s):**<br>
* `~>dailycrate`
* `~>dailycrate -check`

## `~>equip <item>`
**Description:**<br>
Allows you to equip an item (Picks, Rods or Axes).

**Requirements:**<br>
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>equip pick`
* `~>equip "diamond pickaxe"`

## `~>fish`
**Description:**<br>
Catch fish using one of your fishing rods.

**Requirements:**<br>
* This command requires you to have a rod equipped.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>fish`

## `~>gamble <all/half/quarter/amount/percentage>`
**Description:**<br>
Gamble your credits for possible profit.

**Requirements:**<br>
* This command requires you to have credits to gamble away.

**Example(s):**<br>
* `~>gamble all`
* `~>gamble half`
* `~>gamble quarter`
* `~>gamble 30`
* `~>gamble 30%`

## `~>inventory {@mention/username/tag/nickname} {-info/-calculate}`
**Description:**<br>
Shows your current inventory and item stats. Mentioning someone or typing someone's name/nickname/tag will show their inventory. 
Using -info will give you a longer more detailed response and using -calculate will show your your items worth.

**Requirements:**<br>
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `-info` option requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Alias(es):**<br>
* `inv`

**Example(s):**<br>
* `~>inventory`
* `~>inv`
* `~>inv @Kodehawa#3457`
* `~>inv -info`
* `~>inv -calculate`

## `~>iteminfo <item>`
**Description:**<br>
Provides you with information about an item.

**Requirements:**<br>
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>iteminfo "diamong pickaxe`

## `~>itemtransfer <@mention> <item> {amount}`
**Description:**<br>
Transfer one of your items to someone else.

**Requirements:**<br>
* This command requires you to have the item to be transfered.

**Alias(es):**<br>
* `transferitems`
* `transferitem`

**Example(s):**<br>
* `~>itemtransfer @Kodehawa#3457 "diamond pickaxe" 5`

## `~>leaderboard {money/rep/lvl/streak/claim/waifu/slots/gamble}`
**Description:**<br>
Returns the Top 10 for various statistics in Mantaro.

**Subcommand(s):**<br>
* `lvl`: If this subcommand is used then it will show the leaderboard for level.
* `money`: If this subcommand is used then it will show the leaderboard for money.
* `games`: If this subcommand is used then it will show the leaderboard for games.
* `rep`: If this subcommand is used then it will show the leaderboard for rep.
* `claim`: If this subcommand is used then it will show the leaderboard for claim.
* `waifuvalue`: If this subcommand is used then it will show the leaderboard for waifu value.
* `streak`: If this subcommand is used then it will show the leaderboard for daily streak.
* `slots`: If this subcommand is used then it will show the leaderboard for slots.
* `gamble`: If this subcommand is used then it will show the leaderboard for gamble.

**Requirements:**<br>
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Alias(es):**<br>
* `richest`
* `lb`

**Example(s):**<br>
* `~>leaderboard`
* `~>lb`
* `~>lb money`
* `~>leaderboard slots`

## `~>level {@mention}`
**Description:**<br>
Allows you to check your level or the level of someone else.

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>level`
* `~>level @Kodehawa#3457`

## `~>loot`
**Description:**<br>
Loot the chat for possible credits and items. Some items are only obtained via loot. Very rarely you will also be able to find a Loot Crate.

**Requirements:**<br>
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>loot`

## `~>market {sell/buy/dump} {amount/all/quarter/half} {item name/emoji}`
**Description:**<br>
Browse the Market. When used alone Mantaro will show you a list of all the items on the Market.

**Subcommand(s):**<br>
* `dump {amount} <item>`: If this subcommand is used then it will dump an item from your inventory.
* `common`: If this subcommand is used then it will filter the market to only show Common items.
* `tools`: If this subcommand is used then it will filter the market to only show Tool items.
* `potions`: If this subcommand is used then it will filter the market to only show Potion items.
* `buyable`: If this subcommand is used then it will filter the market to only show Buyable items.
* `pet`: If this subcommand is used then it will filter the market to only show Pet items.
* `sellable`: If this subcommand is used then it will filter the market to only show Sellable items.
* `price <item>`: If this subcommand is used then it will show the price of the specified item.
* `buy {amount/all/quarter/half} <item>`: If this subcommand is used then you will be able to buy an item from the Market.
* `sell {all/allof} <item>`: If this subcommand is used then you will be able to sell an item in the Market. If you use `all` you will **sell all your items**. If you use `allof` you will sell all your items of the specified item.

**Requirements:**<br>
* This command requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `dump` subcommand requires you to have the specified item on your inventory.
* The `buy` subcommand requires you to have the credits needed to buy the item.
* The `sell` subcommand requires you to have the specified item on your inventory.

**Alias(es):**<br>
* `shop`

**Example(s):**<br>
* `~>market`
* `~>market dump 2 Diamond`
* `~>market sell 2 Diamond`
* `~>market buy 2 Diamond`
* `~>market sell all`
* `~>market buy all Diamond`

## `~>mine`
**Description:**<br>
Use one of your pickaxes to mine minerals.

**Requirements:**<br>
* This command requires you to have a pick equipped.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>mine`

## `~>opencrate {crate name}`
**Description:**<br>
Open one of your Lootboxes.

**Requirements:**<br>
* This command requires you to have a crate key to open it. You can buy one from the market.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>opencrate`
* `~>opencrate "gem crate"`


## `~>pet`
**Description:**<br>
Allows you to buy a pet so you can take care of it. A pet will also help you out with other commands and give you several bonuses.

**Subcommand(s):**<br>
* `info <type>`: If this subcommand is used then it will show you more information on the specified pet type.
* `hydrate`: If this subcommand is used then it will hydrate your pet.
* `list`: If this subcommand is used then it will show you a list of the currently available pets and their abilities.
* `status`: If this subcommand is used then it will show you the current status of your pet.
* `pet`: If this subcommand is used then you will pet your pet.
* `rename <name>`: If this subcommand is used then it will rename your pet with the given name.
* `feed <food> {amount}`: If this subcommand is used then it will feed your pet the specified food.
* `remove`: If this subcommand is used then it will remove your pet and reset all your pet stats.
* `buy <name> <type>`: If this subcommand is used then it will buy and name your pet with the specified information.

**Requirements:**<br>
* Currently pets can only be bought if you are married, and you both have bought a house using the `marry` command. Pets will be expanded upon in later updates.
* This command requires [**Embed** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>pet info dog`
* `~>pet list`
* `~>pet buy Doggo dog`
* `~>pet status`

## `~>profile {mention/username/tag/nickname}`
**Description:**<br>
Look at your own or the given person's profile. 

**Subcommand(s):**<br>
* `stats`: If this subcommand is used then it will show all sorts of statistics about your usage of Mantaro's currency.
* `timezone <timezone>`: If this subcommand is used then it will set your timezone. If you don't know what your timezone is you can search it in Google.
* `description <desc>`: If this subcommand is used then it will change your current description.
* `lang {language code}`: If this subcommand is used then it will change the language in which Mantaro responds to you. Use `~>lang` to get a full list of the available language codes.
* 💰 `widgets {ls/reset}`: If this subcommand is used then it will change the order in which information is presented on your profile. You can also remove certain things from your profile.
* `hidetag`: If this subcommand is used then it will hide the tags (#xxxx) and IDs from your profile and your waifu list.
* `claimlock {remove}`: If this subcommand is used then it will lock you from being a waifu, meaning you can't be claimed anymore. You need to buy a claim key from the market to use this command. Use the `remove` option to become claimable once again.
* `autoequip {disable}`: If this subcommand is used then it will autoequip tools (Axe, Rod and Axe) when they break, assuming you have more of them in your inventory. Use the `disable` option to turn this off.
* `displaybadge <badge/reset/none>`: If this subcommand is used then it will change the current badge on display for your profile. Use the `reset` option to reset your badge. Use the `none` option to have no badge show up.

**Requirements:**<br>
* This command requires [**Embed** and **Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `widgets` subcommand is a [**Mantaro premium only feature**](https://github.com/Mantaro/MantaroBot/wiki/Premium-Perks).
* The `claimlock` subcommand requires you to have a claim key on your inventory.

**Example(s):**<br>
* `~>profile`
* `~>profile @Kodehawa#3457`
* `~>profile timezone GMT+2`
* `~>profile lang es_ES`
* `~>profile widgets header, credits, reputation, birthday, marriage, badges`

## `~>rep <mention/username/user tag>`
**Description:**<br>
Give someone Reputation.

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `reputation`

**Example(s):**<br>
* `~>rep @Kodehawa#3457`
* `~>rep Kodehawa#3457`
* `~>rep 155867458203287552`

## `~>repair <item> {wrench}`
**Description:**<br>
Allows you to repair broken items. If a wrench isn't specified Mantaro will attempt to cast item with any available wrenches in your inventory. For more in-depth information you can go to our [Currency 101 page](https://github.com/Mantaro/MantaroBot/wiki/Currency-101#repairing-items).

**Subcommand(s):**<br>
* `ls`: If this subcommand is used then it will show a list of all repairable items.

**Requirements:**<br>
* This command requires you to have the items needed to repair the specified item.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `ls` subcommand requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>repair ls`
* `~>repair "broken sparkle pickaxe" "sparkle wrench"`

## `~>salvage <item> {wrench}`
**Description:**<br>
Allows you to salvage broken items. If a wrench isn't specified Mantaro will attempt to cast item with any available wrenches in your inventory.

**Subcommand(s):**<br>
* `ls`: If this subcommand is used then it will show a list of all salvageable items.

**Requirements:**<br>
* This command requires you to have the broken item you specified.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `ls` subcommand requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>salvage "broken sparkle pickaxe"
* `~>repair "broken sparkle pickaxe" "sparkle wrench"`


## `~>slots {amount|-useticket {-amount <amount>}}`
**Description:**<br>
Uses the amount of credits specified to roll the slot machine (Minimum 50 and maximum 175000000). You can also buy a "Slot-Ticket" and use that instead.

**Requirements:**<br>
* This command requires you to have credits to gamble away.
* The `-useticket` option requires you to have Slot Tickets in your inventory.

**Example(s):**<br>
* `~>slots`
* `~>slots 420`
* `~>slots -useticket`
* `~>slots -useticket -amount 420`

## `~>transfer <mention> <amount>`
**Description:**<br>
Transfer someone money.

**Requirements:**<br>
* This command requires you to have credits to transfer.

**Example(s):**<br>
* `~>transfer @Kodehawa#3457 420`

## `~>unequip <pick/rod/axe>`
**Description:**<br>
Allows you to unequip previously equipped items. Depending on how damaged the item is, you may get a broken version of the item.

**Requirements:**<br>
* This command requires you to have an item equipped for the specified field.

**Example(s):**<br>
* `~>unequip pick`
* `~>unequip rod`
* `~>unequip axe`

## `~>useitem <item> {-amount <amount>}`
**Description:**<br>
Allows you to use certain items. Specifying -amount X will use X items instead of just one. For more in-depth information you can go to our [Currency 101 page](https://github.com/Mantaro/MantaroBot/wiki/Currency-101#items-and-their-uses).

**Subcommand(s):**<br>
* `ls`: If this subcommand is used then it will show a list of all useable items.

**Requirements:**<br>
* This command requires you to have the item you specified to be used.
* This command requires [**Emotes** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).
* The `ls` subcommand requires [**Embed**, **Emotes** and **Reactions** permissions](https://github.com/Mantaro/MantaroBot/wiki/Currency-Commands#basic-knowledge).

**Example(s):**<br>
* `~>useitem "Energy Beverage"`
* `~>useitem "Haste Potion` -amount 5`
