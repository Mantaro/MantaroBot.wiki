**Mantaro Command Documentation**

**Basic knowledge**

Parameters:
<> = Required argument.
{} = Optional Argument.

Permissions:
DJ: Anyone with the role "DJ" or the one who requeted the Song.
Admin: Anyone with the Role "Bot Commander" or the role Permission "Manage Server"

**Audio Commands**

`~>forceskip`: Forces the song to be skipped. *Admin permissions required.*

`~>move {vc}`: Will move Mantaro to the Voice-Chat you specified. For example `~>move Music 1`. If no Voice-Chat was specified it will move Mantaro to the channel you are currently in.

`~>np`: Displays the song that is currenly playing with timestamps.

`~>pause`: Pauses the music Player.

`~>play {soundcloud} <url/search term>`: Automatically connects Mantaro to your current Voice-Chat and plays the song you specified.
* **Example 1:** `~>play https://www.youtube.com/watch?v=videoIDhere` will automatically play the given youtube video.
* **Example 2:** `~>play Eden - Drowning.` will search "Eden - Drowning." on youtube and give 4 options to choose from. Typing 1, 2, 3 or 4 will then play the selected song.
* **Example 3:** `~>play https://soundcloud.com/interpret/songname` will automatically the given soundcloud song.
* **Example 4:** `~>play soundcloud Eden - Drowning.` will search "Eden - Drowning." on soundcloud and give 4 options to choose from. Typing 1, 2, 3 or 4 will then play the selected song.

`~>queue {page number/clear}`: Displays the current queue or clears the full queue.
* **Example 1:** `~>queue` will return with page 1 of the current song queue.
* **Example 2:** `~>queue 2` will return with page 2 of the current queue.
* **Example 3:** `~>queue clear` will empty the whole queue and disconnect Mantaro from the Voice-Chat. *Requires DJ permisions*

`~>removetrack <tracknumber/trackrange/first/next/last>`: Removes given track(s) from the queue.
* **Example 1:** `~>removetrack first` will remove the first track in the queue.
* **Example 2:** `~>removetrack next` will remove the upcoming track from the queue.
* **Example 3:** `~>removetrack last` will remove the last track from the queue.
* **Example 4:** `~>removetrack 2` will remove track 2 from the queue.
* **Example 5:** `~>removetack 1-10` will remove track 1-10 from the queue.

`~>repeat {queue}`: Repeats the current track or queue. Example: `~>repeat` will repeat the current song and `~>repeat queue` will repeat the whole queue.

`~>rewind <seconds>`: Will rewind the song back by the time given in seconds.

`~>skipahead <seconds>`: Will skip the song forward by the time given in seconds.

`~>shuffle`: Shuffles the queue. Duh.

`~>skip`: Skips the current song if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permisions can skip immediatly*.

`~>stop`: Makes Mantaro leave the Voice-Chat and emptys the queue if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can stop immediatly*.

`~>volume <percentage>`: **Mantaro premium feature**. Sets the volume to the percentage specified (1-100).


**Action Commands**

`~>action <bleach/facedesk/nom>`: Returns with an image of someone drinking bleach, a face desk or someone eating. Example: `~>action facedesk`

`~>bite <@mention>: Bite someone on the server.` **Example:** `~>bite @Kodehawa#3457`

`~>bloodsuck <@mention>: Suck someones blood on the server.` **Example:** `~>bloodsuck @Kodehawa#3457`

`~>kiss <@mention>: Kiss someone on the server.` **Example:** `~>kiss @Kodehawa#3457`

`~>hug <@mention>: Hug someone on the server.` **Example:** `~>hug @Kodehawa#3457`

`~>pat <@mention>: Pat someone on the server.` **Example:** `~>pat @Kodehawa#3457`

`~>poke <@mention>: Poke someone on the server.` **Example:** `~>poke @Kodehawa#3457`

`~>slap <@mention>: Slap someone on the server.` **Example:** `~>slap @Kodehawa#3457`

`~>tickle <@mention>: Tickle someone on the server.` **Example:** `~>tickle @Kodehawa#3457`

`~>highfive <@mention>: Highfive someone on the server.` **Example:** `~>highfive @Kodehawa#3457`

`~>lewd {@mention}: Call something or someone lewd.` **Example:** `~>lewd` or `~>lewd @Kodehawa#3457`

`~>meow {@mention}: Meow at something or someone. **Example:** `~>meow` or `~>meow @Kodehawa#3457`

`~>greet`: Send a greeting on a random langauge.

`~>tsundere`: Deny that you are cute ~~like me (Lars)~~.


**Currency Commands**

`~>daily {@mention}`: Claim your Daily credits. You can only claim them every 24 hours. Mentioning someone will give your daily credits to them instead.

`~>gamble <all/half/quarter/value>`: Gamble your credits for possible profit.

* **Example 1:** `~>gamble all` Gamble all your credits at once.
* **Example 2:** `~>gamble half` Gamble half of your credits at once.
* **Example 3:** `~>gamble quarter` Gamble 1/4 of your credits at once.
* **Example 4:** `~>gamble 30` Gamble 30 credits at once.

`~>inventory`: Shows your current inventory and item stats.

`~>loot`: Loot the chat for possible credits and items. (Some items are only obtained via loot. Very rarely you will also be able to find a Loot Crate.)

`~>market {sell/buy} {amount/all} {item name/emoji} {calculate}`: Browse the Market.

* **Example 1:** `~>market` will return with a list of all items and their buy and sell prices.
* **Example 2:** `~>market sell 2 Diamond` will sell 2 Diamonds if you own them.
* **Example 3:** `~>market buy 2 Diamond` will buy 2 Diamonds if you can afford it.
* **Example 4:** `~>market sell 2 Diamond calculate` will return with the amount of credits you gain for selling 2 Diamonds.
* **Example 5:** `~>market sell all Diamond` will sell all your items.
* **Example 6:** `~>market sell all calculate` will return with the amount of credits you gain for selling all your items.


`~>profile {@mention}`: Look at your own or the person's mentioned profile. 

Example: `~>profile` will return your own profile and `~>profile @Kodehawa#3457` will return Kodehawa's Profile.

`~>profile description set <text>`: Set your profile description (300 Characters max for non-premiums. 500 for premiums.)

 Example: `~>profile description set Hi` will set your description to "Hi"

`~>profile timezone <location or timezone>`: Set your profiles time zone. Example: `~>profile timezone GMT+2` will set your timezone to GMT+2 and `~>profile timezone Europe/Berlin` will set your time to what time Berlin in Germany has.


`~>rep <@metnion>`: Give someone Reputation. Exmaple `~>rep @Kodehawa#3457`

`~>richest`: Shows the globably richest people.

`~>transfer <@mention> <amount>`: Transfer someone money. Exmaple: `~>transfer @Kodehawa#3457 6969` will grant Kodehawa 6969 of your credits.

`~>itemtransfer <@mention> <item emoji> {amount}`: Transfer one of you items to someone else. Example: `~>itemtransfer @Kodehawa#3457 :rose:` will give one of your Roses to Kodehawa. (Emojis can be found by doing ~>market)

`~>opencrate`: Open one of your Lootboxes. Requires you to have both a Lootbox and a Key to open it.


**Game Commands**

`~>game <pokemon/character> {@mention(s)/@role(s)}`: Starts a guessing game of either Pokemon or anime characters.
* **Example 1:** `~>game pokemon` will start a guess the pokemon game with only you.
* **Example 2:** `~>game pokemon @Kodehawa#3457` will start a guess the pokemon game with you and Kodehawa.
* **Example 3:** `~>game pokemon @Members` will start a guess the pokemon game with you and everyone in the role called Members.


`~>osustats <recent/best/user> <player>`: Returns some Osu Stats.
* **Example 1:** `~>osustats user xasuma` will return the player stats of xasuma.
* **Example 2:** `~>osustats recent xasuma` will return the most recent song stats of xasuma.
* **Example 2:** `~>osustats best xasuma` will return the best song stats of xasuma.


`~>trivia {@mention(s)/@role(s)}`: Starts a guessing game of either Pokemon or anime characters.
* **Example 1:** `~>trivia` will start a trivia game with only you.
* **Example 2:** `~>trivia @Kodehawa#3457` will start a trivia game with you and Kodehawa.
* **Example 3:** `~>trivia @Members` will start a trivia game with you and everyone in the role called Members.

**Image Commands**

`~>cat`: Returns a cute cat image.

`~>catgirl {nsfw}: Returns a cute or naughty anime catgirl image. (NSFW has to be enabled for the channel its used in to grab NSFW images. Check `~>opts`)

`~>e621 get <page> <imagenumber>` Returns an image from e621. Example `~>e621 get 1 10` will send the 10th image of Page 1 from e621. Not giving any page or image number will give you a random image. (Can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)

`~>e621 tags <tag> <imagenumber>` Returns an image from e621 with a specific tag. Example `~>e621 tags Flat 10` will send the 10th image of the tag Flat from e621. (Can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)

`~>konachan get <page> <imagenumber>` Returns an image from konachan. Example `~>konachan get 1 10` will send the 10th image of Page 1 from konachan. Not giving any page or image number will give you a random image.

`~>konachan tags <tag> <imagenumber>` Returns an image from konachan with a specific tag. Example `~>konachan tags Flat 10` will send the 10th image of the tag Flat from konachan.

`~>rule34 get <page> <imagenumber>` Returns an image from rule34. Example `~>rule34 get 1 10` will send the 10th image of Page 1 from rule34. Not giving any page or image number will give you a random image. (Can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)

`~>rule34 tags <tag> <imagenumber>` Returns an image from rule34 with a specific tag. Example `~>rule34 tags Flat 10` will send the 10th image of the tag Flat from rule34. (Can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)

`~>yandere get <page> <safe/explicit> <imagenumber>` Returns an image from yandere with a spicific rating. Example `~>yandere get 1 safe 10` will send the 10th image of Page 1 from yandere with a safe rating. Not giving any page or image number will give you a random image. (Explicit can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)

`~>yandere tags <tag> <safe/explicit> <imagenumber>` Returns an image from yandere with a specific tag and rating. Example `~>yandere tags Flat safe 10` will send the 10th image of the tag Flat from yandere with a safe rating. (Explicit can only be used if the channel its' used in is marked as NSFW. Check `~>opts`)


**Fun Commands**

`~>anime <anime name>`: Searches for the anime specified.

`~>character <name>`: Searches for the anime character specified.

`~>coinflip <flip ammount>`: Flip the coin once or multiple times.


`~>marry <@mention>`: Marry someone also shows on your profile. Example: `~>marry @Kodehawa#3457`

`~>marry divorce`: Attend the single life again.


`~>ratewaifu <text>`: Rate your waifu from 0-100. Example: `~>ratewaifu Trump`

`~>roll {-amount <amount>} {-size <dice size}`: Roll the dice. 

* Example 1: `~>roll` will roll the dice once with a max value of 6.
* Example 2: `~>roll -amount 2` will roll the dice twice with a max value of 6.
* Example 3: `~>roll -size 2` will roll the dice once with a max value of 2.
* Example 4: `~>roll -amount 2 -size 2` will roll the dice twice with a max value of 2.



**Moderation Commands** 
*All of the following commands require admin permissions these commands also work in all channels even if you disabled the channel via ~>opts.*

`~>ban <@mention> {reason}`: Bans the mentioned member from the server and deletes their messages history of the last 7 days. Example: `~>ban @Adam#9261`.

`~>kick <@mention> {reason}`: Kicks the mentioned member from the server. Example: `~>kick @Adam#9261`.

`~>mute <@mention> {reason}`: Mutes the mentioned member. Example: `~>mute @Adam#9261` (Running the same command and arguments again unmutes). The mute role has to be specified via `~>opts`

`~>prune <amount>`: Deletes given amount of messages.

`~>softban <@mention> {reason}`: Sof-Bans (Ban and immediat unban)the mentioned member from the server and deletes their messages history of the last 7 days. Example: `~>sofban @Adam#9261`.

`~>tempban <@mention> <reason> <time:<amount>>: Temporarily bans the mentioned member from the server and deletes their messages history of the last 7 days. Example: `~>tempban @Adam#9261 ata time:1d` would ban Adam#9261 for 1 day.

`~>opts`: More details [here](https://github.com/Mantaro/MantaroBot/wiki/Configuration)


**Info commands**

`~>about`: Get Mantaros information.

`~>about credits`: See who contributed to Mantaro

`~>about patreon`: See who is supporting Manataro via Patreon


`~>avatar {@mention}`: Grab your own avatar or the metioned person's avatar.

`~>help {command}`: Get all commands or if you specify a command get more information for said command.

`~>invite`: Get the invite neccesary to add Mantaro to your server. The support server Invite and the Patreon URL.

`~>ping`: Check how fast Mantaro is responding.

`~>serverinfo`: Check some server stats.

`~>shardinfo`: Check connectivity of all Mantaro shards (You wont really need this unless you are a Dev or Helper for Mantaro.)

`~>stats {usage/vps/cmds/guilds}`: Get some stats about Mantaros VPS, most used commands, join/leave stats for guilds and usages or just general stats for Manataro.

`~>userinfo {@mention}`: Shows information about your or the mentioned person's roles e.t.c..


**Utillity Commands**

`~>birthday <date/remove/month>`: Set/Remove your own birthday or show these months birthdays.
* Example 1: `~>birthday 01-02-2017` will set your birthday to 1st of Feburary 2017.
* Example 2: `~>birthday remove` will remove your current birthday.
* Example 3: `~>birthday month` will show all birthdays of the current month of the server you are on.



`~>choose <"option 1"> <"option 2"> {"option 3"} {"option 4"}.....`: Chooses randomly between multiple options.


`~>custom add <name> <response>`: Create a custom command for further info check [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands)

`~>custom <remove|rm> <name>`: Removes a custom command

`~>custom import <search>`: Imports a custom command by its name from another guild.

`~>custom <list|ls>`: Shows all custom commands for this guild. 
 

`~>dictonary <word>`: Searches for the meaning of the word specified.

`~>google <search term>`: Search google for something. Will return 4 results.

`~>time {timezone}`: Shows the current time in the timzone set on your profile or the time in the timezone that was specified.

`~>translate <source language> <output language> <text>`: Translate given text from Language A to Language B.

`~>urban <term>`: Search urban dictionary for something.

`~>weather <location>`: Shows the current weather in the region specified.

`~>ytm3 <youtube link>`: Download a youtube video as MP3.


**Misc Commands**

`~>8ball <question>`: Ask the magic 8ball a question.

`~>iam <autorolename/list)`: Applys an self-asignable role to you or list all self-asignable roles. (Roles have to be added by an Admin using `~opts`)

`~>iamnot`: Removes a self-asignable role from you.

`~>misc reverse <text>`: Reverses the text you specified.

`~>misc noble`: Response with a random Lost Pause quote.

`~>misc rndcolor`: Prints you a random hex color.


`~>quote addfrom <phrase>`: Quote something someone said and save it to the guild. Example: `~>quote addfrom 3` will quote and save the last message containing 3.

`~>quote removefrom <phrase>`: Remove a saved quote from the guild. Example: `~>quote removefrom 3` will remove the closest save quote containing 3.
`~>quote readfrom <phrase>`: Print a saved quote using search terms.

`~>quote random`: Prints a random saved quote.


`~>randomfact`: Send a random fact. Duh.