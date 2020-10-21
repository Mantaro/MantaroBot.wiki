# Audio Commands
## Basic Knowledge

**Parameters:**

* <> = Required argument.
* {} = Optional Argument.

Do *not* include the symbols <> or {} when executing any command.

**Permissions:**

* **DJ**: Anyone with the role called "DJ" or the one who requested the Song.
* **Admin**: Anyone with the role called "Bot Commander" or the role Permission "Manage Server"

## `~>forceplay {soundcloud} <search term>`
**Description:**<br>
This command forces the searched song to be played, even if there is another song currently playing.

**Requirements:**<br>
* This command requires [**Admin** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).
* This command requires you to be connected to a voice channel.

**Example(s):**<br>
* `~>forceplay https://youtu.be/dQw4w9WgXcQ`
* `~>forceplay Rick Astley - Never Gonna Give You Up`
* `~>forceplay soundcloud Rick Astley - Never Gonna Give You Up`

## `~>forceskip`
**Description:**<br>
This command forces the current song to be skipped.

**Requirements:**<br>
* This command requires [**Admin** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Example(s):**<br>
* `~>forceskip`

## `~>forward <time>`
**Description:**<br>
This command will skip the song forward by the time given.

**Requirements:**<br>
* This command requires either [**Admin** or **DJ** permissions](https://github.com/Mantaro/MantaroBot/wiki/Audio-Commands#basic-knowledge).

**Example(s):**<br>
* `~>skipahead 1m20s`


## `~>lyrics {current/search term}`
Will show you the lyrics for the current song you are playing or for the song you want to search.<br>	

## `~>move {vc}`
Will move Mantaro to the Voice-Chat you specified. For example `~>move Music 1`. If no Voice-Chat was specified it will move Mantaro to the channel you are currently in.<br>

## `~>np`
Displays the song that is currently playing with timestamps.<br>

## `~>ns`
Will show you the song that will play next.<br>

## `~>pause`
Pauses the music Player or unpause the player if already paused.<br>

## `~>play {soundcloud} <url/search term>`
Automatically connects Mantaro to your current Voice-Chat and plays the song you specified.<br>
* **Example 1:** `~>play https://www.youtube.com/watch?v=videoIDhere` will automatically play the given youtube video.
* **Example 2:** `~>play Eden - Drowning.` will search "Eden - Drowning." on youtube and give 4 options to choose from. Typing 1, 2, 3, 4 or 5 will then play the selected song.
* **Example 3:** `~>play https://soundcloud.com/interpret/songname` will automatically play the given soundcloud song.
* **Example 4:** `~>play soundcloud Eden - Drowning.` will search "Eden - Drowning." on soundcloud and give 4 options to choose from. Typing 1, 2, 3,4 or 5 will then play the selected song.

## `~>playnow <song url/query>`
Will but the requested song to the top of the queue and play it.<br>

## `~>queue {clear}`
Displays the current queue or clears the full queue. (Use the reactions to jump between pages.)<br>
* **Example 1:** `~>queue` will return current song queue using the arrow reactions will change pages if multiple.
* **Example 2:** `~>queue clear` will empty the whole queue and disconnect Mantaro from the Voice-Chat. *Requires DJ permissions*

## `~>removetrack <tracknumber/trackrange/first/next/last>`
Removes given track(s) from the queue.<br>
* **Example 1:** `~>removetrack first` will remove the first track in the queue.
* **Example 2:** `~>removetrack next` will remove the upcoming track from the queue.
* **Example 3:** `~>removetrack last` will remove the last track from the queue.
* **Example 4:** `~>removetrack 2` will remove track 2 from the queue.
* **Example 5:** `~>removetrack 1-10` will remove track 1-10 from the queue.

## `~>repeat {queue}`
Repeats the current track or queue. Example: `~>repeat` will repeat the current song and `~>repeat queue` will repeat the whole queue.<br>

## `~>restartsong`
Will rewind the current song back to the start.<br>

## `~>rewind <time>`
Will rewind the song back by the time given. (Example `~>rewind 1m20s`).<br>

## `~>shuffle`
Shuffles the queue. Duh.<br>

## `~>skip`
Skips the current song if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can skip immediately*.<br>

## `~>stop`
Makes Mantaro leave the Voice-Chat and empties the queue if 50% or more of the people in the Voice-Chat vote for it. *People with DJ permissions can stop immediately*.<br>

## `~>volume <check/percentage>`
**Mantaro premium feature**. Sets the volume to the percentage specified (1-100). Using check instead of a number will show the current volume.<br>


































