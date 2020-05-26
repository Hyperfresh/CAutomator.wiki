You will need the following modules installed through pip:

- discord.py
- tinydb
- python_dotenv
- speedtest-cli (speedtest)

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
5. Create a .env file in your copy of CAutomator, with following code:
```
# .env
DISCORD_TOKEN=<token>
```
where <token> is your bot token.

6. Run bot.py - if you run into issues, please feel free to open an issue on this repository :)

## *nix
1. Clone this repository onto your machine, or download a ZIP.
2. Create a .env file in your copy of CAutomator, with following code:
```
# .env
DISCORD_TOKEN=<token>
```
where `<token>` is your bot token.

3. Run bot.py - if you run into issues, please feel free to open an issue on this repository :)