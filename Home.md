# About
Geoffrey (pronounced JOFF-ree) started his life as an inside joke none of you will understand.
At some point, she was to become an airhorn bot. Now, they know where your stuff is.

The bot is written 100% in Python. It uses the discord.py API for interfacing with Discord and SQLAlchemy for database access.

Discord nicknames on the server are assumed to be the user's MC username.

# Dependencies
* Discord.py
* SQLAlchemy

# First Time Startup
The first time Geoffrey.py is run, the GeoffreyConfig.ini file is generated. Here, many parameters of the bot can be changed.

### Discord
* token - the bot's discord login token
* status - message to display on the bot's status (Playing {status})
* prefix - command prefix character
* bot_mod - rank id of the bod moderator rank on discord

### SQL Database
* dialect+driver - SQL back-end to use, tested with mysql+mysqldb
* username - SQL usernmae
* password - password for SQL user
* host - SQL server host
* port - SQL server port
* Database - SQL database name

### Minecraft
* dynmap_url - url pointing to the dynmap e.g. http://24carrotcraft.com:8123/
* world_name - the name of the overworld as it would appear on the dynmap

### Logging
* count - number of backups to keep before deleting the oldest log
* rotation_duration - number of days to wait before rotating log files

### Special Names
Users that don't have their MC username as their nickname can be put here following the format:

```
[Discord Display Name] = [MC Account name]

[Special Names]
dootb.in ꙩ ⃤ = aeskdar
Etz = Etzelia
```

### Example Config
```
[Discord]
token = 123
status = Season 4
prefix = ?
bot_mod = 456

[SQL]
dialect+driver = mysql+mysqldb
username = Cool
password = User
host =  localhost
port = 123
database = geoffrey_db

[Minecraft]
world_name = season4
dynmap_url = http://24carrotcraft.com:8123

[Logging]
count = 7
rotation_duration = 1

[Special Names]
dootb.in ꙩ ⃤ = aeskdar
```
