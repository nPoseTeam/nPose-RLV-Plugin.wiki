#LinkMessages
The Range from -8000 to -8050 is assigned to the RLV+ plugins. So don't use them in your own scripts.

| Name                    | num     | str                                            | description                                                           |
| ----------------------- | ------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| `RLV_CORE`              | `-8000` | `cmd,target,params`                            | sends a cmd to the `RLV+ Core` plugin                                   |
| `RLV_VICTIM_ADDED`      | `-8001` | `AvatarUuid[,maybe more values in the future]` | if a victim is added, the `RLV+ Core` plugin will send this message   |
| `RLV_VICTIM_REMOVED`    | `-8002` | `AvatarUuid`                                   | if a victim is removed, the `RLV+ Core` plugin will send this message |
| `RLV_RESTRICTIONS_MENU` | `-8010` | `cmd,target,params`                            | sends a cmd to the `RLV+ RestrictionsMenu` plugin                     |
| `PLUGIN_PING`           | `-8048` | `Plugin internal name`                         | sends a ping that a plugin should answer with a `PLUGIN_PONG`         |
| `PLUGIN_PONG`           | `-8049` | `Plugin internal name`                         | the reply to a `PLUGIN_PING`                                          |

# RLV_CORE

| cmd                 | target                                                                  | params |
| ------------------- | ----------------------------------------------------------------------- | --- |
| `showMenu`          | `AvatarUuid` <br/> `%AVKEY%`<sup>[1]</sup> <br/> `%VICTIM%`             | the menu name:<br/> empty or "main": The main Menu<br/> "victims": the vicitim select menu<br/> "capture": the capture menu<br/> "timer": the timer menu |
| `rlvCommand`        | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | the RLV command to be send, replace the pipe symbol ("&#124;") with an slash ("/")<br/> DO NOT USE THE FOLLOWING COMMANDS (IN ANY VARIATION):<br/> !release, @clear, @unsit<br/> Avoid to use the following commands (these commands should be used in your rlvBaseRestrictions instead):<br/> @unsit, @sittp, @tploc, @tplure, @tplm |
| `release`           | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | - |
| `unsit`             | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | - |
| `addTime`           | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | time in seconds |
| `resetTime`         | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | - |
| `setSelectedVictim` | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`<sup>[3]</sup> | - |
| `read`              | `empty`                                                                 | a NC name with the rlvBaseRestrictions<sup>[2]</sup> |

[1]: `%AVKEY%` can only be used in a `LINKMSG/SATMSG/NOTSATMSG`<br/>
[2]: defaut `rlvBaseRestrictions` are set to:<br/> `@unsit=n/@sittp=n/@tploc=n/@tplure=n/@tplm=n/@acceptpermission=add/@editobj:%MYKEY%=add` <br/>
[3]: doesn't make much sense

# RLV_RESTRICTIONS_MENU
| cmd        | receiver                    | params |
| ---------- | --------------------------- | ------ |
| `showMenu` | `AvatarUuid`<br/> `%AVKEY%` | -      |
