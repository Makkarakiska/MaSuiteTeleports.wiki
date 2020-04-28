**Configuration files on Spigot side**

These files are used to configure MaSuiteTeleports.

| File contents  | Location |
| ------------- | ------------- |
| Configuration | [`plugins/MaSuite/teleports/config.yml`](https://github.com/masagameplay/MaSuiteTeleports/blob/master/src/main/resources/bukkit/config.yml) |

# Index
### `config.yml`
* [`respawn-type`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-Spigot#respawn-type)
* [`cooldown`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-Spigot#cooldown)
* [`warmup`](https://github.com/masagameplay/MaSuiteTeleports/wiki/Configuration:-Spigot#warmup)
* [`spawn`](https://github.com/masagameplay/MaSuiteWarps/wiki/Configuration:-Spigot#spawn)
***

### `respawn-type`
This variable (`none`, `bed`, `home` or `spawn`) used to determine where player should be teleported when they die.

###### Example
```YAML
respawn-type: none
```

***

### `cooldown`
This variable is used to set cooldown length. Set this to `0` if you don't want to have cooldown.

###### Example
```YAML
cooldown: 3
```

***

### `warmup`
This variable is used to set warmup length. Set this to `0` if you don't want to have warmup.

###### Example
```YAML
warmup: 3
```

***

### `spawn`
This section is used to control spawn behavior on specific server
* **`first`** - this variable (true/false) is used to determine should player be teleported when they join the first time to the server

###### Example
```YAML
spawn:
  first: true
```