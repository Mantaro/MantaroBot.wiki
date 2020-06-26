# WORK IN PROGRESS

# What is the Birthday Announcer?
The Birthday Announcer is a function in Mantaro that allows her to send a birthday message to celebrate someone's birthday. Mantaro will send a message in the specified channel for each user and will provide them with the specified birthday role for that day.

# How do I enable the Birthday Announcer?
Before enabling the birthday announcer you need to check some things first.
*   You need to choose a channel in which Mantaro will announce the birthdays.
*   You need to choose a role to be assigned on each birthday.*

*Make sure that the role you choose is **not** a role with permissions you would not want all users to have. As well, make sure that the role is **not** an actively used role, for example a role called Member that is given to everyone is not a good choice.

Once you have those two you can use `~>opts birthday enable <channel name> <role name>` to activate the Birthday Announcer.

![](https://i.imgur.com/c1T9vAd.png)

Once again there's a couple of things to keep in mind.
*   You have to **type** the name of both channel and role. **Do not mention them**.
*   If your role name has spaces on it (it's not a single word) then you have to type the name in quotes. "Just like this"
*   If your role name has special characters on it know that Mantaro at times does not recognize them and will fail the command because of them. You can rename the role so it does not have special characters, setup the announcer and then rename your role back.

# How to setup a custom birthday message?









