# What is v3?
v3 will be the future of custom commands. Currently it is not available in Mantaro but in Mantaro Patreon (Premium Bot). It features a far more customizable and cleaner experience compared to the original custom commands. The name v3 originates from the fact that it is the third instance of custom command handling.

Please understand that this wiki as-well as v3 itself is in a very early (though mostly bug free stage) and there might be things that don't work and/or are not properly documented.

# How do you use v3?
First of all for normal non-embed, non-conditional commands there is no actual difference and you are far better off reading the legacy wiki of v2 which you can find [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Commands).\
If you do however use embeds or conditionals you may read on in this wiki. A general thing to understand is that in order to use v3 you will *have* to prepend `v3:` to your custom command contents. For the sake of future migration and ease of reading we will however go over all aspects of custom commands here.

<sub>All documentation is done on the Premium bot due to not being a feature in Mantaro at the time of documenting</sub>

# Basics

*   `~>custom new <name> <response>` Will make a NEW command using the name given, and override any command with the same name.
*   `~>custom add <name> <response>` Will create an additional response if a command with that name already exists, otherwise it will make a new one.
*   `~>custom rm <name>` Removes a custom command entirely.
*   `~>custom raw <name>` Will show you all responses (including response numbers) of a custom command.
*   `~>custom info <name>` Will print detailed information about a custom command. Creator, nsfw flag etc.
*   `~>custom view <name> <response number>` Will show you the exact content of a specific response.
*   `~>custom rename <edit> <response number> <new content>` Allows you to edit a specific response of a custom command.
*   `~>custom eval <content>` Allows you to evaluate (run without creating it) a custom command.
*   `~>custom import <name>` Allows you to import a custom command from another server you are in.

# Simple Commands
Okay so let's start off super simple by just creating a very easy custom command.\
![](https://i.imgur.com/7drG29o.png)

Seems easy enough right? Well it is. Please note that even if you do use v3 here (`v3:Hi!`) there will be no actual difference (From here on every documentation point that has no difference will say "no noticeable difference"). Obviously you want to know how to go a bit more complex though.

# Modifiers
WIP

# Automating Play and Iam roles

You can also automate playing music and claiming/unclaiming self-assignable roles.

If you want to create a music shortcut your content will have to be `play:<url to song>`. Mantaro will then act as if you were using the play command with this url when you run the command.

If you want to make the command assign an existing iam role your content will have to be `iam:<name of the iam role>`\
If you want to do the opposite and you want the command unassigned an existing iam role you will have to put `iamnot:<name of the iam role>`.\
In both cases Mantaro will act as if that person did `~>iam <name of the iam role>` and `~>iamnot <name of the iam role>` respectively if they run the command.\
For more info on iam roles please check [here](https://github.com/Mantaro/MantaroBot/wiki/Configuration).

Please note that neither of these are compatible with v3 (aka you cannot do v3:play:, v3:iam:, v3:iamnot due to only one "type" being usable at once). Not that there would be any difference anyway.

# Embeds
## What is new with this in v3?
The syntax has changed from `embed:<json>` to `@{embed;<json>}`. (Note you can still use embed: but it is not compatible with v3 (aka you cannot do v3:embed: but v3:@{embed;...})

## What is an Embed?
Okay let's start by making a simple embed. First let's look at what an embed even is:
![](https://i.imgur.com/PqSsAMG.png)
* `title:"your text here"` - Will set what you see as "Title Text" in the image above.
* `description:"your text here"` - Will set what you see as "Description".
* `thumbnail:"valid image url here"` - Will set the top-right image.
* `image:"valid image url here"` - Will set the big bottom image.
* `author:"your text here"` - Will set what you see as "Author Name".
* `authorImg:"valid image url here"` - Will set the image you see next to "Author Name".
* `footer:"your text here"` - Will set what you see as "Footer text"
* `footerImg:"valid image url here"` - Will set the image you see next to "Footer text".
* `color:"hex code/color name here"` - Will set the color of the purple strip you see on the left.
* `fields:<field sytanx (check slightly below)>` - For this one the syntax with [] and {} is important. As-well as you need at least a value and a name in each {}. Name will set what you see as "Field name" and value what you see as "Field value", inline will determine whether the field will be in a separate line (like the first one in the image) or next to an existing one. Inline can be either true or false or be omitted entirely.

Field Syntax:
```js
[
{name:"name of the first field",
value:"value of the first field", inline:true},
{name:"name of the second field",
value:"value of the second field",
inline:false}
]
```

## How to use an embed in custom commands?
Please pay close attention to the character limits in the image above as-well as the maximum amount of fields. Exceeding those will make your custom command fail! You do not have to use all of the things above you can create your own combinations of them as you like. Additionally please note that `title`, `author`, `field names` and `footer` do *not* support any form of mentions due to discord limitations.

Our syntax for the custom command will have to be `@{embed;<json>}`. With "json" being any assortment of the things you learned above. For instance: `title:"text",description:"text"`. (Note the comma between 2 variables)

As an example we will build the embed above using Mantaro. We will be using this as content:
```js
v3:@{embed;title:"Title text (256 chars)",
description:"Description (2048 chars, Character limit for the **entire** embed is 6000)",
fields:[
{name:"Field name (256 chars)", value:"Field value (1024 chars, Max 25 fields)"}, 
{name:"Inline", value:"Field", inline:true}, 
{name:"Inline", value:"Field", inline:true}
], 
author:"Author Name (256 chars)", 
authorImg:"https://cdn.discordapp.com/avatars/302810118335102976/88bc9d0aa3e196aba1fa4403956027ae.png", 
thumbnail:"https://cdn.discordapp.com/avatars/302810118335102976/88bc9d0aa3e196aba1fa4403956027ae.png",
footer:"Footer text (2048 chars)", 
footerImg:"https://cdn.discordapp.com/avatars/302810118335102976/88bc9d0aa3e196aba1fa4403956027ae.png", 
image:"https://cdn.discordapp.com/avatars/302810118335102976/88bc9d0aa3e196aba1fa4403956027ae.png",
color:"c91191"}
```
In action:
![](https://i.imgur.com/oPs5t44.png)

# Conditional Custom Commands
WIP
