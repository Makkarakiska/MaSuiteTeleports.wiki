**Configuration files on BungeeCord side**

These files are used to configure MaSuiteTeleports.

| File contents  | Location |
| ------------- | ------------- |
| General settings | [`plugins/MaSuite/teleports/settings.yml`](https://github.com/masagameplay/MaSuiteTeleports/blob/master/src/main/resources/bungee/settings.yml) |
| Messages | [`plugins/MaSuite/teleports/messages.yml`](https://github.com/masagameplay/MaSuiteTeleports/blob/master/src/main/resources/bungee/messages.yml) |
| Buttons | [`plugins/MaSuite/teleports/buttons.yml`](https://github.com/masagameplay/MaSuiteTeleports/blob/master/src/main/resources/bungee/buttons.yml) |

# Index
### `settings.yml`
* [`keep-request-alive`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
* [`spawn-type`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
* [`enable-first-spawn`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
* [`spawn-on-join`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enable-per-warp-permission)
### `buttons.yml`
* [`enabled`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#enabled)
* [`buttons`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-BungeeCord#buttons)
***

### `keep-request-alive`
This value (in seconds) is used to timer that waits for teleportation request to expire

###### Example
```YAML
keep-request-alive: 20
```

***

### `spawn-type`
This value is used determine the spawn type (`server`, ´global´ or ´none´).
###### Example
```YAML
spawn-type: server
```

***

### `enable-first-spawn`
This value (true/false) is used to determine if player should be teleported to first spawn point when they join firs time to the network.
###### Example
```YAML
enable-first-spawn: false
```

***

### `spawn-on-join`
This value (true/false) is used to determine should the player be teleported to spawn they join.
###### Example
```YAML
spawn-on-join: false
```

***


### `buttons`
This section is used to build teleportation control buttons.
* **`enabled`** - are the buttons enabled or not
* **`buttons`** - button configuration section
    * **`accept`** - the accept button
        * **`text`** - text of the button
        * **`hover`** - text when hovering the button
    * **`deny`** - the deny button
        * **`text`** - text of the button
        * **`hover`** - text when hovering the button
###### Example
```YAML
enabled: true
buttons:
  accept:
    text: " &8[&aAccept&8]"
    hover: "&9Click to accept"
  deny:
    text: " &8[&cDeny&8]"
    hover: "&9Click to deny"
```