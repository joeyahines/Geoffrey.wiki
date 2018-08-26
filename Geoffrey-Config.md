### Discord
* token - the bot's discord login token
* status - message to display on the bot's status (Playing {status})
* prefix - command prefix character
* bot_mod - list of rank ids than can use the admin commands. Each rank should be separated by a ','
* error_users - list of user ids who should get a PM when something bad happens to the bot. Each id should be separated by a ','

### SQL Database
* dialect+driver - SQL back-end to use, tested with pymysql
* username - username
* password - user password
* host - server host
* port - server port
* Database - database name

### Minecraft
* dynmap_url - url pointing to the dynmap e.g. http://24carrotcraft.com:8123/
* world_name - the name of the overworld as it would appear on the dynmap
* north_tunnel - name of the north nether tunnel
* east_tunnel - name of the east nether tunnel
* south_tunnel - name of the south nether tunnel
* west_tunnel - name of the west nether tunnel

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
```INI
[Discord]
token = 123
status = Season 4
prefix = ?
bot_mod = 456,789,101112
error_users = 123,456

[SQL]
dialect+driver = mysql+pymysql
username = Cool
password = User
host =  localhost
port = 123
database = geoffrey_db

[Minecraft]
world_name = season4
dynmap_url = http://24carrotcraft.com:8123
north_tunnel = North
east_tunnel = East
south_tunnel = South
west_tunnel = West

[Logging]
count = 7
rotation_duration = 1

[Special Names]
dootb.in ꙩ ⃤ = aeskdar
```
