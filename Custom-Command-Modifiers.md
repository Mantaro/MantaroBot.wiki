# A list of all Modifiers that can be used in custom commands.

### Base modifier:

* **$(event)**: 
    * This will return a mention of the one who executed the command together with a mention of the channel the command was used in. [Like this.](https://image.prntscr.com/image/qr8q1VC1SVCyrIX6_zleOA.png)

### Guild modifiers:

* **$(event.guild)**: 
    * This will return the name of the guild the command was used in. [Like this.](https://image.prntscr.com/image/-DbRUuraRRSZS587IpmJXw.png)
* **$(event.guild.name)**: 
    * This will return the name of the guild the command was used in. [Like this.](https://image.prntscr.com/image/UaOL6t_nRAO86CfQKzxSIA.png)
* **$(event.guild.owner)**: 
    * This will return a mention of the guild owner of the guild command was used in. [Like this.](https://image.prntscr.com/image/kTqYi80TT5_Dr9KsTfqHiA.png)
* **$(event.guild.owner.username)**: 
    * This will return the username of the guild owner of the guild the command was used in. [Like this.](https://image.prntscr.com/image/XF7reaS-Tfy2cKUqLfugCw.png)
* **$(event.guild.owner.discriminator)**:
    * This will return the discriminator (#XXXX) of the guild owner of the guild the command was used in. [Like this.](https://image.prntscr.com/image/lBetCMKhTm6PosfTuuLGfQ.png)
* **$(event.guild.owner.game)**:
    * This will return the current playing status of the guild owner of the guild the command was used in. (None if no game) [Like this.](https://image.prntscr.com/image/z_uSh7hCRsmpn3q4AM4pkQ.png)
* **$(event.guild.owner.status)**:
    * This will return the current online status of the guild owner of the guild the command was used in. [Like this.](https://image.prntscr.com/image/oOA5EZ8fRZyzT3wwvJMNWg.png)
* **$(event.guild.owner.id)**:
    * This will return the id (unique identifier) of the guild owner of the guild the command was used in. [Like this.](https://image.prntscr.com/image/2pHYkADTQgGmIgmENtJ6Ew.png)
* **$(event.guild.owner.name)**:
    * This will return the current nickname of the guild owner of the guild the command was used in. (Username if none) [Like this.](https://image.prntscr.com/image/rtfEwEqsQ7u5UAQsogS5mw.png)
* **$(event.guild.owner.avatar)**:
    * This will return the avatar url of the guild owner of the guild the command was used in. [Like this.](https://image.prntscr.com/image/ZcIXa3tHRkeZLSGRxlmrQQ.png)
* **$(event.guild.region)**:
    * This will return the Voice Region of the guild the command was used in [Like this.](https://image.prntscr.com/image/j5UZhIxxSDmGN14YbiR5mg.png)
* **$(event.guild.publicChannel)**:
    * This will return the channel mention of the default channel of the guild the command was used in [Like this.](https://image.prntscr.com/image/ErqHjjA7SmaQLilSYteLPQ.png)

  *Note: This might return an error on newer guilds due to the changes made by Discord in terms of Default Channels.*
* **$(event.guild.publicChannel.topic)**:
    * This will return the channel topic of the default channel of the guild the command was used in [Like this.](https://image.prntscr.com/image/fhHrqGOFTrysMfEU31dlVw.png)

  *Note: This might return an error on newer guilds due to the changes made by Discord in terms of Default Channels.*
* **$(event.guild.publicChannel.name)**:
    * This will return the channel name of the default channel of the guild the command was used in [Like this.](https://image.prntscr.com/image/vYz0uvm2SCWP0UAu8XPbVg.png)

  *Note: This might return an error on newer guilds due to the changes made by Discord in terms of Default Channels.*
* **$(event.guild.publicChannel.id)**:
    * This will return the channel id (unique identifier) of the default channel of the guild the command was used in [Like this.](https://image.prntscr.com/image/DCiJzvpVQOybb9UoO5Xx0Q.png)

  *Note: This might return an error on newer guilds due to the changes made by Discord in terms of Default Channels.*
* **$(event.guild.publicChannel.mention)**:
    * This will return the channel mention of the default channel of the guild the command was used in [Like this.](https://image.prntscr.com/image/-95vYDe8SpOCYYEBaidUcw.png)

  *Note: This might return an error on newer guilds due to the changes made by Discord in terms of Default Channels.*
* **$(event.guild.totalusers)**:
    * This will return the ammount of users inside the guild the command was used in [Like this.](https://image.prntscr.com/image/8zIF-uq4QDiQ9mT1tzZCbA.png)

### Me (Mantaro) modifiers:

* **$(event.me)**:
    * This will return a mention of Mantaro. [Like this.](https://image.prntscr.com/image/GWZTFlOpRz_QKwBehpuymQ.png)
* **$(event.me.username)**:
    * This will return the username of Mantaro. [Like this.](https://image.prntscr.com/image/rOmv5rJ8Q42aS4pVtfXKfw.png)
* **$(event.me.name)**:
    * This will return the current nickname of Mantaro. (Username if non) [Like this.](https://image.prntscr.com/image/1c6EMG21Teer7DQliBI1YQ.png)
* **$(event.me.game)**:
    * This will return the current playing game of Mantaro. (Note: this will always be "Hold on to your seatbelts") [Like this.](https://image.prntscr.com/image/5q0UeMiTSLSFIkhkx-BjgA.png)
* **$(event.me.status)**:
    * This will return the current online status of Mantaro. (Note: this will always be "Online".) [Like this.](https://image.prntscr.com/image/v1TZFFwPSNGrii8dPPEQNg.png)
* **$(event.me.id)**:
    * This will return the id (unique identifier) of Mantaro. [Like this.](https://image.prntscr.com/image/xOe072fmTpSHvmvncF-LQQ.png)
* **$(event.me.avatar)**:
    * This will return the avatar URL of Mantaro. [Like this.](https://image.prntscr.com/image/uNxeAiDsSbucYdjj6Q4V2w.png)

### Author (Command executer) modifiers:

* **$(event.author)**:
    * This will return a mention of the command user. [Like this.](https://image.prntscr.com/image/NW76k6r-QteIy8BJRIkdlA.png)
* **$(event.author.username)**:
    * This will return the username of the command user. [Like this.](https://image.prntscr.com/image/KTD-IY9STUq5eTOSjf_51w.png)
* **$(event.author.name)**:
    * This will return the nickname of the command user. (Username if none) [Like this.](https://image.prntscr.com/image/tHcmZnbdRbO7K2Z5-NMU5g.png)
* **$(event.author.discriminator)**:
    * This will return the discriminator (#XXXX) of the command user. [Like this.](https://image.prntscr.com/image/7rND7AVpR-65w-X_k3VtfA.png)
* **$(event.author.game)**:
    * This will return the current playing game of the command user. (None if no game) [Like this.](https://image.prntscr.com/image/1WRv4DKoS2WnNapfRk_urw.png)
* **$(event.author.status)**:
    * This will return the current status of the command user. [Like this.](https://image.prntscr.com/image/64OJMRpLQuSPXxynDB2Drw.png)
* **$(event.author.id)**:
    * This will return the id (unique identifier) of the command user. [Like this.](https://image.prntscr.com/image/rtSahA-PTii7GksrZZ7rRQ.png)
* **$(event.author.avatar)**:
    * This will return the avatar URL of the command user. [Like this.](https://image.prntscr.com/image/1zcxvFh0S_WbX0eEOBIWeA.png)

### Message modifiers:

* **$(event.message)**:
    * This will return the raw content of the message. (Does not include prefix and command name) [Like this.](https://image.prntscr.com/image/Tk5RfaZNTTmKFsBLR3pz2A.png)
* **$(event.message.raw)**:
    * This will return the raw content of the message. (Does not include prefix and command name) [Like this.](https://image.prntscr.com/image/x6GndHUPRE6DQNp7WoePwg.png)
* **$(event.message.stripped)**:
    * This will return the stripped (no mentions) content of the message. (Does not include prefix and command name) [Like this.](https://image.prntscr.com/image/uPRyoALESwu7UbsQbH2Kfg.png)

### Channel modifiers:
* **$(event.channel)**:
    * This will return the mention of the channel the command was used in. [Like this.](https://image.prntscr.com/image/N1Hfm5lxRZWTehJehq8UCQ.png)
* **$(event.channel.topic)**:
    * This will return the topic of the channel the command was used in. [Like this.](https://image.prntscr.com/image/iaVAjBkrTie7_btnzwun0w.png)
* **$(event.channel.name)**:
    * This will return the name of the channel the command was used in. [Like this.](https://image.prntscr.com/image/grrqvseAQcaIhGoZbq5gVA.png)
* **$(event.channel.id)**:
    * This will return the id (unique identifier) of the channel the command was used in. [Like this.](https://image.prntscr.com/image/8MmFYXm1QUyEwt9uAH3zsw.png)