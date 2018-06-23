# Server Options
_**You can get a list of all options without going to this wiki by doing:**_ `~>opts ls` or `~>opts list`. [Preview.](https://image.prntscr.com/image/ejN0ANeuRsG4b8yoIH43UA.png)

Just as a general statement, don't include the `<>` from the examples on the actual command, they mean that it's an argument you have to fill.

If the role has a space, try wrapping it in quotes if it doesn't work when you try to set it as x thing.

## Basic Server Configuration
These include some basic configuration you can do like setting a custom Prefix

| Type          | Command             | Preview                                     |
|:---------------:|:---------------------:|:---------------------------------------------:|
| Custom Prefix | `~>opts prefix set <prefix>` | [Like This](http://i.imgur.com/OIzCHnh.png) |
| Restricting Custom<br>Command Creation| `~>opts admincustom true/false`| [Like This](http://i.imgur.com/QxQHoKP.png)|
| Time Setting for time based commands | `~>opts timedisplay set 12h/24h` | N/A |
| Enable Birthday announcer | `~>opts birthday enable <channel name> <role name>` | [Like This](http://i.imgur.com/HGQMN9Q.png) |
| Disable Birthday announcer | `~>opts birthday disable` | N/A |
| Blacklist a tag from imageboard commands (danbooru etc.) | `~>opts imageboard tags blacklist add <tag>` | N/A |
| Unblacklist a tag from imageboard commands | `~>opts imageboard tags blacklist remove <tag>` | N/A |


Please note that the role you provide in the birthday announcer commands is **not** a determination for who will be checked. Mantaro will check every person on the server and **assign** that role to them on their birthday and remove it the next day.


## Welcome and Leave messages
These inlcude all the things you need for Welcome and Leave messages you can also use one of [these](https://github.com/Mantaro/MantaroBot/wiki/Custom-Command-Modifiers#modifiers-for-welcomeleave-messages) in them
To get started you will have to run the commands in the order they are in this table :>. They also support embeded messages
check the [custom command documentation.](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands) for that.

For a detailed tutorial click [here](https://github.com/Mantaro/MantaroBot/wiki/Welcome-and-Leave-Messages-tutorial)


| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Channel            | `~>opts usermessage channel `           | [Like This](http://i.imgur.com/eLsc4Zy.png) |
| Join/Leave Message | `~>opts usermessage leavemessage/joinmessage ` | [Like This](http://i.imgur.com/ipFEBzv.png) |
| Enable/Disable ignoring bots | `~>opts server ignorebots joinleave toggle` | N/A |
| Disabling | `~>opts usermessage resetdata` | N/A |
| Set a separate channel for join | `~>opts usermessage join channel <channel>` | N/A |
| Set a separate channel for leave | `~>opts usermessage leave channel <channel>` | N/A |
| Reset the separate channel for join | `~>opts usermessage leave resetchannel` | N/A |
| Reset the separate channel for leave | `~>opts usermessage join resetchannel` | N/A |

## Autorole on join & Self-assignable roles
You can assign newly joined members to a specific role aswell as you can setup roles that people can claim themself using the `~>iam` command

| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Set Autorole           | `~>opts autorole set <role name>`          | [Like This](http://i.imgur.com/koNFKk5.png) |
| Remove Autorole           | `~>opts autorole unbind`          | N/A |
| Enable/Disable ignoring bots for the autorole | `~>opts server ignorebots autoroles toggle` | N/A |
| Add a Self-Assignable | `~>opts autoroles add <iam name> <name of the role>` | [Like This](http://i.imgur.com/Vr7JsUw.png) |
| Remove a Self-Assignable | `~>opts autoroles remove <iam name>` | N/A |
| Clear all Self-Assignables | `~>opts autoroles clear` | N/A |


## Server Logs
You can enable server logs to see deleted and edited messages aswell as Moderation actions etc.

| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Enabling           |  `~>opts logs enable <log channel name>`          | [Like This](http://i.imgur.com/dF7b0R8.png) |
| Disabling | `~>opts logs disable` | N/A |
| Exclude a Channel | `~>opts logs exclude <name>` | [Like This](http://i.imgur.com/bQVmM48.png) |
| Include an excluded Channel | `~>opts logs exclude remove <name>` | [Like This](http://i.imgur.com/1CQqVrU.png) |
| Clear all excluded Channels | `~>opts logs exclude clear` | N/A |
| Exclude a user | `~>opts modlog blacklist @mention` | [Like This](https://i.gyazo.com/8e6c3d8940f48cf30756cbd579cb46cd.png) |
| Include an excluded User | `~>opts modlog whitelist @mention` | N/A |

## Disabling Commands & Channels & Categories
| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Disable a Command fully | `~>opts server command disallow <command name>` | [Like This](http://i.imgur.com/amdL6VW.png) |
| Allow a command again | `~>opts server command allow <command name>` | [Like This](http://i.imgur.com/isEvyce.png) |
| Disable a channel fully | `~>opts server channel disallow <channel name>` | [Like This](http://i.imgur.com/Rn6sdXQ.png) |
| Enable a channel again | `~>opts server channel allow <channel name>` | N/A |
| Disable a command in a channel | `~>opts server command specific disallow <channel name> <command name>` | [Like This](http://i.imgur.com/bO5YzUs.png) |
| Enable a command in a channel | `~>opts server command specific allow <channel name> <command name>` | N/A |
| Disable a category fully | `~>opts category disable <category>` | [Like This](https://i.gyazo.com/c77ea137f903ef9e1d8cb7cf01715552.png) |
| Enable a category again | `~>opts category enable <category>` | N/A |
| Disable a category in a channel | `~>opts category specific disable <category> <channel name>` | [Like This](http://i.imgur.com/jTMJcDi.png) |
| Enable a category in a channel | `~>opts category specific enable <category> <channel name>` | N/A |
| Disable a role from using commands | `~>opts server role disallow <role name>` | N/A |
| Allow a role to use commands |  `~>opts server role allow <role name>` | N/A |
| Disallow a role to use a specific command | `~>opts server role specific disallow <command> <role name>` | N/A |
| Disallow a role to use a whole category | `~>opts category role specific disable <category> <role name>` | N/A |
| Allow a role to use a whole category | `~>opts category role specific enable <category> <role name>` | N/A |

## Music Configuration
Some small configuration options for the Music feature. 

| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Lock Mantaro to a Voice Channel | `~>opts music channel <channel name>` | [Like This](http://i.imgur.com/VtGvOZ8.png)
| Clear the Music Channel | `~>opts music clearchannel` | N/A |
| Disable/Enable the Music announcer | `~>opts musicannounce toggle` | N/A |
| Fairqueue (Duplicate Song limit) | `~>opts fairqueue max <number>` | N/A |

## Auto-Mod & Moderation Options
Configure the basic moderation and setup an auto-mod for discord invites and spam.

| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Link Protection | `~>opts linkprotection toggle` | N/A |
| Link Protection Channel Whitelist | `~>opts linkprotection channel allow <channel>` | [Like This](https://i.gyazo.com/35df730102f6c00694fa25c96e16e557.png)
| Link Protection Channel Blacklist | `~>opts linkprotection channel disallow <channel>` | N/A |
| Link Protection User Whitelist | `~>opts linkprotection user allow @mention` | N/A |
| Link Protection User Blacklist | `~>opts linkprotection user disallow @mention` | N/A |
| Mute role | `~>opts muterole set <role name>` | [Like This](https://i.gyazo.com/f05a2e70f06c0c09a3fcdae00e38e79b.png)
| Set Default Mute Timeout | `~>opts defaultmutetimeout set <time>` | [Like This](https://i.gyazo.com/1e9ffaaaea73e9dbfb0e95d206260d1d.png) |
| Reset Default Mute Timeout | `~>opts defaultmutetimeout reset` | N/A |
| Forgot your current settings? | `~>opts check data` | N/A |
| Want to reset everything? | `~>opts reset all` | N/A |
| Add someone to the LocalBlacklist | `~>opts localblacklist add @mention` | [Like This](http://i.imgur.com/7kbtU0C.png) |
| Remove someone from the LocalBlacklist | `~>opts localblacklist remove @mention` | N/A |
| Stuck poll or game? | `~>opts lobby reset` | N/A |

## Levelup Messages

| Type               | Command                                 | Preview                                     |
|:--------------------:|:-----------------------------------------:|:---------------------------------------------:|
| Enable/Disable | `~>opts levelupmessages toggle` | [Like this](https://i.imgur.com/xmruKh0.jpg) |
| Set a message | `~>opts levelupmessages message set <text>` | N/A |
| Reset the message | `~>opts levelupmessages message clear` | [Like this](https://i.imgur.com/0iWn07k.jpg) |
| Set the channel lvl up messages are send to | `~>opts levelupmessages channel set <channel>` | [Like this](https://i.imgur.com/2t5oTaV.jpg) |
