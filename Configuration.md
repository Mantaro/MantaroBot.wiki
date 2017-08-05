# Mantaro Quick Start Guide

### Options
_**You can get a list of all options without going to this wiki by doing:**_ `~>opts ls` or `~>opts list`. [Preview.](https://image.prntscr.com/image/ejN0ANeuRsG4b8yoIH43UA.png)

_**You can get additional help on how to properly use an option by running their help:**_ `~>opts help <opts>`. [Like this.](https://image.prntscr.com/image/YnP8CjovT326qjtcLBPatg.png)

_______How do I change the prefix?_______ Well, simple, you do `~>opts prefix set <prefix>` and you'll be set! <a href="http://i.imgur.com/OIzCHnh.png">(Example of a query)</a>

_______How do I set a nsfw channel?_______ Lewdie. You do that with `~>opts nsfw toggle`, <a href="http://i.imgur.com/d8bLVzm.png">as follows.</a>

_______Can I lock custom command creation to only admins/managers?_______ Yup. Just do `~>opts admincustom true`, <a href="http://i.imgur.com/QxQHoKP.png">as follows.</a>

_______How about setting up a message for all the people who join/leave my server?_______ You can do that using `~>opts usermessage channel <channel name>` <a href="http://i.imgur.com/eLsc4Zy.png">like this</a> and then you can set the messages using `~>opts usermessage joinmessage <message>` and `~>opts usermessage leavemessage <message>` <a href="http://i.imgur.com/ipFEBzv.png">as follows</a>. Avaliable args are: 
* $(event.user.mention) _Mentions the user who joined_
* $(event.user.name) _Says the name of the person who joined/left_
* $(event.guild.name) _Says the name of the server the person joined/left_
* $(event.channel.mention) Mentions the channel the bot said that in_

To disable this just do `~>opts usermessage resetdata`.

Join/leave messages also support embed messages for more info check the [custom command documentation.](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands)

_**What's all that with the birthday announcer?**_ Well. That works by announcing in the specified channel who is a year older in x day (when that day comes), you can enable it by doing `~>opts birthday enable <channel> <role>`, <a href="http://i.imgur.com/HGQMN9Q.png">like this</a>. It needs a role because on the day of the birthday the bot will assign the role to the person, and then it will need to check if the person was already marked as birthday. Remember to follow the example. To disable this just do `~>opts birthday disable`

_**Can this bot assign a role automatically when x user joins?**_ Yes she can. Just do `~>opts autorole set <role>`, <a href="http://i.imgur.com/koNFKk5.png">like this</a>. If it gives you a selection box just type the number of the role you want and click enter. To disable this just do `~>opts autorole unbind`.

_**Can I disable commands?**_ Yes you can, though I wouldn't know why you would want to have less features! Nevertheless, just do `~>opts server command disallow <command name>` <a href="http://i.imgur.com/amdL6VW.png">like this</a>. To re-enable the command, following the example you'd have to do `~>opts server command allow about`. Replace about with the command you want to re-enable. (<a href="http://i.imgur.com/isEvyce.png">Example</a>)

You can also completely disable channels from listening to commands doing `~>opts server channel disallow <channel name>` <a href="http://i.imgur.com/Rn6sdXQ.png">like this</a>. Doing the same but with `allow` instead of disallow will revert this.

You can also disable certain commands in only one channel by doing `~>opts server command specific disallow <channel name> <command name>` <a href="http://i.imgur.com/bO5YzUs.png">like this</a>.

Ok, next level. You can also disable entire categories `~>opts category enable/disable <category>` [like this.](https://i.gyazo.com/c77ea137f903ef9e1d8cb7cf01715552.png)

ok, final level I promise ~~no I don't~~. You can also disable an entire category in only one channel by using `~>opts category specific enable/disable <category> <channel name>` [like this.](http://i.imgur.com/jTMJcDi.png)

_**Can I do modlogs?**_ Of course. You only need to do `~>opts logs enable <log channel name>` <a href="http://i.imgur.com/dF7b0R8.png">like this.</a> You're good to go! To disable them just do `~>opts logs disable`

_**How do I lock the bot in only one music channel?**_ You can do that by doing `~>opts music channel <channel name>` and choosing from the list it gives you (or if it's just one, you're good to go) <a href="http://i.imgur.com/VtGvOZ8.png">like this.</a> (This example was done in the dev instance, be mindful the prefix is always `~>`). If you want to make Mantaro able to play on all Voice chats again you can use `~>opts music clear`.

_**Can I exclude a channel from logs?**_ Yup. You just do `~>opts logs exclude <name>` <a href="http://i.imgur.com/bQVmM48.png"> like this.</a> Also, you can use `~>opts logs exclude remove <name>`<a href="http://i.imgur.com/1CQqVrU.png"> like this.</a> To clear all of them just do `~>opts logs exclude clear`

_**How do I add autoroles to ~>iam?**_ You do `~>opts autoroles add <name to show> <name of the role>` <a href="http://i.imgur.com/Vr7JsUw.png">like this.</a>. That's it, now it should show in `~>iam list` and be auto-assignable. To remove it just do `~>opts autoroles remove <name>`

_**My game or Poll isn't getting timed out!**_ Just do `~>opts lobby reset` as described in Issue #19.

_**People are typing too fast! Can I enable slowmode?**_ Yes, all you need to do is `~>opts slowmode toggle` to turn it on or off.

_**I don't like people advertising their discord on my server, is there some protection for that?**_ Yep, simply type `~>opts linkprotection toggle` to turn it on or off.

If you want them to be able to post links in specific channels while keeping protection on for every other channel simply type `~>opts linkprotection channel allow <channel>` [like this.](https://i.gyazo.com/35df730102f6c00694fa25c96e16e557.png)

_**I dislike that each song that plays is being announced, can I turn that off?**_ Simply do `~>opts musicannounce toggle` to turn that on or off.

_**Double mentions for action commands like ~>hug are annoying please let me turn it off.**_ Type `~>opts actionmention toggle` to turn mentions in Mantaro's reply on or off.

_**I would like to change ~>time commands to display in either 12h or 24h mode**_ `~>opts timedisplay set 12h/24h` to set the clock type you would like.

_**Ugh. People are spamming the same song over and over again I want to listen to my song aswell.**_ `~>opts fairqueue max <number>` will take care of that. For example ~>opts fairqueue max 5 will allow the same song 5 times and deny the 6th.

_**Someone is extremely abusing the bot on my server and I dislike it, can I exclude them?**_ Yes, you can blacklist them by typing `~>opts localblacklist add <mention>` [like so](http://i.imgur.com/7kbtU0C.png), typing `~>opts localblacklist remove <mention>` will revert that.

_**I forgot all my opts settings and would like to check them what do I do?**_ If you type `~>opts check data` it will list you all your opts settings.

~~_**I would rather type 1-4 than use the reactions 1-4, kinda like before, when queuing music.**_ Simply type `~>opts reactionmenus toggle` to turn reactions on or off.~~ Reactions have been disabled for now, that means this command won't do anything.

_**My mute command isn't working what am I doing wrong?**_ Simply set the mute role by typing `~>opts muterole set <role>` [like so.](https://i.gyazo.com/f05a2e70f06c0c09a3fcdae00e38e79b.png)

_**Can I exclude people from my modlogs?**_ Yep, you can simply type `~>opts modlog blacklist @mention` [like this](https://i.gyazo.com/8e6c3d8940f48cf30756cbd579cb46cd.png) Using whitelist instead of blacklist will revert this change.

_**Can I set a default mute timeout for whenever I use `~>mute` without the time argument?**_ Yep, you can. Simply type `~>opts defaultmutetimeout set <time>` [like this](https://i.gyazo.com/1e9ffaaaea73e9dbfb0e95d206260d1d.png). `~>opts defaultmutetimeout reset` will reset it back to being permanent.

_**The bot is playing music at 2x or more speed?**_ Try using `~>opts musicspeedup fix` while the bot is playing music if that does not help kick and readd the bot.

More in the next section, _FAQ_