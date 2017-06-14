#LinkMessages
The Range from -8000 to -8050 is assigned to the RLV+ plugins. So don't use them in your own scripts.

## used by `RLV+ Menu` or `RLV+ Core`
| Name                        | num     | str                                               | id              | description                                                                             |
| --------------------------- | ------- | ------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------- |
| `OPTIONS`                   | `-240`  | [[global options]]                                | -               |                                      |
| `DOMENU`                    | `-800`  | `nPose Path`                                      | `AvatarUuid`    | dialog control back to npose             |
| `USER_PERMISSION_UPDATE`    | `-806`  | `"victim","list",AvatarUUIDs                      | -               | used to propagate the `victim` Permission to nPoseMenu |
| `DIALOG`                    | `-900`  | `a long list of params`                           | `dialodId`      | tell nPose to show an dialog                |
| `DIALOG_RESPONSE`           | `-901`  | `a long list of params`                           | `dialodId`      | |
| `RLV_MENU_COMMAND`          | `-8000` | `cmd,target,params`                               | -               | sends a cmd to the `RLV+ Core` plugin                                 |
| `RLV_CORE_COMMAND`          | `-8010` | `cmd,target,params`                               | -               | sends a cmd to the `RLV+ Menu` plugin                     |
| `RLV_CHANGE_SELECTED_VICTIM`| `-8012` | `AvatarUuid`                                      | -               | can be used to change the selected victim. The new victim has to be in the victims list |
| `RLV_VICTIMS_LIST_UPDATE`   | `-8013` | `AvatarUuid, Timer, RelayStatus, ....`            | -               | a CSV List of the current victims, updated by `RLV+ Core`             |
| `NC_READER_REQUEST`         | `224`   | please have a look at the NC Reader script        |                 |                                      |
| `NC_READER_RESPONSE`        | `225`   | please have a look at the NC Reader script        | -               |                                      |
| `MEM_USAGE`                 | `34334` | ``                                                | -               | |
| `SEAT_UPDATE`               | `35353` | `a long list of params`                           | -               | |



# RLV_MENU_COMMAND

| cmd        | target                      | params                                | example                                     |
| ---------- | --------------------------- | ------------------------------------- | ------------------------------------------- |
| `showMenu` | `AvatarUuid`<br/> `%AVKEY%` | `%CARDNAME%(or basePath)[,localPath]` | `LINKMSG -8000|showMenu,%AVKEY%,%CARDNAME%` |

# RLV_CORE_COMMAND

Usually there is no need to use any of this commands.

| cmd                 | target                                                                  | version | params |
| ------------------- | ----------------------------------------------------------------------- | ------- |--- |
| `rlvCommand`        | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | 0.32 | the RLV command to be send, replace the pipe symbol ("&#124;") with an slash ("/")<br/> DO NOT USE THE FOLLOWING COMMANDS (IN ANY VARIATION):<br/> `!release, @clear, @unsit`<br/> Avoid using the following commands (these commands should be used in your rlvBaseRestrictions instead):<br/> `@unsit, @sittp, @tploc, @tplure, @tplm` |
| `release`           | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | 0.32 | - |
| `unsit`             | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | 0.32 | - |
| `setTimer`          | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`               | 0.32 | unixTimestamp, 0:disables the timer |
| `grab`              | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`<sup>[3]</sup> | 0.32 | |
| `trap`              | `AvatarUuid`<br/> `%AVKEY%`<sup>[1]</sup><br/> `%VICTIM%`<sup>[3]</sup> | 0.37 | |
| `read`              | `empty`                                                                 | 0.32 | a NC name with the rlvBaseRestrictions<sup>[2]</sup> |

[1]: `%AVKEY%` can only be used in a `LINKMSG/SATMSG/NOTSATMSG`<br/>
[2]: default `rlvBaseRestrictions` are set to:<br/> `@unsit=n/@sittp=n/@tploc=n/@tplure=n/@tplm=n/@acceptpermission=add/@editobj:%MYKEY%=add` <br/>
[3]: doesn't make much sense
