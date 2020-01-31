This is a list of force teleportation commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/tp <player> [other player]` 
**Permissions:** 
* `masuiteteleports.teleport.force.player` - permission to teleport to other players
 
**Arguments:**
* `player` - The sender will be teleported to this player.
* `other player` - If this parameter is given `player` will be teleported to `other player`.

**Description:** Teleports to the given player. If `other player` is given, `player` will be teleported to `other player`.

***

##### `/tp [world] <x> <y> <z>` 
**Permissions:** 
* `masuiteteleports.teleport.force.coordinates` - permission to teleport to coordinates
 
**Arguments:**
* `world` - If world is specified the player will be teleported to this world
* `x, y, z` - The player will be teleported into these coordinates.

**Description:** Teleports the player to the given location

***

##### `/tp <player> <world> <x> <y> <z>` 
**Permissions:** 
* `masuiteteleports.teleport.force.coordinates` - permission to teleport to coordinates
 
**Arguments:**
* `player` - The `player` who will get teleported
* `world` - The `player` will be teleported to this world
* `x, y, z` - The `player` will be teleported into these coordinates.

**Description:** Teleports the `player` to the given location

***

##### `/tphere <player>` 
**Permissions:** 
* `masuiteteleports.teleport.force.here` - permission to force teleport target player to sender location

**Arguments:**
* `player` - The `player` who will get teleported

**Description:** Teleports `player` to sender's location.

***

##### `/tpall [player]` 
**Permissions:** 
* `masuiteteleports.teleport.force.all` - permission to force teleport all of the player's to target's location

**Arguments:**
* `player` - If this is argument is given, all of the players will be teleported to this player.

**Description:** Teleports all players to sender location. If `player` is specified, all of the players will be teleported to the `player`'s location.

***

##### `/tptoggle` 
**Permissions:** 
* `masuiteteleports.teleport.force.toggle` - permission to enable or disable force teleportation

**Description:** Allows player to enable or disable force teleportations.

***


