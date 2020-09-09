### **This information is valid for the change done after Mantaro version 5.5.6-1 (so, in 5.6.0)**


## **Introduction**

If you're reading this, is probably either because you're curious, no birthdays popped on your servers or you saw the notice on the Mantaro server, in either case, don't fear: you're safe, and nothing broke. 

**To summarize the change: Now users need to allow the announcement of their birthday on a per-server basis, by using the command `~>birthday server allow`**. Just announce this with a ping and you should be fine.

If you're interested in the technical aspect of this, why it came to be, and why this was needed, you can keep reading, but it's gonna include a ton of technical details that might fly over your head.

**TL;DR:** We can't cache all users anymore due to discord nerfing the stuff needed to do so, _so we don't know what users are in a server_, which was needed to see what users of what server we announced, which made for the need to users to opt-in themselves, to create a map of which users need to be announced per-server.



## **The need for change**

A few months ago, Discord introduced [Gateway Intents](https://discord.com/developers/docs/topics/gateway#gateway-intents), which Mantaro is now using.
This change made a bot unable to use chunking, which is what we used to cache all members on startup, so to combat this we used to use GUILD_PRESENCES to cache users as needed (before PR #342), which populates the member cache fairly quickly.

This change introduced one issue, though: There were *privileged* intents, that you needed to apply to. Mantaro got approved for GUILD_MEMBERS (else welcome/leave messages would have to go), but not for GUILD_PRESENCES (because we only use it for caching), which meant that permanent cache had to go, eventually, and that eventually had to be before the deprecation date of October 2020.


## **The change**

A month ago (August 2020) we started working on a way for Mantaro to work without a permanent, on-startup cache of all members:
Turns out this wasn't exactly easy, since the bot made a LOT of assumptions about users being in the cache, which caused quite a few issues when a user wasn't in the cache (things as simple as looking up a profile or running a custom command would give an unexpected exception).

Well, we had to start working.

[Kodehawa opened PR 342](https://github.com/Mantaro/MantaroBot/pull/342), which tracked the removal of PRESENCE_UPDATE as needed to operate the bot.
As you can see by the number of lines change and custom implementations needed to make the bot assumptions about users stay true, the changes were significant, with about ~2k worth of line changes (the entirety of Mantaro's codebase is about 30k lines of code, so it isn't all of the bot, at least).


## **The issues**

There were two issues with this change:
1. The mute handler assumed a user was in the cache
2. Birthday handling created a so-called guildMap with all of the cached users of the guild

The first issue was fairly easy to tackle by just retrieving the user, as not too many people get muted.

The second issue was big: we *can't* create a guild map by retrieving all members: this would create 40 million requests to discord in a minute! That's silly big!

Neither can we retrieve all users in a guild by doing one request per guild, as that would create ~500k requests in a minute, which is also silly big and would surely get us either API banned or Cloudflare banned.


In short:
1. BirthdayTask is a global task.
2. We have 500k guilds which *may* have members having a birthday today.
3. We no longer store all members of all guilds in memory (which was what the cache did), which means we have no clue of *what members are where*
4. Even if we know which users have a birthday today, we have no clue in *what server* they're in without requesting discord.


## **The solution?**

Eventually, we came up with a solution: make the users themselves create the map.
This involves users themselves "approving" the server to display their birthday, which adds them to a property called allowedBirthdays in GuildData: this all means that the old guildMap is replaced by the user ids on the allowedBirthdays map on GuildData.

Phew. No useless requests are done to Discord! 

This tackles the issue above because now the ids are associated with the server at the user's request on the GuildData object.

But you're seeing this because nobody got announced and this page was on the warning message, right?
Yeah. That is because you need to make your users aware they now have to run `~>birthday server allow` to allow the server they're running the command on to announce their birthday as set on the profile.

## **Quirks**
If a user leaves the server their entry will be deleted from allowedBirthdays, making the need for them to allow the server again.

## **Conclusion**

This wasn't exactly an easy change, as many servers will be affected by this, but at the same time this creates two benefits:
1. The time to loop through the users that need to be assigned will be decreased tenfold.
2. The user's privacy is enhanced by making them aware and in control of which servers to allow to notify their birthday.


## **Random other improvements done**

1. We no longer send one message per birthday, instead, we attempt to send one message and if such message is bigger than 2000 characters, it's split on the latest new line it can be split to and sent in multiple messages, but we avoid sending one message *per* birthday.
2. Due to this change and us not tracking PRESENCE_UPDATE anymore, nor caching all users, the memory and CPU usage of the bot goes down *significantly*: what took us 90GB of RAM and a ton of CPU time to maintain is now down to about 40GB of RAM and minimal CPU usage due to not having to process and serialize hundreds of thousands of PRESENCE_UPDATE payloads anymore.



Love you all, and thanks for using Mantaro!

-- Kodehawa