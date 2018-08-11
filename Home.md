# About
Geoffrey (pronounced JOFF-ree) started his life as an inside joke none of you will understand.
At some point, she was to become an airhorn bot. Now, they know where your stuff is.

The bot is written 100% in Python. It uses the discord.py API for interfacing with Discord and SQLAlchemy for database access.

# Dependencies
* Discord.py
* SQLAlchemy

# First Time Startup
The first time Geoffrey.py is run, a config file is generated. Included are settings that are useful to change. 

### Discord
* token - the bot's discord login token
* status - message to display on the bot's status (Playing {status})
* prefix - command prefix character
* bot_mod - rank id of the bod moderator rank on discord

### SQL Database Args
* dialect+driver - SQL back-end to use, tested with mysql+mysqldb
* username - SQL usernmae
* password - password for SQL user
* host - SQL server host
* port - SQL server port
* Database - SQL database name

### Minecraft Args
* dynmap_url - url pointing to the dynmap e.g. http://24carrotcraft.com:8123/
* world_name - the name of the overworld as it would appear on the dynmap

### Logging Args
* count - number of backups to keep before deleting the oldest log
* rotation_duration - number of days to wait before rotating log files