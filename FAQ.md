# 1.- How do I change the prefix for this bot?
You can change the prefix in this bot using `~>opts prefix set <prefix>`, where <prefix> would be replaced with whatever you desire it to be.
Keep in mind that for technical and convenience reasons the prefixes ~>, -> and mantaro will always work and cannot be disabled.

# 2.- What is premium and what is the Patreon bot?
Premium is a status that can be applied to both servers and users and provide perks like no music length limit and more. You can obtain premium keys by becoming a Patreon.
The Patreon bot is however essentially a second Mantaro that runs on a different server, causing better Music quality. It is also the bot to receive new features first providing you with an insight of what is to come.
You can read more info about premium, the patreon bot and PayPal and Patreon donations in #premium-perks

# 3.- How does EXP in Mantaro work and what use do levels have?
While levels do not serve much of a purpose right now they kind of give you an idea of how active someone is on discord (within servers that Mantaro is also in). To gain experience you simple send messages in any server with Mantaro. Spam won't work, there's a 30~35 seconds ratelimit between it counting messages. Every counted message counts towards 1~8XP and commands/interactive operation stuff won't gain you experience.

# 4.- Some of Mantaro's commands are not showing any content (empty message), for instance on help?
Make sure that within your user settings (<https://mrlar.dev/i/BAnfODqUqKjlKTX.png>) you have "Link Preview" enabled (<https://mrlar.dev/i/vQptDDpr5I5Lre8.png>), as that is necessary to be able to see embeds.
If that does not help the server you are on might have disabled Embed Links as a permission.
If however neither is the case feel free to report it in #support, to gain assistance or insight as to why that's happening.


# 5.- The bot is not responding or lagging behind what do I do?
There really isn't much that you can do besides wait. We will usually announce issues within this guild as soon as we become aware of them. In most cases this is just a temporary hiccup within discord and should resolve itself.

# 6.- What do the items within Mantaro do? How to earn credits? What are waifu's and how to raise my waifu value?
We have a detailed wiki explaining all of these questions. Simply visit <https://github.com/Mantaro/MantaroBot/wiki/Currency-101> and have all of them and more answered.

# 7.- Can I add money to people in my own server/s server that I admin?
Short answer: no you cannot.
Long answer: All of Mantaro's currency related features are on a global scale, allowing you to summon money from no where would tip the scale.

# 8.- What is the Birthday announcer? Why are my birthdays not being announced? Can I set other people's Birthday?
The Birthday announcer ("announcer") is a feature within Mantaro which allows people who have set their birthday using `~>birthday dd-mm-yyyy` to be announced when it is, well, their birthday. They will receive a role and a message announcing their name will be send. You can set up this announcer using `~>opts birthday enable <name of the channel> <name of the role>` and customize it's message using `~>opts birthday message set <message>` where $(user) would correspond to their name. You can disable it using `~>opts birthday disbale`.

As for why your birthday's are not announced that can have 2 reasons:
1) It is not midnight in Central America yet, the time used for posting them.
2) You have set your birthday a day before it would have been announced. Each birthday takes 23 hours to be processed as a sort of spam prevention. Meaning setting it today to tomorrow will not work.

And no you cannot set the birthday of another user, they have to do it themselves.


# 9.- Can I unclaim people who I no longer share a server with or that show as unknown user? (Waifu command)
You can unclaim them if you have access to their User ID (not name#numbers, for reference: <https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID->). Then you would simply put their ID in place of the mention.

In the event that a user shows as unknown under your waifu list: You will be provided their user ID and can do the above using that ID however you will have to append -unknown to the message i.E: `~>waifu unclaim ID -unknown`

# 10.- When trying to waifu claim a user it says they are locked? How to get rid of claim keys?
When a user is "locked" that means they are in possession of one or more "claim keys" which can be bought for 1$ ea. on the market, preventing a user from being claimed. The only way to get rid of them is using `~>market dump amount claim`

# 11.- What is dust and can I reach 100%?
Dust is something you will accumulate every time you, well, find dust in any command. At 97% it will prevent you from doing `~>cast` until you clear your dust using a mop that you can buy from the market (`~>useitem mop`). And no you cannot reach 100%, it will cap at 99%.

# 12.- How do I change my Profile description?
You can change your description at any time using `~>profile description set <text>`.

# 13.- What are love letters? What are they used for? How do I get one?
Love letters are given to each person upon marrying using `~>marry`. They can be used to create a love letter between those people (only the proposer may do so) using `~>marry createletter <text>`.


# 14.- How do I make a custom action command like ~>hug?
You would use something like this:
```
~>custom new action v3:@{if;$(event.message);usermention;;@{embed;description:"$(event.author) is using an action on $(event.message)",image:"https://mrlar.dev/i/5NCuLZswrZgqHq5.png"};You need to mention a user!}
```

Where you replace the URL with an URL to an image of your choice and the text with any text of your choice. You can use multiple images by using the above statement with `custom add` instead of custom new repeatedly, it will add multiple reponses and pick one at random.

# 15.- My music is lagging what do I do?
Change the server region (in the server settings main page) until it is no longer lagging or simply wait a bit. If this continues to happen for more than 12 hours report it.

# 16.- Mantaro has deleted all my roles/channels/banned all my user/or similar
Before reporting it here make sure the action was taken by the *real* Mantaro. To identify the real one you check one of 3 things, though it is best to check them all.
1) Check if the Username is exactly the same as the real one no weird letter that looks the same but is different.
2) Check if the discriminator (numbers after the # in the username) is 4454
3) Check if the ID of that Mantaro is 213466096718708737 (You can view IDs by going to your user settings > appearance > developer mode > right click user > Copy ID)

If one or none of the above are identical you have likely fallen victim to a fake Mantaro. And while we feel deeply sorry for it there is not much we can do about it.
You can help prevent this sort of stuff by reporting it to the Trust and Safety team. (<https://support.discordapp.com/hc/en-us/requests/new>)
They will need as much proof as you can provide.

To be absolutely save never invite a bot called "Mantaro" if any of the above things are altered.
A real invite will always direct you to `https://discordapp.com/oauth2/authorize?client_id=213466096718708737&scope=bot` +/- the permission bit.

# 17.- How do I invite the bot? My server does not show when inviting the bot? (Or anything related to inviting the bot)

You can invite the bot over at <https://add.mantaro.site> it will redirect you to Discords authorization page. For this to work properly you will have to make sure that you are logged into the right account on the **web version** of discord (No, being logged into the desktop/phone app does not guarantee this). To double check this you can head to <https://discordapp.com/app>. If you are logged into the right account you may choose a server in the dropdown, you may also modify the permissions we add by default, though if you are unsure it's best to leave them as is. After hitting authorize the bot will join the chosen server.

If the server you are planning to invite the bot to does not show that can mean 1 of 3 things. Either the bot is already on the server, you are not logged into the right account after all, or you do not have Manage Server permissions. In the event of none of those 3 applying contact discord <https://support.discordapp.com/hc/en-us/requests/new>.

In the event that you invited the bot and it does not appear on the server there is a high chance someone else is kicking it (There seems to be bot's around who automatically kick other bots).

# 18.- What is "Old Sparkle Pickaxe" and can I restore/use it?
You cannot. This is a replacement item for an old bug and it does not serve a purpose and never will. You can dump it.

# 19.- I have been blacklisted from using the bot. What do I do? Can I be unblacklisted?
Chances are you will not be unblacklisted due to you likely having used external scrips to use currency. You however may send a **polite and detailed** appeal to Kodehawa (No an appeal is not is not "I won't do it again", neither is some obviously made up story). You will have to **patiently** wait for him to reply, if he never does that means you will not be unblacklisted. If Kodehawa says no, there is no point in begging. No means no.
Complaining about not having received warns will reduce your chance of being unblacklisted to effectively 0. We do not give warns, this is how zero tolerance policies work.

You may read our Terms and Service before appealing to see if appealing will actually serve any purpose. (<https://github.com/Mantaro/MantaroBot/wiki/Terms-of-Service>)

# 20.- I am trying to cast an item but it is not working?
Since Mantaro version 5.3 you have to quote item names that have multiple words. (i.E Star Pickaxe -> "Star Pickaxe").

# 21.- I have lost my daily can I get it back?
No, there is no actual way for us to refund a daily. And if you have lost it there is probably a very good reason why you did. For instance using the daily command *right* after another command (which fucks with our data).
For more detail on this: <https://github.com/Mantaro/MantaroBot/issues/258>