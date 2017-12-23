# Getting started

To get started you will first have to set your Usermessage channel. You can do that by doing `~>opts usermessage channel <channel name>`. For example: 

* Note: You can now set a separate channel for join (`~>opts usermessage join channel`) and leave (`~>opts usermessage leave channel`) messages.

![](https://i.imgur.com/7sWn95n.png)

After you have done that you can set your very first and basic welcome and leave message.
To set your join message you will have use `~>opts usermessage joinmessage <your text here>`:

![](https://i.imgur.com/7ysBMyh.png)

Now you can set a leave message using `~>opts usermessage leavemessage <yout text>`

![](https://i.imgur.com/OaNffim.png)

Ok, with the basics being covered you can now move to the next step.

# Using Modifiers

So first of all. What are modifiers? Basically modifiers are what you can use to tell the message to for instance mention the user that joined. You can view *all* modifiers [here](https://github.com/Mantaro/MantaroBot/wiki/Custom-Command-Modifiers#modifiers-for-welcomeleave-messages). For the sake of this tutorial we will only cover $(event.user.mention), $(event.user.username), $(event.guild.name) and $(event.guild.totalusers).

So, let's say you want to mention the user that joined. Tell him how many users your server has with him/her joining and also include the server name for simple aesthetics. For this you would do something like.
`~>opts usermessage joinmessage Welcome to $(event.guild.name), $(event.user.mention). You are our $(event.guild.totalusers)th member!`

![](https://i.imgur.com/kmYn1CC.png)

To break this down. 

$(event.guild.name) is replaced with the name of the server.

$(event.user.mention) is replaced with the mention of the user that just joined.

$(event.guild.totalusers) is replaced with the total member count of the server including the person that just joined.

Now let's say you want to do something similiar for the leave message. We will use: `~>opts usermessage leavemessage $(event.user.username) just left $(event.guild.name). Current Members $(event.guild.totalusers).`

![](https://i.imgur.com/kFnFqfQ.png)

Now that you understand modifiers let's move to the final level.

# Using Embeds

You can also use embeds in Welcome and leave messages. To use an embed you will need to know how to work with them.
To start you will need to start off you message with `embed:`
followed by one or more of these:
* title:"text"
* description"text"
* thumbnail:"image url"
* image:"image url"
* fields:[{name:"name here", value:"text here"}, name:"name", value:"text here", inline: true, .....}]
* color:"hex code or member"
* footer:"text"
* footerImg:"image url"
* author:"text"
* authorImg:"image url"

Ok, yes this is complicated so let's make an example: `~>opts usermessage joinmessage embed:author:"Welcome to our server", authorImg:"https://i.imgur.com/VoVaJ0K.png", title:"Please enjoy your stay :>", description:"Please be sure to read our rules carefully thanks~", image:"https://i.imgur.com/74a2QEG.png", thumbnail:"https://i.imgur.com/bosnZ8A.jpg", color:"c91191",footer:"Server owned by MrLar", footerImg:"https://i.imgur.com/R5MoVC5.png"`

Setting it up:

![](https://i.imgur.com/gmOBkxi.jpg)

In action:

![](https://i.imgur.com/3VpvzjO.png)

This will need alot of practice. But basically you can use ANY combination of the above listed things and choose your own text in each of them :>.

# Combining your knowledge

Ok so you learned how to use embeds and modifiers. What about both in one?

`~>opts usermessage joinmessage embed:author:"Welcome to $(event.guild.name)", authorImg:"https://i.imgur.com/VoVaJ0K.png", title:"Please be sure to read our rules carefully thanks~", description:"Please enjoy your stay $(event.user.mention)", thumbnail:"$(event.user.avatar)", color:"c91191",footer:"Server owned by $(event.guild.owner.username)", footerImg:"$(event.guild.owner.avatar)"`

![](https://i.imgur.com/xyYvsFK.jpg)

This of course also works in the leavemessage!
Congrats! Now you are a master of welcome and leave messages within Mantaro! 