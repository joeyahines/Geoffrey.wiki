# About
Geoffrey (pronounced JOFF-ree) started his life as an inside joke none of you will understand.
At some point, she was to become an airhorn bot. Now, they know where your stuff is.

The bot is written 100% in Python. It uses the discord.py API for interfacing with Discord and SQLAlchemy for database access.

Discord nicknames on the server are assumed to be the user's MC username.

# Dependencies
* Python 3.6+
* Discord.py
* SQLAlchemy
* pymysql

# First Time Startup
The first time Geoffrey.py is run, the [GeoffreyConfig.ini](https://github.com/joeyahines/Geoffrey/wiki/Geoffrey-Config) file is generated. Here, many parameters of the bot can be changed to customize the bot.

After populating that file, running Geoffrey.py again will start the bot. Once logged in discord, a OAuth link will be generated to add the bot to a server:
```
Starting logging...
Starting bot...
2018-08-12 13:26:23,803:INFO:bot: Logging into Discord...
2018-08-12 13:26:26,599:INFO:bot: Updating MC usernames...
2018-08-12 13:26:26,788:INFO:bot: Username update done.
2018-08-12 13:26:26,788:INFO:bot: Geoffrey Online, ID: {ID}
2018-08-12 13:26:26,853:INFO:bot: Bot url: https://discordapp.com/oauth2/authorize?client_id={ID}&scope=bot
...
```

# Logging
Geoffrey generates logs of commands run, Discord and SQLAlchemy events, and any errors it encounters. The logs are saved as Geoffrey.log. The duration before rotating the log and the number of logs to keep can be set in [GeoffreyConfig.ini](https://github.com/joeyahines/Geoffrey/wiki/Geoffrey-Config).