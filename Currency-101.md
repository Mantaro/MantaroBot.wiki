# PLEASE NOTE THAT THIS WIKI IS VERY MUCH INCOMPLETE AND IN THE WORKINGS
# Basics
## Items and their uses
Please note that every item **not** listed here does not have any use and is merely for collecting.\
All of these items (if not outlined otherwise) can be used with `~>useitem <item name>` where item name is either the emote they use in discord, part of the name or the full name **in quotes**. Additionally potions and fishing bait can be stacked with `~>useitem <item name> -amount X` 

| Icon | Name | Use/Description
|:-----------:|:-----------:|:-----------:|
| <img src="https://canary.discordapp.com/assets/771f1b2ac96411a6c12b14ed3d0279ba.svg" width="64"/> | Haste Potion | Can be bought. Allows you to collect more stuff from commands like loot for 2 sessions*. |
| <img src="https://canary.discordapp.com/assets/2113c50fce3233fa9f9095bae3d314b4.svg" width="64"/> | Milky Potion | Can be bought. Used to clear **all** active potion effects. |
| <img src="https://canary.discordapp.com/assets/de1a2435b75d7424d1b2b907114ae688.svg" width="64"/> | Energy Beverage | Can be bought. Gives less chance of a pickaxe breaking while mining. Lasts only 3 mining sessions*. |
| <img src="https://canary.discordapp.com/assets/deb1db01d54ee99ef50ceccc9aa79bfd.svg" width="64"/> | Mop | Can be bought. Used to clear your current dust level. More details after the casting section. |
| <img src="https://canary.discordapp.com/assets/4829c20f23f41db51bc88122046d9759.svg" width="64"/> | Waifu Pill | Can be bought. Gives you a significant advantage on mine and fish if one of your waifus (additional info in another section) is valued at over 10 million. Lasts 5 sessions*. |
| <img src="https://canary.discordapp.com/assets/d9142d48843740db6d3f3f5d2900a1da.svg" width="64"/> | Fishing Bait | Can be bought. Gives you a higher chance of catching fish. |
| <img src="https://canary.discordapp.com/assets/5d1c4702f5cfaccd74882f2598c4ba0e.svg" width="64"/> | Fishing Rod**<sub>a</sub> | Regular one can be bought, better ones can be casted. Allows you to use the fish command. |
| <img src="https://canary.discordapp.com/assets/4d61ad14c090b4d6a2d1c989d78bc273.svg" width="64"/> | Pickaxe**<sub>a</sub> | Regular one can be bought, better ones can be casted. Allows you to use the mine command. |
| <img src="https://canary.discordapp.com/assets/8fcc8d0ef94613a8b00f6caa0c615037.svg" width="64"/> | Slot Ticket** | Can be bought. Used with the slot command in place of credits further info in the credit gaining section. |
| <img src="https://canary.discordapp.com/assets/7247ff3d7a609104aa79cf391ea269b6.svg" width="64"/> | Wrench | Can be bought. Allows you to use the cast command. |
| <img src="https://canary.discordapp.com/assets/2ae5d700ad126cd09e9ebe000f795c3d.svg" width="64"/> | Love Letter** | Given after marrying. Can be used to write a marry letter, more info in profile section. |
| <img src="https://canary.discordapp.com/assets/1af980baa9905025f174dace30ac031b.svg" width="64"/> | Ring** | Can be bought. Two of these are needed to propose a marriage, more info in profile section. |
| <img src="https://cdn.discordapp.com/emojis/316053940305133568.png" width="64"/> | Loot Crate | Dropped with 1% chance from loot. Contains various items and can be used with `~>opencrate` along side a bought crate key. More details below. |
| <img src="https://cdn.discordapp.com/emojis/490258140462579712.png" width="64"/> | Gem Crate | Dropped with 2% chance from mine. Contains various items and can be used with `~>opencrate gem crate` along side a bought crate key. More details below. |
| <img src="https://cdn.discordapp.com/emojis/493561539215753236.png" width="64"/> | Gem Premium Crate | Dropped with 2% chance from mine. Contains various items and can be used with `~>opencrate gem premium crate` along side a bought crate key. More details below. |
| <img src="https://cdn.discordapp.com/emojis/490258123966119958.png" width="64"/> | Fish Treasure | Dropped with 5% chance from fish. Contains various items and can be used with `~>opencrate treasure` along side a bought crate key. More details below. |
| <img src="https://cdn.discordapp.com/emojis/493561539450896394.png" width="64"/> | Premium Fish Treasure | Dropped with 5% chance from fish. Contains various items and can be used with `~>opencrate premium treasure` along side a bought crate key. More details below. |

\* A sessions lasts as long as you do not find any items/credits or until you are told it ended. Beverage sessions last exactly one use of the command each.\
\*\* Does nothing when used with ~>useitem.\
<sub>a</sub> All variations of this item included. 
## Market
The market is rather simple to use. You can use just `~>market` to show a list of all items and `~>market buy <amount> <item>` and `~>market sell <amount> <item>` to buy and sell. (Using all as

![](https://i.imgur.com/trdJoXE.png)

Additionally you can use `~>market price <item>` to view a specific item's sell and buy price. You can also get rid of items completly (for instance if they can't be sold) with `~>market dump <amount> <item>`.
## Casting & Dust Level
Casting allows you to gain more powerful tools like Pickaxes and Fishing Rods. You can start by viewing a list of all castable items with `~>cast ls` (note that is a lowercase L).\
Casting an item requires you to buy a wrench from the market and your wrench may break in the process.\
You cast an item buy typing `~>cast <item>`, no you cannot cast multiple ones at onces (yet, it's planned).\
All casting ingredients can either be found while mining/fishing or be bought for a comprehensive list of items found by command look [here](https://github.com/Mantaro/MantaroBot/wiki/Collectable-Items)

You however may notice that while using commands you occasionally collect dust and your dust level increases. Reaching 97% Dust will prevent you from using cast all together until you buy a mop from the market and use it with `~>useitem mop` to clear all your dust. 
## Crates
As shown above there is 3 types of Crates, 2 of which have a Premium version: `Loot Crate`, `Gem Crate`, `Fish Treasure`.\
While we will not outline 100% what they contain, we will explain what type of items you may expect.

Fish Treasures may contain any item related to fishing, like fishint Rods, fish or even Sharks. With premium containing better items.\
Gem Crates work identical but with Mine items, like Pickaxes, Gem Fragments and such. Also with Premium containing better items.\
The generic loot crate may contain any item that you can find buyable on the market, with some exceptions i.E you may stumble across items you cannot buy.

To open a crate you just use `~>opencrate <name of the crate>`
## Profile, Balance and Reputation
The profile is basically your main point of all your stuff in Mantaro's currency. It holds all your items, your money, just about everything. You can simply view it with `~>profile`, or someone else's with `~>profile <mention/name>`.

You can also customize your profile by choosing your own description `~>profile description set <your text here>`. If you are premium you can even change the order of how and what things are displayed using `~>profile widgets`, just using that will give you instuctions of how to use it.\
Additionally you can configure a timezone you live in using `~>profile timezone <timezone handle>`. As well as add a birthday using `~>birthday dd/mm/yyyy`. You can even change the badge displaying at the very top but more info about that in the badges section way below.

You can also marry a user when you own 2 Rings. Simply type `~>marry <mention>`, they then have to accept your marriage if they do their discord handle will show up on your profile. And you may write a letter and have bonuses for giving them your daily. To write a letter you have to be the person that propsed and write `~>marry createletter <text>`. This letter will then show on `~>marry status`.\
You may also end your marriage by typing `~>divorce`.

You can view all sorts of stats involving your activity in Currency using `~>profile stats`.\
Using `~>profile lang <lang handle>` you can also configure how Mantaro talks specifically to you. `~>lang` for more info on that.

While your profile may show all of the info it may not do that very detailed. Using commands like `~>balance` and `~>inventory` you can get a closer/quicker look at your or someone else's balance and inventory.

Finally, reputation. First of all what is Reputation?\
Reputation is basically just a number that you can be proud of, it does not serve a dedicated purpose other than having a leaderboard. Every 12 hours someone can use `~>rep <mention/name>` to rep a user.\
Why should you care?\
Well honestly there is not much of a reason to care unless you like to compete with the leaderboard (More info down below in the leaderboard section).

# ~~Repairing Items~~
<sub>This will be documented shortly after the release of Mantaro 5.3 as it is not currently available within Mantaro. This section merely serves to show this feature will exist and to reserve the place in the order.</sub>

# How to gain credits
## Daily
There are various way to gain credits within Mantaro the most notable one being `~>daily`, which you can run every 24 hours for a base of 150$. However if you run daily consecutively every 24 hours your streak will increase eventually gaining your more money up to a cap of 1000$.\
Failing to collect your daily for 48 hours results in your streak being reset to 0.\
You can also give the money to someone else (will not affect your streak) yielding them ever so slightly more. To do so simply mention them while running the command.

## Loot
Loot is another command which can be used to gain easy credits. You can run it using `~>loot` every 4 minutes for about 0-100$ (more when a premium user).\
In certain conditions you can even find unique items as outlined [here](https://github.com/Mantaro/MantaroBot/wiki/Collectable-Items#looting).

## Gamble
Gamble is arguably the best for making fast money however it does come with a risk.\
You can initiate a gamble by using `~>gamble X` where X is any number between 100 and 275 Million (X can also be "all", "half" or "quarter" for the respective amount of your total credits).\
With a bit of luck you get to keep what you bet and win some extra credits, if you are out of luck you lose it all though (Chances may vary based on amount bet).\
One thing to note is that once you have reached 10.737.418.235 credits you cannot bet at all until you drop below this amount.

## Slots
Slot is very similar to gamble how ever it has a higher chance at the cost of a lower multiplier.\
You can roll the slots using `~>slots X` where X is any number between 25 and 175 Million.\
You can also make use of slot tickets which you can buy from the market. You can however not combine tickets with credits and vice versa. Tickets can be used by issuing the command like so: `~>slots -useticket` or `~>slots -useticket -amount X` for multiple.

## Mine
Mining allows you to make some profit by (auto)selling some minerals.\
You can start mining after you buy or casting a pickaxe. You will gain a random amount of credits or be met with your pickaxe breaking. Additionally you may find some additional items a list of which can be found [here](https://github.com/Mantaro/MantaroBot/wiki/Collectable-Items#mining) where better pickaxes have a chance of dropping better stuff. Some of these items can be used in casting.

## Fish
Fish is similar to mine, you can use it after buying or casting a fishing rod.\
You will find a random fish which you can either collect or sell, with some luck you will also find other items or rare fish which are all outlined [here](https://github.com/Mantaro/MantaroBot/wiki/Collectable-Items#fishing) where better fishing rods will yield better items. Some of these items can be used in casting.

## Games
Mantaro offers 3 types of games which can each earn you a little bit of money.\
All of the games below (with the exception of trivia) can be started using `~>game <type>`
You can start multiple instances of a single game using `~>game multiple <type> <amount>`\
You can start muttiple games in a lobby using `~>game lobby <types>` for instance `~>game lobby pokemon, trivia`\
You can play with people by simply mentioning them at the very end of the command.

### Trivia
Unlike the other game commands this one is used by typing `~>trivia` or `~>trivia <difficulty>` where difficulty can be easy, medium or hard.\
However if you want to play multiple instances after another or have it be part of the lobby you would still refer to the above. (Note that appending the difficulty works on multiple and lobby as well using `-diff <difficulty>`)

Trivia is essentially a game of answering the asked question. Depending on the difficulty you will be rewarded with about 
45 or about 55 credits. You get 2 attempts to solve normal questions and one for true and false questions.\
Due to technical limitations you may not specify a category.

### Pokeguess (Who is that pokemon)
You can start this game with `~>game pokemon`.\
Pokeguess is a simple game of being shown a silhouette of a specific pokemon (and sometimes a very specific form of it).\
You then get 4-5 attempts to guess the pokemon correctly. If you do so you will be rewarded with about 60 credits.

### Number
You can start this game with `~>game number`.\
This is by far the hardest game. You will be asked to guess a number between 0 and 150 within 5 attemots and 30 seconds.\
You will get hints whether or not the number is lower or higher than you last guess. Guessing right will reward you about 95 credits.

### Character
You can start this game with `~>game character`.\
In this game you will be shown an anime character. You then get 4-5 attempts to guess either their full name or their first name. Guessing correctly will grant you about 45 credits.

# ~~Seasons~~ 
<sub>This will be documented shortly after the release of Mantaro 5.3 as it is not currently available within Mantaro. This section merely serves to show this feature will exist and to reserve the place in the order.</sub>

# Transferring
You may at any time transfer a certain amount of credits to any user, with a maximum of 536 million at once, using `~>transfer <amount> <mention>`. Please note that we deduct a cost of 8%. Additionally players who have 9.6 Billion or more credits may not receive any money by transfers.

You can also transfer items to another user using `~>itemtransfer <mention> <amount> <item>`. Some items may not be transfered though, and you cannot make them exceed 5000 items.

Additionally we offer a way for transfering your *entire* profile. But before you request this read on.\
In order to be eligble to a player transfer you need to verify that *both* accounts are owned by *you*.\
Additionally you need to state the reason as to why you want to transfer.\
In the event that your old account has been banned/disabled from discord you will have to provide the reason/explanation provided by discord as to why.\
You need to bring patience as there is only one person capable of doing this.
# Leaderboards
Mantaro offers a variety of leaderboard you can compete on including: `gamble earnings`, `slots earnings`, `gamble (wins)`, `slots (wins)`, `waifuvalue`, `rep`, `(times waifu) claim(ed)`, `games (wins)`, `(daily) streak`, `lvl`, `money`

To view the gamble and slot earnings top 10 players simply type `~>leaderboard`.
For the remaining ones listed you can type `~>leaderboard` + whatever you see above (excluding the brackets). For instance `~>leaderboard gamble`.

Note that at times the leaderboard may show less players than 10. This is due to some hard to explain technical reasons.
# Badges
While using Mantaro's currency you may stumble across the fact that you have earned badges. Badges essentially are achievements with no reward. They vary in hardness. Some even are tied to riddles and you won't know how to get them based on other people's badge list. For more information regarding badges you can click [here](https://github.com/Mantaro/MantaroBot/wiki/Badge-reference-and-documentation).
# Premium Influence
Premium status for users influences the currency in very specific ways and we may here and there have mentioned some parts of it. However there is more that premium can do. For the sake of not making this wiki any longer you may view what premium does [here](https://github.com/Mantaro/MantaroBot/wiki/Premium-Perks).
# Waifu System
The waifu system of Mantaro basically allows you to "claim" (please note that this does not imply any relationships or real life events) users for whatever they are worth. Why would you care? Well, the only real reason to care is either the Waifu Pill item mentioned above or to show off how expensive the people you "own" are. It is however noteworthy that you cannot sell waifu's and unclaiming them actually requires you to pay money. They are also are not unique to you, one user can claim a user you already claimed.

### How do you claim a user?
This is actually rather easy you simply type `~>waifu claim <mention>`. You will then spend the money that user is worth to claim them. This will occupy a slot. By default you have 3 slots and you may buy up to 20 using `~>waifu buyslot`.

You can list the waifu's you have claimed at any time using `~>waifu ls` (this is a lowercase L).

### How do you unclaim a user?
It is almost as easy as claiming a user if you still share a server with said person. You simply have to type `~>waifu unclaim <mention>`. In the event that you do not share a server with a user you claimed anymore you will have to obtain their unique identifier (ID) which is **not** the numbers after the # in ther user handle. To find out how to get and what is an ID follow [these](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) instructions and then use the command as follows: `~>waifu unclaim <id>`.\
In the unlikely event that Mantaro itself does not share a server with the user anymore they will show up as Unknown User in your waifu list. You will be given their ID and can then use `~>waifu unclaim <id> -unknown`.

### How do I check someone else's waifu value and how do I raise my own?
To check your own or someone else's waifu value you can simply type `~>waifu stats` for your own or `~>waifu stats <mention/name>` for someone else.

In this menu you will see so called "weight values" and a reputation multiplier along your total performance points and your total value.\
You performance and value can be raised by increasing any of the weight values and or gaining more reputation (please note that a reputation multiplier below 1 gets treated as 1).\
For instance to raise your badge weight you would have to gain more badges. To raise your claim weight you would have to have yourself get waifu claimed and so on.\
This also means your total value can drop if any of these values decrease (the only ones that actually can decrease is money and claim).

# Note regarding Cheating/Exploiting/Selling stuff for real money/Etc.
## Regarding External Softwares, Macros, etc. (Cheating)
If you have been caught using any external software, Macros (yes Macros are cheating) or similar you are breaking our [Terms of Service](https://github.com/Mantaro/MantaroBot/wiki/Terms-of-Service) and also [Discord's Terms of Service](https://discordapp.com/terms).\
Very noteable is that automating your user account in any way using Discord API wrappers is a very bannable offense by discord. ([Context](https://support.discordapp.com/hc/en-us/articles/115002192352-Automated-user-accounts-self-bots-))

You will be blacklisted from using the bot and reported to discord in major cases.\
In minor cases you will be blacklisted from the bot and you may send a **polite** appeal. An appeal is **not** simply saying you won't do it again.

In very rare cases you may be blacklisted from the bot for being a huge d*ck to Developers or Helpers.\
In even rarer cases you may be blacklisted from the bot when you have been blacklisted on other bots.

## Regarding Exploiting bugs
If you are caught exploiting major bugs in Mantaro to gain an advantage we will reset your profile entirely.\
Depending on the situation you may even be blacklisted.\
Not reporting a major bug after having found it may cause us to misinterpret things. Your best bet is to simply report them.\
If you have reported the bug and accidently used it multiple times, you are fine. However intentionally using it multiple times is still a no-go despite reporting it.

## Regarding selling/buying stuff for real money
Under **no** circumstances are you are allowed to sell/buy *anything* related to Mantaro for real money (this includes crypto currency of any kind). This is to prevent scam. If you are being offered a trade like this report them immediately and do not trade with them.\
Falling for a scam like this will be faced with no support. You have been warned.

Offering such trades is a permanent blacklistable offense.