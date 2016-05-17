global options can be set via a `LINKMSG` (num:=-240) in the `DEFAULT` and/or `SET` NC

| name                | type                 | default | range                  | version | example                | description                                                                                                                    |
| ------------------- | -------------------- | ------- | ---------------------- | ------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `RLV_grabRange`     | `float`              | `10`    | `0 - 20`<sup>[1]</sup> | `0.32` | `RLV_grabRange=10`     | the range within an Avatar could be captured via menu                                                                          |
| `RLV_grabTimer`     | `integer`            | `0`     | `0 - ∞`                | `0.32` | `RLV_grabTimer=300`    | 0: No Timer, any other value will set a timer on grab to an RLV_enabledSeat                                                    |
| `RLV_trapRange`     | `float`              | `0`     | `0 - 20`<sup>[1]</sup> | `0.32` | `RLV_trapRange=2.5`    | a value grater than 0 means that an Avatar within the range will be trapped automatically                                      |
| `RLV_trapTimer`     | `integer`            | `0`     | `0 - ∞`                | `0.32` | `RLV_trapTimer=300`    | 0: No Timer, any other value will set a timer on sitting voluntary or through the autoTrap on an RLV_enabledSeat               |
| `RLV_enabledSeats`  | `list of strings`    | `*`     |                        | `0.32` | `RLV_enabledSeats=1/2` | seat numbers, separated by a slash "/"<br/>Sitting on a RLV_enabledSeat means that the RlVBaseRestrictions are applied to you. |
| `RLV_collisionTrap` | `boolean`            | `0`     | `0, 1`                 | `0.32` | `RLV_collisionTrap=1`  | 0: Disables the collision trap, 1: enables the collision trap                                                                  |
| `RLV_cooldownTimer` | `integer`            | `60`    | `0 - ∞`                | `0.37` | `RLV_cooldownTimer=60` | 0: No Timer, any other value will enable the timer. Anyone who just stand up can only be trapped after this timer is expired.  |

[1]: values greater than 20 are possible but not reasonable, because the force sit is send via llSay