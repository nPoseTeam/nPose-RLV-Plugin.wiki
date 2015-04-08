global options can be set via a `LINKMSG` (num:=-240) in the `DEFAULT` and/or `SET` NC

| name               | type                 | default | range                  | example                | description                                                                                                                    |
| ------------------ | -------------------- | ------- | ---------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `RLV_grabRange`    | `float`              | `10`    | `0 - 20`<sup>[1]</sup> | `RLV_captureRange=10`  | the range within an Avatar could be captured via menu                                                                          |
| `RLV_grabTimer`    | `integer`            | `0`     | `0 - ∞`                | `RLV_trapTimer=300`    | 0: No Timer, any other value will set a timer on grab to an RLV_enabledSeat                                                    |
| `RLV_trapRange`    | `float`              | `0`     | `0 - 20`<sup>[1]</sup> | `RLV_trapRange=2.5`    | a value grater than 0 means that an Avatar withhin the range will be trapped automaticly                                       |
| `RLV_trapTimer`    | `integer`            | `0`     | `0 - ∞`                | `RLV_trapTimer=300`    | 0: No Timer, any other value will set a timer on sitting voluntary or through the autoTrap on an RLV_enabledSeat               |
| `RLV_enabledSeats` | `list of strings`    | `*`     |                        | `RLV_enabledSeats=1/2` | seat numbers, seperated by a slash "/"<br/>Sitting on a RLV_enabledSeat means that the RlVBaseRestrictions are applied to you. |

[1]: values greater than 20 are possible but not reasonable, because the force sit is send via llSay