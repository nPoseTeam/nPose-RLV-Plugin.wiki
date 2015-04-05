global options can be set via a `LINKMSG` (num:=-240) in the `DEFAULT` and/or `SET` NC

| name               | type                                                      | default | range    | example                | description                                                                                     |
| ------------------ | --------------------------------------------------------- | ------- | -------- | ---------------------- | ----------------------------------------------------------------------------------------------- |
| `RLV_captureRange` | `integer`                                                 | `10`    | `0 - 20` | `RLV_captureRange=10`  | values greater than 20 are possible but not reasonable, because the force sit is send via llSay |
| `RLV_trapTimer`    | `integer`                                                 | `0`     | `0 - ∞`  | `RLV_trapTimer=300`    | 0: No Timer, any other value will set a timer on sitting voluntary on an RLV_enabledSeat        |
| `RLV_grabTimer`    | `integer`                                                 | `0`     | `0 - ∞`  | `RLV_trapTimer=300`    | 0: No Timer, any other value will set a timer on grab to an RLV_enabledSeat                     |
| `RLV_enabledSeats` | `list of strings (seat numbers) seperated by a slash "/"` | `*`     |          | `RLV_enabledSeats=1/2` | Sitting on a RLV_enabledSeat means that the RlVBaseRestrictions are applied to you.             |
