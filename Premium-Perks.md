# Audio Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.
* [] = Subcommand List.

Do *not* include the symbols <>, {} or [] when executing any command.

**Permissions:**

* **DJ**: Anyone with the role called "DJ", your stablished DJ role for the server or the one who requested the Song.
* **Admin**: Anyone with the role called "Bot Commander" or the role Permission "Manage Server"

## `~>forceplay {soundcloud} <search term>`
**Description:**<br>
This command forces the searched song to be played, even if there is another song currently playing.

**Requirements:**<br>
* This command requires [**Admin** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).
* This command requires you to be connected to a Voice-Chat.

**Example(s):**<br>
* `~>forceplay https://youtu.be/dQw4w9WgXcQ`
* `~>forceplay Rick Astley - Never Gonna Give You Up`
* `~>forceplay soundcloud Rick Astley - Never Gonna Give You Up`

## `~>forceskip`
**Description:**<br>
This command forces the current song to be skipped.

**Requirements:**<br>
* This command requires [**Admin** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Alias(es):**<br>
* `fs`

**Example(s):**<br>
* `~>forceskip`
* `~>fs`

## `~>forward <time>`
**Description:**<br>
This command will skip the song forward by the time given.

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Alias(es):**<br>
* `skipahead`

**Example(s):**<br>
* `~>forward 2m`
* `~>skipahead 1m20s`

## `~>lyrics {current/search term}`
**Description:**<br>
This command will show you the lyrics for the current song you are playing or for the song you want to search. If no parameter is given then it will search for the lyrics of the current song.<br>

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>lyrics`
* `~>lyrics current`
* `~>lyrics Rick Astley - Never Gonna Give You Up`

## `~>move {vc}`
**Description:**<br>
This command will move Mantaro to the Voice-Chat you specified. If a channel isn't specified it will move Mantaro to the channel you are currently connected to.<br>

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>move Music 1`

## `~>np`
**Description:**<br>
This command will displays the song that is currently playing with timestamps.<br>

**Requirements:**<br>
* This command does not have any specific requirements.

**Example(s):**<br>
* `~>np`

## `~>ns`
**Description:**<br>
This command will show you the song that will play next.<br>

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `nextsong`

**Example(s):**<br>
* `~>np`
* `~>nextsong`

## `~>pause`
**Description:**<br>
This command will pause the music Player or unpause the Player if already paused.<br>

**Requirements:**<br>
* This command does not have any specific requirements.

**Alias(es):**<br>
* `resume`
* `unpause`

**Example(s):**<br>
* `~>pause`
* `~>resume`
* `~>unpause`

## `~>play {soundcloud} <url/search term>`
**Description:**<br>
This command automatically connects Mantaro to your current Voice-Chat and plays the song you specified. When using a search term Mantaro will give you a list of options, you will need to type the number corresponding to the song you wish to play.<br>

**Requirements:**<br>
* This command requires you to be connected to a Voice-Chat.

**Example(s):**<br>
* `~>play https://youtu.be/dQw4w9WgXcQ`
* `~>play Rick Astley - Never Gonna Give You Up`
* `~>play soundcloud Rick Astley - Never Gonna Give You Up`

## `~>playnow {soundcloud} <song url/query>`
**Description:**<br>
This command will place the requested song at the top of the queue and play it once the current song ends.<br>

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).
* This command requires you to be connected to a Voice-Chat.

**Example(s):**<br>
* `~>playnow https://youtu.be/dQw4w9WgXcQ`
* `~>playnow Rick Astley - Never Gonna Give You Up`
* `~>playnow soundcloud Rick Astley - Never Gonna Give You Up`

## `~>queue {page} [clear]`
**Description:**<br>
This command displays the current queue or the selected page of the queue.<br>

**Subcommand(s):**<br>
* `clear`: If this subcommand is used then it clears the full queue.

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge) for the **clear** subcommand.

**Alias(es):**<br>
* `q`

**Example(s):**<br>
* `~>queue`
* `~>q`
* `~>queue 2` will show the page 2 of the queue.
* `~>queue clear` will clear the full queue.

## `~>removetrack <tracknumber/trackrange/first/next/last>`
**Description:**<br>
This command removes the given track(s) from the queue.<br>

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).
* This command requires you to be connected to the same Voice-Chat as Mantaro.

**Example(s):**<br>
* `~>removetrack first` will remove the first track in the queue.
* `~>removetrack next` will remove the upcoming track from the queue.
* `~>removetrack last` will remove the last track from the queue.
* `~>removetrack 2` will remove track 2 from the queue.
* `~>removetrack 1-10` will remove track 1-10 from the queue.

## `~>repeat {queue}`
**Description:**<br>
This command repeats the current track or queue.<br>

**Requirements:**<br>
* This command requires you to be connected to the same Voice-Chat as Mantaro.

**Example(s):**<br>
* `~>repeat` will repeat the current song playing.
* `~>repeat queue` will repeat the current queue playing.

## `~>restartsong`
**Description:**<br>
This command will rewind the current song back to the start.<br>

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Example(s):**<br>
* `~>restartsong`

## `~>rewind <time>`
**Description:**<br>
This command will rewind the song back by the time given.<br>

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Example(s):**<br>
* `~>rewind 1m20s`

## `~>shuffle`
**Description:**<br>
This command will shuffle the current queue.<br>

**Requirements:**<br>
* This command requires you to be connected to the same Voice-Chat as Mantaro.

**Example(s):**<br>
* `~>shuffle`

## `~>skip`
**Description:**<br>
This command skips the current song if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can skip immediately*.

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge) to skip immediately.
* This command requires you to be connected to the same Voice-Chat as Mantaro.

**Example(s):**<br>
* `~>skip`

## `~>stop`
**Description:**<br>
This command makes Mantaro leave the Voice-Chat and empties the queue if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can stop immediately*.<br>

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge) to stop immediately.
* This command requires you to be connected to the same Voice-Chat as Mantaro.

**Example(s):**<br>
* `~>stop`

## `~>volume <number> [check]`
**Description:**<br>
This command sets the volume to the percentage specified (1-100).<br>

**Subcommand(s):**<br>
* `check`: If this subcommand is used then it will show the current volume.

**Requirements:**<br>
* [**This is a Mantaro premium only feature**](https://github.com/Mantaro/MantaroBot/wiki/Premium-Perks).

**Example(s):**<br>
* `~>volume 10`
* `~>volume check`
