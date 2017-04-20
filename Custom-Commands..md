# Mantaro's custom command guide.

**The custom command creation in Mantaro can be as complex or simple as you want. She's pretty flexible about it.**

### Simple command example:
Let's start off easy. Making a command that just says something in plain text is a piece of cake, just do `~>custom add <name> <reply>` <a href="http://i.imgur.com/Fs8jbjv.png">like this</a>. Isn't it fun? (Also they support markdown, so you can send bold, cursive and striked, messages if you want)

To add multiple replies to it just create a command with replies separated with `;`, <a href="http://i.imgur.com/91L8gOm.png">like this</a>.

### Let's jump a little bit higher.
Let's say you want a command that posts an image. Well, that's actually easy too! You just need to do `~>custom add <name> imgembed:<image>` <a href="http://i.imgur.com/QOlznhA.png">like this (easy, huh?)</a>.

To see what are the contents of a command just do `~>custom raw` <a href="http://i.imgur.com/76Ro4Nh.png">like this</a>  and it will show the exact content you put for the ~~magic~~ command to work.

### Wanna jump even higher?
Custom commands support what's called *modifiers*, which are a set of predeterminated custom command actions which might make your commands *spicier* and better. 
A list of those can be found 