# About
Geoffrey (pronounced JOFF-ree) started his life as an inside joke none of you will understand.
At some point, she was to become an airhorn bot. Now, they know where your stuff is.

The bot is written 100% in Python. It uses the discord.py API for interfacing with Discord and SQLAlchemy database access.

# Dependencies
* Discord.py
* SQLAlchemy

# First Time Startup
The first time Geoffrey.py is run, a config file is generated. Included are settings that are useful to change. 

## Discord
* token - the bot's discord login token
* status - message to display on the bot's status (Playing {status})
* prefix - command prefix character 

## SQL Database Args
* dialect+driver - SQL back-end to use, tested with mysql+mysqldb

## Minecraft Args
* world_name - the name of the overworld as it would appear on the dynmap