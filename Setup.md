You will need the following modules installed through pip:

- discord.py
- tinydb
- python_dotenv
- Additionally, you will also need the speedtest CLI for `-speed` to work. You can download at https://www.speedtest.net/apps/cli

## Windows
1. Clone this repository onto your machine, or download a ZIP.
2. Create a separate folder (maybe in Documents). This setup will assume `%userprofile%\Documents\CAuto` (`CAuto`).
3. Assuming you installed Python from python.org, create `start.cmd` in `CAuto` with the following code:
```cmd
py %userprofile%\documents\github\cautomator\bot.py >> log.txt
```
``>> log.txt`` is optional, it is only for, well, logging.
- If you installed Python through the Microsoft store, change `py` to `python`.
- You can create a link to this batch file in your computer's startup so it runs when you login - this will be at `%userprofile%\appdata\roaming\microsoft\windows\start menu\programs\startup`.
4. Copy `CAutomator.png` to `CAuto`.
5. For `-speed` to work, [download the speedtest CLI](https://www.speedtest.net/apps/cli). Place `speedtest.exe` in `CAuto`.
6. Create speed.cmd in CAuto with the following code:
```cmd
echo Process > %cd%\inprocess.txt
start /b %cd%\speedtest.exe --accept-license --selection-details --f csv > NUL >> %cd%\speeds.csv
```
7. Create a .env file in your copy of CAutomator, with following code:
```
# .env
DISCORD_TOKEN=<token>
```
where <token> is your bot token.

8. Run bot.py - if you run into issues, please feel free to open an issue on this repository :)

## *nix
1. Clone this repository onto your machine, or download a ZIP.
2. For `-speed` to work, download the speedtest CLI. Ideally, please try installing through a package manager.
- If you're on Debian/Ubuntu, use [`apt`](https://www.speedtest.net/apps/cli#ubuntu).
- If you're on macOS (Darwin), use [`brew`](https://www.speedtest.net/apps/cli#macos). [*Make sure you have `brew` installed*](http://brew.sh).
- If you're on another \*nix distro, [refer to the Speedtest CLI download page](https://www.speedtest.net/apps/cli).
3. Create `speed.sh` in your copy of CAutomator with the following code:
```sh
echo "Process" > inprocess.txt
speedtest --accept-license --selection-details --f csv > NUL >> speeds.csv
```
4. In `bot.py`, find `# speed.cmd sets as process`. You should find the following snippet of code:
```py
print('SPEED TEST REQUESTED:')
print(os.system('speed.cmd')) # speed.cmd sets as process
```
Change `'speed.cmd'` to `'sh speed.sh'`. Your snippet of code should now look like:
```py
print('SPEED TEST REQUESTED:')
print(os.system('sh speed.sh')) # speed.sh sets as process
```
5. Create a .env file in your copy of CAutomator, with following code:
```
# .env
DISCORD_TOKEN=<token>
```
where `<token>` is your bot token.

6. Run bot.py - if you run into issues, please feel free to open an issue on this repository :)