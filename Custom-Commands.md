# Mantaro's custom command guide.

# Note: This system is deprecated and subject to be "removed"/"changed" in the future for the new system please visit [this page instead](https://github.com/Mantaro/MantaroBot/wiki/Custom-Command-%22v3%22)

**The custom command creation in Mantaro can be as complex or simple as you want. She's pretty flexible about it.**

Note:

*   `~>custom new <name> <response>` will make a NEW command using the name given, and override any command with the same name.
*   `~>custom add <name> <response>` will create an additional response if a command with that name already exists, otherwise it will make a new one.



## Simple command example:
Let's start off easy. Making a command that just says something in plain text is a piece of cake, just do `~>custom new <name> <reply>` [like this](https://i.imgur.com/AEdRgZT.png). Isn't it fun? (They also support markdown, so you can send bold, italic, striked and underscored messages if you want)

## Let's jump a little bit higher.
Let's say you want a command that posts an image. Well, that's actually easy too! You just need to do `~>custom new <name> embed:image:"<image>"` [like this](https://i.imgur.com/dqUYmTT.png) (easy, huh?).

Additionally you can mark a custom command as Not-Safe-For-Work (nsfw) and it cannot used outside of channels marked as NSFW. This is achieved by appending -nsfw to your command creation. [Example](https://i.imgur.com/FU8JSuJ.png)

To see the contents of a command just do `~>custom raw <command>` [like this](https://i.imgur.com/MDVlkNp.png), and it will show the exact content you put for the ~~magic~~ command to work.

## Wanna add a playlist to a custom command?
You can! Just use `~>custom new <name> play:<playlist url>`. It can be a youtube or soundcloud playlist too. It can even be a single song if you want.

An example can be found [here](https://i.imgur.com/ynDgS1K.png).

## Wanna jump even higher?
Custom commands support what's called *modifiers*, which are a set of predetermined custom command actions which might make your commands *spicier* and better. 
A list of those can be found [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Command-Modifiers), so here we will see examples on how they work.
The most useful ones are:
* $(event.author.mention) `Mentions the person who executed the command.`
* $(event.me.mention) `Mentions mantaro.`
* $(event.message.raw) `Basically you can use this to make a ~>say command. Repeats what's after the command.`
* $(event.channel.mention) `Mentions the channel the command was executed on.`
* $(event.channel.topic) `Says the channel topic.`
* $(event.guild.name) `The name of your server.`
* $(event.guild.owner.name) `The server owner's name.`
* $(event.guild.region) `The server region.`

_Basically, you can use those in any form of command._

To create a command with those modifiers just create a command and use those. ([Example](https://i.imgur.com/HBbUZzt.png)). Works with multiple responses too.

## Automating autorole (aka automating ~>iam and ~>iamnot)
Yes you can. Though, you'd have to add it to the ~>iam and ~>iamnot list. (With `~>opts autoroles add <name> <role name>`)
To make this work you need to make a command like `~>custom new iam:<name>`, [just like in this example!](https://i.imgur.com/gsiw9PG.png). `iamnot:` works in the same way, but removes the role.

**Note:** The role has to be in the ~>iam list page.

## Let's go to the final level. Embedded commands.
To be honest, you can make a lot of things with this command, but since this is an tutorial, I'll explain what each variable does before starting. To use this mode, start your command response with `embed:`

There are a few things to consider, but let's start with the modifiers. You can reference where each of those go [here](https://i.imgur.com/XJRMxwe.png). As a note, you don't have to use all of those, only the ones you need.
Here is what we used in the example to fiddle around with: `~>custom new embeds embed:title:"Hi I'm a title!",author:"Ello I'm the author!",authorImg:"https://i.imgur.com/1xIoT72.jpg",thumbnail:"https://i.imgur.com/1xIoT72.jpg",fields:[{name:"I'm a field", value:"I'm the value to the field"}]`

* title:"title" `The title of the embed.`
* description:"description" `The description of the embed.`
* thumbnail:"image url" `The image that shows on the side.`
* image:"image url" `A large image which will show at the bottom.`
* fields:[{name:"name of the first field", value:"value of the first field"}, {name:"name of the second field", value:"value of the second field", inline:false}] `Fields are JSON arrays ([]) of values ({}) with modifiers in them. Name and value speak by themselves, inline is whether the field will join space with any other neighbouring fields. You might want to fiddle around with this to see what works best.`
* color:"color name" `What color the embed should display. You can use hex values for this too. For example color:"red" or color:"0xff69b4"`
* footer:"footer" `The thing it says at the very bottom.`

To use them you need to first separate them with commas, an example being `embed:title:"hello",description:"wew"`

Yes, you can also use all of the previous things in embeds!

## Let's go to the actual final level. Conditional Customs.

_**"If and else" commands:**_

If you want to make a command that has different responses based on input, you can do that too! Let's say you have a command called "wew" and you want it to return "wew1" when you do `~>wew wew`, but you also want it to return "memes" if you do `~>wew <anything else>` without making a second command. As complicated as this might seem, it's actually quite simple.

For the example above you would do the following: `~>custom new wew @if{$(event.message.raw);equals;wew;wew1;memes}`. With that, it will return "wew1" on `~>wew wew`, and "memes" on anything else. [Like this](https://i.gyazo.com/0fb5c1cb759716e3ed0b325afafa8e28.png).

You can do this with any modifier, and for any response (including embeds) you just replace the lines accordingly. 
**Example:** `~>custom new status @if{$(event.author.game);equals;None;embed:title:"$(event.author.name), you are playing:",description:"Nothing",footer:"Why don't you get out in the world? Make some friends. Could be good for you.",color:"member";embed:title:"$(event.author.name), you are playing:",description:"$(event.author.game)",footer:"Hope it's a fun one!",color:"member"}` will look like [this](https://i.gyazo.com/91e083221426c6b894145cff86ab2a5c.png). Please note that the prefix is always `~>` unless you've set it to something else.

This also works with inequalities and checks for the message text being anything other than what's specified. For example, `equals;None` means it has to be "None" in order to trigger while `not-equals;None` means it has to be anything but "None" to trigger.

To note: `equals;;` or `not-equals;;` checks for an empty message, for example if you do `$(event.message.raw);equals;;`, it will only trigger if no input is given.

Reference: `@if{thing to compare;function;comparator;if;else} `

_**"Multiple If's" commands:**_

So let's say you have a command called "wew2" and you want it to return "memes" if you do `~>wew2 memes`, but you also want it to return "wew" if you do `~>wew2 wew`, but you ALSO want it to return "wew2" if you just do `~>wew2`.

This starts to get complicated but it's still possible! For the example above you would do `~>custom new wew2 @if{$(event.message.raw);equals;memes;memes}@if{$(event.message.raw);equals;wew;wew}@if{$(event.message.raw);equals;;wew2}` [like so](https://i.gyazo.com/b85707515bbf1fadb0273d97fa2e1560.png).

**Note:** Doing anything but `~>wew2 memes`, `~>wew2 wew` or `~>wew2` will return _nothing_. `~>wew2 Test` will return no message from Mantaro.

Does this support embeds?
Yes, yes it does.

Example: `~>custom new wew2 @if{$(event.message.raw);equals;memes;embed:title:"memes"}@if{$(event.message.raw);equals;wew;embed:title:"wew"}@if{$(event.message.raw);equals;;embed:title:"wew2"}` will look like [this](https://i.gyazo.com/698c1259eb6e2e756fbdb13f79c0cd53.png).

_**There are more options for the conditionals besides equals/not-equals and @if{}. Further information to be added in the future.**_

## Custom import
Allows you to import a custom command from another server [like this](https://i.imgur.com/eFfxYKN.png)
## Custom Eval
So you want to use custom commands to show something, but you don't actually want to create the command? Sure thing.
Using `~>custom eval` allows you to evaluate (simulate) a custom command without creating it. It supports everything that you can find in this guide. [Here is an example.](https://i.imgur.com/1cMMXwM.png)

## Custom Edit
So you made a mistake while making a custom command? No worries. You can edit any response using `~>custom edit <command> <response number> <new content>`. [Like this.](https://i.imgur.com/Gc4Ymjv.png)

## Custom Rename
You want to change the name of an existing custom command? I gotchu. You can use `~>custom rename <old name> <new name>` to edit the name of any custom command. [Like this.](https://i.imgur.com/tqAwdqg.png)

## Custom View

You can view a single response of a custom command by using `~>custom view <command name> <response number>`

## Custom info
Custom info provides you with information about who made the command and what meta data it has. The best part about this is it carries over from imports so you can see who original made an imported command! [Example](https://i.imgur.com/VC3nXRB.png)