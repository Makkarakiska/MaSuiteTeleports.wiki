This is a list of teleportation request commands
* Required arguments are marked with `<argument>`.
* Optional arguments are marked with `[argument]`.

***

##### `/tpa <player>` 
**Permissions:** 
* `masuiteteleports.teleport.request.to` - permission to send teleportation requests
* `masuiteteleports.cooldown.override` - permission to override cooldown
 
**Arguments:**
* `player` - player who will receive the request

**Description:** Creates a teleportation request to the player's location.

***

##### `/tpahere <player>` 
**Permissions:** 
* `masuiteteleports.teleport.request.here` - permission to send teleportation requests
* `masuiteteleports.cooldown.override` - permission to override cooldown
 
**Arguments:**
* `player` - player who will receive the request

**Description:** Creates a teleportation request to the sender's location.

***

##### `/tpaccept` 
**Permissions:** 
* `masuiteteleports.teleport.request.accept` - permission to accept teleportation requests
* `masuiteteleports.cooldown.override` - permission to override cooldown

**Description:** Accept incoming teleportation request.

***

##### `/tpdeny` 
**Permissions:** 
* `masuiteteleports.teleport.request.deny` - permission to deny teleportation requests
* `masuiteteleports.cooldown.override` - permission to override cooldown

**Description:** Denies incoming teleportation request.

***

##### `/tpalock <accept/deny/off>` 
**Permissions:** 
* `masuiteteleports.teleport.request.lock` - permission to automatically accept or deny teleportation requests
* `masuiteteleports.cooldown.override` - permission to override cooldown
 
**Arguments:**
* `accept` - automatically accept all incoming teleportation requests
* `deny` - automatically deny all incoming teleportation requests
* `off` - turn the lock off

**Description:** Teleportation lock allows automatically accept or deny incoming teleportation requests.

***