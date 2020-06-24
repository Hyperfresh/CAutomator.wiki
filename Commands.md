`<required> [optional]`
Don't literally type <>, [] etc.

# Role management
**Level 30+ only** - `-role <name> [#hex colour]` / `-delrole`
1. Create your custom role. Do `-role <name> #<[hex colour](https://www.google.com/search?q=color+picker)>`. The # must be implied.
2. Edit your role. Do `-role <name>` to change just the name. Or, imply `#[hex colour]` to change the colour too (but you MUST change the name).
3. Remove your role. Do `-delrole`.

# Internet info
- `-speed`: See how fast my host's network is!
- `-abspeed`: Tells you some info about the `-speed` command.
- `-ping [IP/website]`: Pings discord.com by default, or a place of choice.
- `-getdevcom <comments>`: Read comments from the Game Development Document. `<comments>` is a number

# YouTube downloading
`-ytdl <link> [mp3/mp4/list]` - Keep in mind there's an 8MB upload limit so your file may not upload!
1. Download as MP3. `-ytdl <youtube link> [mp3]`. If no argument provided after link, video will be downloaded as MP3.
2. Download as MP4. `-ytdl <youtube link> mp4`. Video will be downloaded, then compressed as much as possible, then uploaded.
3. Download as zip of MP3s. Useful for downloading from a playlist. `-ytdl <youtube playlist> [list]`.

# Weather
`-weather <place> [-bom]`
1. Check the weather for somewhere in Australia using http://bom.gov.au - `-weather <place> -bom`. Place must be a capital city of a state (eg, adelaide) or state (eg, sa)
2. Check the weather for anywhere in the world using http://wttr.in - `-weather <place>`.

# Misc
- `-about`: Tells you some info about me!
- `-whoami`: Tells you who you are!
- `-help`: Tells you where to find commands.
- `-os`: Tells you information on the OS the bot is running on.
- `-time`: Tell you the time in South Australia

**Bot Master** - can only be run by Bot Master (Hyperfresh#8080)
- `-sh <command>`: Run a shell command. *This will freeze the bot for a bit!*
- `-ps <command>`: Run a powershell command. *This will freeze the bot for a bit!*
- `-update`: Fetch and pull latest commits from the CAutomator repository, and then restart CAutomator.
- `-py <command>`: Run a python command. *This will freeze the bot for a bit!*
- `-rb`: Reboot CAutomator.
- `-shutdown`: Shut down CAutomator.
- `-file <file>`: Get a file from within CAutomator's directory.

More commands to come!