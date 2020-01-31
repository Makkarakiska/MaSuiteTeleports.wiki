This is a list of spawn commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***
### Spawn commands

##### `/spawn [player]` 
**Permissions:** 
* `masuiteteleports.spawn.teleport` - permission to teleport to spawn
* `masuiteteleports.spawn.other` - permission to teleport other players to spawn
* `masuiteteleports.cooldown.override` - permission to override cooldown
 
**Arguments:**
* `player` optional parameter to teleport given player to spawn 
    * **Requires** ``masuiteteleports.spawn.other`` permission

**Description:** Teleports to the default spawn. If player is given, the player will be teleported to the default spawn.

***

##### `/setspawn <default/first>` 
**Permissions:** 
* `masuiteteleports.spawn.set` - permission to set a spawn
 
**Arguments:**
* `default` - to create or update the default spawn point
* `first` - to create or update the first time spawn point

**Description:** Creates a spawn point or updates an existing one with given type. The type is `default` for default spawn points and `first` for people who are joining for the first time.

***

##### `/delspawn <default/first>` 
**Permissions:** 
* `masuiteteleports.spawn.delete` - permission to delete the spawn
 
**Arguments:**
* `default` - to delete the default spawn point
* `first` - delete the first time spawn point

**Description:** Deletes existing spawn point with given type. The type is `default` for default spawn points and `first` for people who are joining for the first time.

***


