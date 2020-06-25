# Mantaro Command Documentation

Since this is the first page that appears when you look up Mantaro, here it's the invite link: https://add.mantaro.site/

[_Click me to join the support server if you need more help!_](https://support.mantaro.site)

## Basic knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include either of them when executing the command.

**Permissions:**

* **DJ**: Anyone with the role "DJ" or the one who requested the Song.
* **Admin**: Anyone with the Role "Bot Commander" or the role Permission "Manage Server"
## Audio Commands

1. `~>forceskip`: Forces the song to be skipped. *Admin permissions required.*
<br></br>
<br></br>
2. `~>move {vc}`: Will move Mantaro to the Voice-Chat you specified. For example `~>move Music 1`. If no Voice-Chat was specified it will move Mantaro to the channel you are currently in.
<br></br>
<br></br>
3. `~>np`: Displays the song that is currently playing with timestamps.
<br></br>
<br></br>
4. `~>pause`: Pauses the music Player or unpause the player if already paused.
<br></br>
<br></br>
5. `~>play {soundcloud} <url/search term>`: Automatically connects Mantaro to your current Voice-Chat and plays the song you specified.
    * **Example 1:** `~>play https://www.youtube.com/watch?v=videoIDhere` will automatically play the given youtube video.
    * **Example 2:** `~>play Eden - Drowning.` will search "Eden - Drowning." on youtube and give 4 options to choose from. Typing 1, 2, 3, 4 or 5 will then play the selected song.
    * **Example 3:** `~>play https://soundcloud.com/interpret/songname` will automatically play the given soundcloud song.
    * **Example 4:** `~>play soundcloud Eden - Drowning.` will search "Eden - Drowning." on soundcloud and give 4 options to choose from. Typing 1, 2, 3,4 or 5 will then play the selected song.
<br></br>
<br></br>
6. `~>queue {clear}`: Displays the current queue or clears the full queue. (Use the reactions to jump between pages.)
    * **Example 1:** `~>queue` will return current song queue using the arrow reactions will change pages if multiple.
    * **Example 2:** `~>queue clear` will empty the whole queue and disconnect Mantaro from the Voice-Chat. *Requires DJ permisions*
<br></br>
<br></br>
7. `~>removetrack <tracknumber/trackrange/first/next/last>`: Removes given track(s) from the queue.
    * **Example 1:** `~>removetrack first` will remove the first track in the queue.
    * **Example 2:** `~>removetrack next` will remove the upcoming track from the queue.
    * **Example 3:** `~>removetrack last` will remove the last track from the queue.
    * **Example 4:** `~>removetrack 2` will remove track 2 from the queue.
    * **Example 5:** `~>removetrack 1-10` will remove track 1-10 from the queue.
<br></br>
<br></br>
8. `~>repeat {queue}`: Repeats the current track or queue. Example: `~>repeat` will repeat the current song and `~>repeat queue` will repeat the whole queue.
<br></br>
<br></br>
9. `~>rewind <time>`: Will rewind the song back by the time given. (Example `~>rewind 1m20s`).
<br></br>
<br></br>
10. `~>skipahead <time>`: Will skip the song forward by the time given. (Example `~>skipahead 1m20s`).
<br></br>
<br></br>
11. `~>shuffle`: Shuffles the queue. Duh.
<br></br>
<br></br>
12. `~>skip`: Skips the current song if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can skip immediately*.
<br></br>
<br></br>
13. `~>stop`: Makes Mantaro leave the Voice-Chat and empties the queue if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can stop immediately*.
<br></br>
<br></br>
14. `~>volume <check/percentage>`: **Mantaro premium feature**. Sets the volume to the percentage specified (1-100). Using check instead of a number will show the current volume.
<br></br>
<br></br>
15. `~>forceplay <search term>` Plays the first song it finds. 
<br></br>
<br></br>
16. `~>restartsong` Will rewind the current song back to the start.
<br></br>
<br></br>
17. `~>playnow <song url/query>` Will but the requested song to the top of the queue and play it.
<br></br>
<br></br>
18. `~>nextsong` Will show you the song that will play next.
<br></br>
<br></br>
19. `~>lyrics {current/search term}` Will show you the lyrics for the current song you are playing or for the song you want to search.

## Action Commands

1. `~>nom {@mention}`: Nom someone or something.
<br></br>
<br></br>
2. `~>bite <@mention>`: Bite someone on the server.
   * **Example:** `~>bite @Kodehawa#3457`
<br></br>
<br></br>
3. `~>bloodsuck <@mention>`: Suck someone's blood on the server.
   * **Example:** `~>bloodsuck @Kodehawa#3457`
<br></br>
<br></br>
4. `~>kiss <@mention>`: Kiss someone on the server.
   * **Example:** `~>kiss @Kodehawa#3457`
<br></br>
<br></br>
5. `~>hug <@mention>`: Hug someone on the server.
   * **Example:** `~>hug @Kodehawa#3457`
<br></br>
<br></br>
6. `~>pat <@mention>`: Pat someone on the server.
   * **Example:** `~>pat @Kodehawa#3457`
<br></br>
<br></br>
7. `~>poke <@mention>`: Poke someone on the server.
   * **Example:** `~>poke @Kodehawa#3457`
<br></br>
<br></br>
8. `~>slap <@mention>`: Slap someone on the server.
   * **Example:** `~>slap @Kodehawa#3457`
<br></br>
<br></br>
9. `~>tickle <@mention>`: Tickle someone on the server.
   * **Example:** `~>tickle @Kodehawa#3457`
<br></br>
<br></br>
10. `~>highfive <@mention>`: Highfive someone on the server.
    * **Example:** `~>highfive @Kodehawa#3457`
<br></br>
<br></br>
11. `~>lewd {@mention}`: Call something or someone lewd.
    * **Example:** `~>lewd` or `~>lewd @Kodehawa#3457`
<br></br>
<br></br>
12. `~>meow {@mention}`: Meow at something or someone. 
    * **Example:** `~>meow` or `~>meow @Kodehawa#3457`
<br></br>
<br></br>
13. `~>greet`: Send a greeting in a random langauge.
<br></br>
<br></br>
14. `~>tsundere`: Deny that you are cute ~~like me (Lars)~~.
<br></br>
<br></br>
15. `~>pout <@mention>`: Pout at someone on the server 
    * **Example:** `~>pout @Kodehawa#3457`
<br></br>
<br></br>
15. `~>nuzzle <@mention>`: Nuzzle someone on the server 
    * **Example:** `~>nuzzle @Kodehawa#3457`
<br></br>
<br></br>
16. `~>facedesk`: Smash your head on a desk i guess?
<br></br>
<br></br>
17. `~>cuddle <@mention>`: Cuddle someone on the server 
    * **Example:** `~>cuddle @Kodehawa#3457`
<br></br>
<br></br>
18. `~>smile <@mention>`: Smile at someone on the server 
    * **Example:** `~>smile @Kodehawa#3457`
<br></br>
<br></br>
19. `~>stare <@mention>`: Stare at someone on the server 
    * **Example:** `~>stare @Kodehawa#3457`
<br></br>
<br></br>
20. `~>teehee <@mention>`: Tease someone on the server 
    * **Example:** `~>teehee @Kodehawa#3457`
<br></br>
<br></br>
20. `~>holdhands <@mention>`: Hold someones hand.
    * **Example:** `~>holdhands @Kodehawa#3457`
<br></br>
<br></br>
21. `~>lick <@mention>`: Lick someone ~~kinky~~.
    * **Example:** `~>lick @Kodehawa#3457`

## Currency Commands

1. `~>daily {@mention/-check}`: Claim your Daily credits. You can only claim them once every 24 hours. Mentioning someone will give your daily credits to them instead. The -check flag allows you to check if you daily is ready without claiming it.
<br></br>
<br></br>
2. `~>gamble <all/half/quarter/value/percentage>`: Gamble your credits for possible profit.
    * **Example 1:** `~>gamble all` Gamble all your credits at once.
    * **Example 2:** `~>gamble half` Gamble half of your credits at once.
    * **Example 3:** `~>gamble quarter` Gamble 1/4 of your credits at once.
    * **Example 4:** `~>gamble 30` Gamble 30 credits at once.
    * **Example 4:** `~>gamble 30%` Gamble 30% of your credits at once.
<br></br>
<br></br>
3. `~>inventory {@mention/username/tag/nickname} {-info/-calculate} `: Shows your current inventory and item stats. Using -info will give you a longer more detailed response and using -calculate will show your your items worth.
<br></br>
<br></br>
4. `~>loot`: Loot the chat for possible credits and items. (Some items are only obtained via loot. Very rarely you will also be able to find a Loot Crate.)
<br></br>
<br></br>
5. `~>market {sell/buy} {amount/all/quarter/half} {item name/emoji}`: Browse the Market.
    * **Example 1:** `~>market` will return with a list of all items and their buy and sell prices.
    * **Example 2:** `~>market sell 2 Diamond` will sell 2 Diamonds if you own them.
    * **Example 3:** `~>market buy 2 Diamond` will buy 2 Diamonds if you can afford it.
    * **Example 4:** `~>market sell all` will sell all your items.
    * **Example 5:** `~>market buy all Diamond` will attempt to buy 5000 Diamonds.
<br></br>
<br></br>
6. `~>profile {User}`: Look at your own or the given person's profile. 
    * **Example 1:** `~>profile` will return your own profile and `~>profile @Kodehawa#3457` will return Kodehawa's Profile.
<br></br>
<br></br>
6.1. `~>profile stats {@mention}`: Will show all sorts of statistics about your usage of Mantaro's currency.
<br></br>
<br></br>
6.2. `~>profile claimlock {remove}`: Locks you from being waifu claimed. Needs a claim key that you can buy from the market. If you include the remove then you get unlocked.
<br></br>
<br></br>
6.3. `~>profile timezone <location or timezone/reset>`: Set your profile's time zone. Example: `~>profile timezone GMT+2` will set your timezone to GMT+2 and `~>profile timezone Europe/Berlin` will set your time to what time Berlin in Germany has.
<br></br>
<br></br>
6.4. `~>profile description set <description>`: Allows you to set your profile description.
<br></br>
<br></br>
6.5. `~>profile displaybadge <badge>`: Set the badge that should Display on your Profile picture when opening your Profile. Example: `~>profile displaybadge Contributor` would display the Contributor badge on your picture (assuming you have it).
<br></br>
<br></br>
6.6. `~>profile lang <lang code>`: Will set your user language. For instance `~>profile lang en_US` Will set your user language to English.
<br></br>
<br></br>
6.7. `~>profile widgets <ls/Widgets>`: Allows you to customize the look of your Profile (Premium Only).
<br></br>
<br></br>
6.8. `~>profile hidetag`: Causes the descriminator (#xxxx) of the person you are married to as well as all your waifus, to be hidden.
<br></br>
<br></br>
7. `~>rep <@mention/username/user tag>`: Give someone Reputation. Example `~>rep @Kodehawa#3457`
<br></br>
<br></br>
8. `~>transfer <@mention> <amount>`: Transfer someone money. Example: `~>transfer @Kodehawa#3457 6969` will grant Kodehawa 6969 of your credits.
<br></br>
<br></br>
9. `~>itemtransfer <@mention> <item emoji> {amount}`: Transfer one of your items to someone else. Example: `~>itemtransfer @Kodehawa#3457 :rose:` will give one of your Roses to Kodehawa. (Emojis can be found by doing ~>market)
<br></br>
<br></br>
10. `~>opencrate {crate name}`: Open one of your Lootboxes. Requires you to have both a Lootbox and a Key to open it.
<br></br>
<br></br>
11. `~>leaderboard {money/rep/lvl/streak/claim/waifu/slots/gamble}`: Returns the Top 10 for various statistics in Mantaro.
    * **Example:** `~>leaderboard rep` will return the Top 10 for Reputation
<br></br>
<br></br>
12. `~>balance {@mention/username/user tag}`: Returns your current amount of money or the amount of money of the person that was given.
<br></br>
<br></br>
13. `~>slots {amount|-useticket {-amount <amount>}}`: Uses the amount of credits specified to roll the slot machine (Minimum 50 and maximum 175000000). You can also buy a "Slot-Ticket" and use that instead by using `~>slots -useticket -amount <amount of tickets to use>`.
<br></br>
<br></br>
14. `~>badges {@mention/username/user tag}`: Show a list of your own badges or a list of the badges from the given user. **Keep in mind that Badges are in a very early version and that most of them do not work as of now.**
<br></br>
<br></br>
15. `~>mine {pickaxe}`: Use one of your pickaxes to mine minerals.
<br></br>
<br></br>
16. `~>useitem <ls/item (-amount <amount>)>`: Allows you to use items (Check [Currency 101](https://github.com/Mantaro/MantaroBot/wiki/Currency-101) for more) Specifying -amount X will use X items instead of just one.
<br></br>
<br></br>
17. `~>iteminfo <item>`: Provides you with information about an item.
<br></br>
<br></br>
18. `~>fish {rod name}`: Catch fish using one of your fishing rods.
<br></br>
<br></br>
19. `~>cast <ls/item>`: Cast various items (Check [Currency 101](https://github.com/Mantaro/MantaroBot/wiki/Currency-101) for more).
<br></br>
<br></br>
20. `~>dailycrate`: Allows you to receive a random crate once per day (Premium only).
<br></br>
<br></br>
21. `~>equip <item name/emoji>`: Allows you to equip an item (Picks or Rods).
<br></br>
<br></br>
22. `~>level {@mention}`: Allows you to check your level or the level of someone else.
<br></br>
<br></br>
23. `~>repair <ls/item>`: Allows you to repair items (Check [Currency 101](https://github.com/Mantaro/MantaroBot/wiki/Currency-101) for more).
<br></br>
<br></br>
24. `~>unequip <pick/rod>`: Allows you to unequip previously equipped items.

## Game Commands

1. `~>game <pokemon/character/number/multiple/lobby> {@mention(s)/@role(s)}`: Starts a guessing game of either Pokemon or anime characters or guessing the number.
    * **Example 1:** `~>game pokemon` will start a guess the pokemon game with only you.
    * **Example 2:** `~>game pokemon @Kodehawa#3457` will start a guess the pokemon game with you and Kodehawa.
    * **Example 3:** `~>game pokemon @Members` will start a guess the pokemon game with you and everyone in the role called Members.
    * **Example 4:** `~>game lobby pokemon, trivia` will start a guess the pokemon game and then a trivia guessing game.
    * **Example 5:** `~>game multiple pokemon 10` will start 10 instances of guess the pokemon game.
    * **Example 6:** `~>game multiple trivia {@mention(s)/@role(s)} 10 -diff hard` will start 10 instances of the trivia game all with a hard difficulty.
<br></br>
<br></br>
2. `~>osustats <recent/best/user> <player> {-mode <number>}`: Returns some Osu Stats.
    * **Example 1:** `~>osustats user xasuma` will return the player stats of xasuma.
    * **Example 2:** `~>osustats recent xasuma` will return the most recent song stats of xasuma.
    * **Example 2:** `~>osustats best xasuma` will return the best song stats of xasuma.
<br></br>
<br></br>
3. `~>trivia {easy/medium/hard} {@mention(s)/@role(s)}`: Asks for the answer to a random trivia question
    * **Example 1:** `~>trivia` will start a trivia game with only you.
    * **Example 2:** `~>trivia @Kodehawa#3457` will start a trivia game with you and Kodehawa.
    * **Example 3:** `~>trivia @Members` will start a trivia game with you and everyone in the role called Members.

## Image Commands

1. `~>cat`: Returns a cute cat image.
<br></br>
<br></br>
2. `~>catgirl {nsfw}`: Returns a cute or naughty anime catgirl image. (NSFW has to be enabled for the channel it's used in to grab NSFW images. Check `~>opts`)
<br></br>
<br></br>
3. `~>e621 <tag> {additional Tags}` Returns an image from e621 (Can only be used if the channel it's used in is marked as NSFW). 
    * **Example:** `~>e621 Flat` Will send a random image with the Flat tags.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag).
<br></br>
<br></br>
4. `~>rule34 <tag> {additional Tags}` Returns an image from rule34 (Can only be used if the channel it's used in is marked as NSFW). 
    * **Example:** `~>rule34 Flat` Will send a random image with the Flat tags.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag). 
<br></br>
<br></br>
5. `~>yandere <tag> <rating*> {additional Tags}` Returns an image from yandere with a specific tag and rating (Can only be used if the channel it's used in is marked as NSFW due to improper rating of the webpage). 
    * **Example:** `~>yandere Flat safe` Will send a random image with the Flat tag with a safe rating.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag. Any additional tag. You may also entirely drop the rating when using multiple tags.).  
<br></br>
<br></br>
6. `~>danbooru <tag> <rating*> {additional Tags}` Returns an image from danbooru. 
    * **Example:** `~>danbooru Flat safe` Will send a random image with the Flat tag with a safe rating.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag. Any additional tag. You may also entirely drop the rating when using multiple tags.).  
<br></br>
<br></br>
7. `~>safebooru <tag> {additional Tags}` Returns an image from safebooru.
    * **Example:** `~>safebooru Flat` Will send a random image with the Flat tag.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag).
<br></br>
<br></br>
8. `~>konachan <tag> <rating*> {additional Tags}` Returns an image from safebooru.
    * **Example:** `~>konachan Flat safe` Will send a random image with the Flat tag with a safe rating.
<br></br>(You may add as many tags as you like. Each new word (separated by space) is considered a new Tag. Any additional tag. You may also entirely drop the rating when using multiple tags.).   

\* Valid ratings are explicit, questionable and safe. Explicit/Questionable can only be used if the channel it's used in is marked as NSFW
## Fun Commands

1. `~>anime <anime name>`: Searches for the anime specified.
<br></br>
<br></br>
2. `~>character <name>`: Searches for the anime character specified.
<br></br>
<br></br>
3. `~>coinflip <flip ammount>`: Flip the coin once or multiple times.
<br></br>
<br></br>
4. `~>marry <status/createletter/@mention>`: Marry someone. The person you marry also appears on your profile. Example: `~>marry @Kodehawa#3457`<br>
`~>marry status` allows you to view your marriage status while `~>marry createletter {text}` allows you to write a love letter.
<br></br>
<br></br>
5. `~>divorce`: Attend the single life again.
<br></br>
<br></br>
6. `~>ratewaifu <text>`: Rate your waifu from 0-100. Example: `~>ratewaifu Trump`
7. `~>roll {-amount <amount>} {-size <dice size>}`: Roll the dice. 
    * **Example 1:** `~>roll` will roll the dice once with a max value of 6.
    * **Example 2:** `~>roll -amount 2` will roll the dice twice with a max value of 6.
    * **Example 3:** `~>roll -size 2` will roll the dice once with a max value of 2.
    * **Example 4:** `~>roll -amount 2 -size 2` will roll the dice twice with a max value of 2.
<br></br>
<br></br>
8. `~>love <@mention> {@mention]`: Calculate the love between two people.
<br></br>
<br></br>
9. `~>waifu {stats/claim @mention/unclaim @mention/buyslot/optout}`: Manage your waifus.
    * **Example 1:** `~>waifu` Will show all waifus you have claimed.
    * **Example 2:** `~>waifu claim @mention` Will claim the person you mentioned if not already claimed.
    * **Example 3:** `~>waifu unclaim @mention` Will inclaim the person you mentioned if already claimed. You can also use User ID's to unclaim people you do not share servers with. You can unclaim "Unknown Users" by appending -unknown.
    * **Example 4:** `~>waifu buyslot` Allows you to expand your waifu slots up to 20.
    * **Example 5:** `~>waifu optout` Allows you to opt out **completely** from the waifu command. **YOU CANNOT UNDO THIS**. You will become unclaimable and you wont be able to claim people either.

## Moderation Commands
*All of the following commands require admin permissions. These commands also work in all channels even if you disabled the channel via ~>opts.*

1. `~>ban <Member> {reason}`: Bans the given member from the server and deletes all of their messages from the last 7 days. 
    * **Example:** `~>ban @Adam#9261`.
<br></br>
<br></br>
2. `~>kick <Member> {reason}`: Kicks the given Member from the server. 
    * **Example:** `~>kick @Adam#9261`.
<br></br>
<br></br>
3. `~>mute <Member> {reason} <-time <time>>`: Mutes the given Member. You can also specify a time, after that time the mentioned user will be automatically unmuted.
    * **Example:** `~>mute @Adam#9261 -time 30s` (The mute role has to be specified via `~>opts`)
<br></br>
<br></br>
4. `~>prune <amount/@mention/bot/nopins>`: Deletes messages (excluding messages that are older than 14 days).
    * **Example 1:** `~>prune 60` will delete the last 60 message. Minimum is 5 and maximum is 100. Not giving any number will delete the last 5.
    * **Example 2:** `~>prune @mention 70` will delete the last 70 message send by the mentioned user. Minimum is 5 and maximum is 100. Not giving any number will delete the last 5.
    * **Example 3:** `~>prune bot` will delete the last 100 reponses and command-calls from Mantaro
    * **Example 4:** `~>prune nopins 60` will delete the last 60 messages that are not pinned.
<br></br>
<br></br>
5. `~>softban <Member> {reason}`: Soft-Bans (Bans and immediately unbans) the given Member from the server and deletes all of their messages from the last 7 days. 
    * **Example:** `~>softban @Adam#9261`.
<br></br>
<br></br>
6. `~>opts`: More details [here](https://github.com/Mantaro/MantaroBot/wiki/Configuration)
<br></br>
<br></br>
7. `~>unmute`: Unmute the mentioned user if muted


## Info commands

1. `~>info`: Get Mantaro's technical information.
<br></br>
<br></br>
2. `~>prefix`: See information about Mantaro's prefix.
<br></br>
<br></br>
3. `~>season`: See information about how to take part in the seasons.
<br></br>
<br></br>
4. `~>avatar {@mention/username/user tag}`: Grab your own avatar or the given person's avatar.
<br></br>
<br></br>
5. `~>help {command/category}`: Get all commands or, if you specify a command, get more information on the command specified or if you specified a category, you will see all commands in that category.
<br></br>
<br></br>
6. `~>invite`: Get the invite necessary to add Mantaro to your server, The support server Invite, and the Patreon URL.
<br></br>
<br></br>
7. `~>ping`: Check how fast Mantaro is responding.
<br></br>
<br></br>
8. `~>serverinfo`: Check some server stats.
<br></br>
<br></br>
9. `~>shardinfo`: Check connectivity of all Mantaro shards (You wont really need this unless you are a Dev or Helper for Mantaro.)
<br></br>
<br></br>
10. `~>stats {usage/vps/cmds/guilds}`: Get some stats about Mantaros VPS, most used commands, join/leave stats for guilds and usages or just general stats for Manataro.
<br></br>
<br></br>
11. `~>userinfo {@mention/username/user tag}`: Shows information about your or the given person's roles e.t.c.
<br></br>
<br></br>
12.  `~>vipstatus {guild/@mention}`: Will show you the remaining time in days of your (or someone else) or the guilds premium perks.
<br></br>
<br></br>
13.  `~>shard`: Will tell you the current shard instance your guild is on (used for debugging).
<br></br>
<br></br>
14.  `~>status`: Check Mantaros current "health" status.
<br></br>
<br></br>
15.  `~>music`: This will tell you how to properly use Mantaros music feature.
<br></br>
<br></br>
16.  `~>donate`: Shows all of Mantaro's donation methods.
<br></br>
<br></br>
17.  `~social`: Shows Mantaro's various social media accounts.
<br></br>
<br></br>
18.  `~>roleinfo {role name}`: Shows info about a given role or your highest role.
<br></br>
<br></br>
19. `~>lang`: Show info on how to change your language and what languages are available.
<br></br>
<br></br>
20. `~>support`: Gives you a link to the support server.

## Utility Commands

1. `~>birthday <date/remove/month {number/list}>`: Set/Remove your own birthday or show everyone with a birthday this month.
    * **Example 1:** `~>birthday 01-02-2017` will set your birthday to 1st of Feburary 2017.
    * **Example 2:** `~>birthday remove` will remove your current birthday.
    * **Example 3:** `~>birthday month 10` will show all birthdays of the 10th month in the server you are on.
    * **Example 4:** `~>birthday list` will show the birthdays of everyone in the server.
<br></br>
<br></br>
2. `~>choose <"option 1"> <"option 2"> {"option 3"} {"option 4"}.....`: Chooses randomly between multiple options.
<br></br>
<br></br>
3. `~>custom new <name> <response>`: Creates a custom command. For further info check [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands)
<br></br>
<br></br>
3.1. `~>custom add <name> <response>`: Adds a reponse to an existing custom command. For further info check [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands)
<br></br>
<br></br>
3.2. `~>custom import <search>`: Imports a custom command by its name from another guild.
<br></br>
<br></br>
3.3. `~>custom edit <command> <response number> <new content>`: Edit a response of an existing custom command.
<br></br>
<br></br>
3.4. `~>custom clear`: Clears all custom commands.
<br></br>
<br></br>
3.5. `~>custom raw <name>`: Shows the raw responses of the specified command.
<br></br>
<br></br>
3.6. `~>custom <list|ls>`: Shows all custom commands for this guild. 
<br></br>
<br></br>
3.7. `~>custom <remove|rm> <name>`: Removes a custom command.
<br></br>
<br></br>
3.8. `~>custom view <command> <response>`: View a specific response of a custom command
<br></br>
<br></br>
3.9. `~>custom deleteresponse <name> <number>`: Deletes a response from a custom command.
<br></br>
<br></br>
3.10. `~>custom eval`: Evaluates (Simulates) a custom command without creating it.
<br></br>
<br></br>
3.11. `~>custom rename <old command name> <new command name>`: Rename an existing custom command.
<br></br>
<br></br>
3.12. `~>custom info <name>`: Shows the information about an specific command.
<br></br>
<br></br>
4. `~>time {timezone}`: Shows the current time in the timezone set on your profile or the time in the timezone that was specified.
<br></br>
<br></br>
5. `~>urban <term>`: Search urban dictionary for something.
<br></br>
<br></br>
6. `~>weather <location>`: Shows the current weather in the region specified.
<br></br>
<br></br>
7. `~>remindme <reminder|list|cancel> -time <time>`: Reminds you of something after the given time ran out. Example: [Execution](https://i.imgur.com/ak3gDdi.png), [Reminder](https://i.imgur.com/jlzoouM.png). Using `~>remindme list` will show you all reminders pending and `~>remindme cancel` will allow you to cancel one of them.
<br></br>
<br></br>
8.  `~>wiki {opts/custom/faq/commands/modifiers/badges/tos/usermessage/items}`: Will link you to the respective GitHub wiki pages. Example: `~>wiki commands` will link you to the page you are currently looking at. 
<br></br>
<br></br>
9.  `~>activatekey <key>`: Will use a premium key to make either you or the guild premium (Whenever it will be you or the guild is determined by the key itself).


## Misc Commands

1. `~>8ball <question>`: Ask the magic 8ball a question.
<br></br>
<br></br>
2. `~>iam <autorolename/list)`: Applies a self-assignable role to you or lists all self-assignable roles. (Roles have to be added by an Admin using `~opts`)
<br></br>
<br></br>
3. `~>iamnot`: Removes a self-assignable role from you.
<br></br>
<br></br>
4. `~>randomfact`: Send a random fact. Duh.
<br></br>
<br></br>
5. `~>createpoll (-options <options1>,<option2>,<option3>,..) (-time <time>) (-name <name>) (-image <url>)`: Create a poll with options. (The person that created the poll can cancel it by typing `&cancelpoll`)
     * **Example:** `~>createpoll -options Hi,Bye -time 30s -name Test` will create a poll with the options "Hi" and "Bye" with the name "Test" and a timeout of 30 seconds.
