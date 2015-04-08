#LinkMessages
The Range from -8000 to -8050 is assigned to the RLV+ plugins. So don't use them in your own scripts.

## sending by `RLV+ Menu` or `RLV+ Core`
| Name                    | num     | str                                            | id              | description                                                           |
| ----------------------- | ------- | ---------------------------------------------- | --------------- | --------------------------------------------------------------------- |
| `CHANGE_SELECTED_VICTIM`| `-237`  | `AvatarUuid`                                   | -               | is send by `RLV+ Menu` if the selected victim changes                 |
| `UPDATE_VICTIMS_LIST`   | `-238`  | `AvatarUuid, AvatarUuid, AvatarUuid, ...`      | -               | a CSV List of the current victims, updated by `RLV+ Core`             |
| `DOMENU`                | `-800`  | `nPose Path`                                   | `AvatarUuid`    | dialog control back to npose             |
| `DIALOG`                | `-900`  | `a long list of params`                        | `dialodId`      | tell nPose to show an dialog                |
| `RLV_MENU_COMMAND`      | `-8000` | `cmd,target,params`                            | -               | sends a cmd to the `RLV+ Core` plugin                                 |
| `RLV_CORE_COMMAND`      | `-8010` | `cmd,target,params`                            | -               | sends a cmd to the `RLV+ Menu` plugin                     |
| `RLV_VICTIM_ADDED`      | `-8011` | `AvatarUuid[,maybe more values in the future]` | -               | if a victim is added, the `RLV+ Core` plugin will send this message   |
| `RLV_VICTIM_REMOVED`    | `-8012` | `AvatarUuid`                                   | -               | if a victim is removed, the `RLV+ Core` plugin will send this message |

## listened by `RLV+ Menu` or `RLV+ Core`
| Name                    | num     | str                                            | id              | description                                                           |
| ----------------------- | ------- | ---------------------------------------------- | --------------- | --------------------------------------------------------------------- |
| `CHANGE_SELECTED_VICTIM`| `-237`  | `AvatarUuid`                                   | -               | select a new victim                 |
| `OPTIONS`               | `-240`  | ``                                             | -               | |
| `DIALOG_RESPONSE`       | `-901`  | ``                                             | `dialodId`      | |
| `MEM_USAGE`             | `34334` | ``                                             | -               | |
| `SEAT_UPDATE`           | `35353` | ``                                             | - | |


# RLV_MENU_COMMAND

| cmd        | receiver                    | params |
| ---------- | --------------------------- | ------ |
| `showMenu` | `AvatarUuid`<br/> `%AVKEY%` | -      |

# RLV_CORE_COMMAND

Usually there is no need to use any of this commands.

| cmd                 | target                                                                  | params |
| ------------------- | ----------------------------------------------------------------------- | --- |
| `rlvCommand`        | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | the RLV command to be send, replace the pipe symbol ("&#124;") with an slash ("/")<br/> DO NOT USE THE FOLLOWING COMMANDS (IN ANY VARIATION):<br/> !release, @clear, @unsit<br/> Avoid to use the following commands (these commands should be used in your rlvBaseRestrictions instead):<br/> @unsit, @sittp, @tploc, @tplure, @tplm |
| `release`           | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | - |
| `unsit`             | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | - |
| `setTimer`          | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | unixTimestamp, 0:disables the timer |
| `grab`              | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`<sup>[3]</sup> | |
| `read`              | `empty`                                                                 | a NC name with the rlvBaseRestrictions<sup>[2]</sup> |

[1]: `%AVKEY%` can only be used in a `LINKMSG/SATMSG/NOTSATMSG`<br/>
[2]: defaut `rlvBaseRestrictions` are set to:<br/> `@unsit=n/@sittp=n/@tploc=n/@tplure=n/@tplm=n/@acceptpermission=add/@editobj:%MYKEY%=add` <br/>
[3]: doesn't make much sense
