**WARNING : This documentation is not finished and therefore not exhaustive. Many things are still missing and what is here is still subject to changes.**

# Player object

You can access the player object through `playerData`. 

**Note :**
- `password` is not accessible on client-side. 
- `permission` and `id` are not stored when client disconnected.

```js
 { 
     id: 'a628687c-c163-4444-a877-035e3be58ee1',
     isBusy: false,
     mapId: 2,
     permission: 100,
     skin:
      { battlerName: 'Actor1_1',
        characterIndex: 0,
        characterName: 'Actor1',
        faceIndex: 0,
        faceName: 'Actor1' },
     stats:
      { hp: 450,
        mp: 90,
        equips: [Array],
        skills: [Array],
        level: 1,
        exp: [Object],
        gold: 0,
        items: {},
        armors: {},
        weapons: {} },
     switches: [Array],
     username: 'someUsername',
     password: 'someHashedPassword'
     x: 13,
     y: 10
  }
```


# Core functions (server-side)

Each core functions can be access through `MMO_Core` followed by the core part called, example : `MMO_Core["database"]`.

## Game data (`/core/gamedata.js`)

This module is an optional module. It will only load if the correct path is given to it and will populate itself with all the database from the game : maps, events, ... For the moment, it doesn't do anything else than exposing those data but it will be used in the future for NPC movements synchronization, live map editing, ...

```js
MMO_Core["gamedata"].path
```
Variable containing path to the game. Default : `../../`
```js
MMO_Core["gamedata"].loaded
```
Variable containing stating if the module has loaded successfully or not. Return a Boolean.

```js
MMO_Core["gamedata"].data
```
Variable containing an object of each data in JSON. Example : `MMO_Core["gamedata"].data["Map001"]`.

```js
MMO_Core["gamedata"].reloadData(callback)
```
Reload the game files in `MMO_Core["gamedata"].data`. Callback is returned when finished.

```js
MMO_Core["gamedata"].saveData(dataName)
```
Save the JSON data back to the file. `dataName` is a string (example : `Map001`)


## Database (`/core/database.js`)

```js
MMO_Core["database"].SERVER_CONFIG
```
Variable containing the server configuration (including offline maps & global switches)

```js
MMO_Core["database"].registerUser({username: "", password: ""}, callback)
```

Register a user. Function takes an object with `username`. 

**Note :** If you set `passwordRequired` to `true`, the function will expect a password too in the object.

```js
MMO_Core["database"].findUser({username: ""}, callback)
```
Find a user by its `username`. Function takes an object with `username` filled.

```js
MMO_Core["database"].findUserById(userId, callback)
```
Find a user by its `UUID`.

```js
MMO_Core["database"].savePlayer(playerData, callback)
```
Save player.
**Note :** `playerData` can be WHATEVER, only the username is required. Example, to just put a new level without affecting the rest of the player object : 
`MMO_Core["database"].savePlayer({username: "someUser", stats: {level: 10}})`

```js
MMO_Core["database"].reloadConfig(callback)
```

```js
MMO_Core["database"].saveConfig()
```

## Security (`/core/security.js`)

```js
MMO_Core["security"].createLog(message)
```
Create a log in the server. It is based on `MMO_Core["security"].debugVerbose`. 
- 1 : No logs.
- 2 : Only logs in the server console.
- 3 : Logs in server console & .log file.

```js
MMO_Core["security"].hashPassword(password)
```
Return the password hashed with SHA-256 + SALT (salt can be changed in `security.js`)

## Socket (`/core/socket.js`)

The socket core integrate modules that can be accessed by `.modules`, example : `MMO_Core["socket`].modules["player"]`

The modules can integrate sub modules that can be access by `.subs`, example : `MMO_Core["socket`].modules["player"].subs["auth"]`

```
MMO_Core["socket"].socketConnection
```
Variable containing the `io` connection.

```js
MMO_Core["socket"].loadModules(path, isSub);
```
Load all the modules from a specific path. 

**Note :** `isSub` should always be equal to `true`.

```js
MMO_Core["socket"].getConnectedSocket(map (optional));
```
Return all the connected sockets in a object where `keys` are `socketId`. 
If argument `map` is given (example: `getConnectedSocket("map-2")`), only return the sockets from given map.



### Socket - Module : player - sub-module : player (`/modules/player/player.js`)

```js
MMO_Core["socket"].modules["player"].subs["player"].getPlayers(map (optional));
```
Return all the connected players in a object where `keys` are `username`. 
If argument `map` is given (example: `getPlayers("map-2")`), only return the players from given map.

```js
MMO_Core["socket"].modules["player"].subs["player"].refreshData(player);
```
Refresh the data of the player (`playerData`) and emit `refresh_player_data`. `player` is expected to be the socket object.

### Socket - Module : player - sub-module : party (`/modules/player/party.js`)

```js
MMO_Core["socket"].modules["player"].subs["party"].getPartyLeader(String partyName);
```
Return the `socket object` of the party leader (including known `playerData`).

```js
MMO_Core["socket"].modules["player"].subs["party"].joinParty(Object joiner, Object joinee);
```
Makes `joiner` join the party of `joinee`.

```js
MMO_Core["socket"].modules["player"].subs["party"].leaveParty(Object leaver);
```
Makes `leaver` leave a party. Note: If party host, the function `disbandParty` will be called.

```js
MMO_Core["socket"].modules["player"].subs["party"].disbandParty(String partyName);
```
Disband a party and eject every players out of it.

```js
MMO_Core["socket"].modules["player"].subs["party"].refreshPartyData(String partyName);
```
Refresh the data the parties by emitting the socket event `refresh_party_data` with an `Object` where keys are `usernames` and contain the `player object` of each party members.


### Socket - Module : messages (`/modules/messages.js`)

```js
MMO_Core["socket"].modules["messages"].sendToMap(String map, String username, String message, String senderId (optional));
```
Send a message to every players on given map (example: `map-2`). `senderId` is optional but should be a `socketId`.  

```js
MMO_Core["socket"].modules["messages"].sendToAll(String username, String message);
```
Send a message to every players on the game.

```js
MMO_Core["socket"].modules["messages"].sendToPlayer(Object player, String username, String message);
```
Send a message to a specific player (player being the socket object)

```js
MMO_Core["socket"].modules["messages"].sendToParty(String partyName, String username, String message);
```
Send a message to a specific party.


# Core functions (client-side)

**WARNING** Most of everything below this line is outdated and will not work anymore. The new developer documentation is currently being written. Meanwhile, feel free to ask for support on Discord.

## MMO_Core

```js
MMO_Core.socket = Object
```
Contain the socket connection.

```js
MMO_Core.allowTouch = Boolean
```
If touch (mobile) is allowed or not. Default is at `true`. **Note:** HTML interfaces are unresponsive if at `true`.


```js
MMO_Core.sendMessage(String) 
```
Make the client send a text message. Trigger socket `new_message`.  

## MMO_Core_Players

```js
MMO_Core_Players.Player 
```

Contain the `player object`. 

```js
MMO_Core_Players.Players
```
Contain an array of connected players on the map ordered by `socketId`. Each object contain the RPG Maker event of the player.  

```js
MMO_Core_Players.savePlayerStats()
```
When called, save current player statistics. (_soon to be replaced for anti-cheat_)

```js
MMO_Core_Players.getPlayerPos()
```
Return an object containing current `x`, `y` and `mapId` of the player.

```js
MMO_Core_Players.updateSkin(payload)
```
Expect argument containing at least `type` (can be `face`, `battler`, `sprite`). Trigger token `player_update_skin`.

```js
MMO_Core_Players.refreshPlayerOnMap()
```
Send a demand to the server to refresh the player to notify changes to other players on the map. Trigger socket `refresh_player_on_map`.

```js
MMO_Core_Players.updateBusy(newState)
```
Send a new busy state to the server (ex: combat, menu, ...)

```js
MMO_Core_Players.refreshStats()
```
Refresh the stats of the player.

## MMO_LoginForm

There is no exposed functions for MMO_LoginForm.

## MMO_Overhead

There is no exposed functions for MMO_Overhead

## MMO_ChatBox

```js
ChatBox.generate()
```

Generate the chat box.

```js
ChatBox.toggle()
```

Toggle the chat box. 

```js
ChatBox.resize()
```

Resize the chat box.

# Dom events (client-side)

``mmorpg_core_lost_connection``

Sent by `MMO_Core.js` in case socket connection is lost.

``refresh_player_on_map (payload)``

Sent by `MMO_Core_Player.js` in case a player is refreshed on the map.

# Sockets emit (server-side)
```js
new_message(string)
```
```js
login_success({msg: object})
```
```js
login_error({msg: string})
```
```js
map_joined({id: string, playerData: object})
```
```js
map_exited(string)
```
```js
player_update_switch({switchId: key, value: boolean})
```
```js
refresh_players_position(string)
```
```js
refresh_player_on_map({id: string, playerData: object})
```
```js
refresh_player_data(object)
```
```js
player_moving(object)
```
```js
player_respawn({mapId: integer, x: integer, y: integer})
```

# Sockets emit (client-side)
```js
player_update_skin(object)
```
```js
refresh_players_position({id: string, playerData: object})
```
```js
refresh_player_on_map()
```
```js
player_update_busy(string)
```
```js
player_update_stats(object)
```
```js
map_joined(object)
```
```js
player_moving(object)
```
```js
player_update_switches(object)
```
```js
player_global_switch_check({switchId: key, value: boolean})
```
```js
player_dead()
```
```js
new_message(string)
```
```js
login(object)
```
