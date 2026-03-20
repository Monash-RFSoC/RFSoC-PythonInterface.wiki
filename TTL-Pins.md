
## TTL Crossbar inputs

| Index  | Input Side   | Output Side |
| :----: | :-----------: | :-----------: |
| 0      | `KEY[0]` | `LED[0]` |
| 1      | `KEY[1]`      | `LED[1]`|
| 2      | `KEY[2]`      | `LED[2]`|
| 3      | `KEY[3]`      | `LED[3]`|
| 4      | `SOFTWARE[0]`      | `DIGITIZER_TRIGGER[0]`|
| 5      | `SOFTWARE[1]`      | `DIGITIZER_TRIGGER[1] (NOT IMPLEMENTED)`|
| 6      | `SOFTWARE[2]`      | `DIGITIZER_TRIGGER[2] (NOT IMPLEMENTED)`|
| 7      | `SOFTWARE[3]`      | `DIGITIZER_TRIGGER[3] (NOT IMPLEMENTED)`|
| 8      | `SYZYGY_IN[0] (S16)`      | `PB_RUN`|
| 9      | `SYZYGY_IN[1] (S18)`      | `PB_TRIGGER`|
| 10     | `SYZYGY_IN[2] (S20)`      | `PB_ARESETN`|
| 11     | `SYZYGY_IN[3] (S22)`      | `PB_ISR`|
| 12     | `PB_FLAG[0]`      |`NC` |
| 13     | `PB_FLAG[1]`      |`NC` |
| 14     | `PB_FLAG[2]`      |`SYZYGY_OUT[0] (S24)` |
| 15     | `PB_FLAG[3]`      |`SYZYGY_OUT[1] (S26)` |
| 16     | `PB_FLAG[4]`      |`SYZYGY_OUT[2] (S17)` |
| 17     | `PB_FLAG[5]`      |`SYZYGY_OUT[3] (S19)` |
| 18     | `PB_FLAG[6]`      |`SYZYGY_OUT[4] (S21)` |
| 19     | `PB_FLAG[7]`      |`SYZYGY_OUT[5] (S23)` |
| 20     | `PB_FLAG[8]`      |`SYZYGY_OUT[6] (S25)` |
| 21     | `PB_FLAG[9]`      |`SYZYGY_OUT[7] (S27)`|
| 22     | `PB_FLAG[10]`      |`NC` |
| 23     | `PB_FLAG[11]`      |`NC` |
| 24     | `NC` | `NC`|
| 25     | `NC`| `NC`|
| 26     | `NC`| `NC`|
| 27     | `LOOPBACK[0]` | `LOOPBACK[0]` |
| 28     | `LOOPBACK[1]` | `LOOPBACK[1]` |
| 29     | `LOOPBACK[2]` | `LOOPBACK[2]` |
| 30     | `LOOPBACK[3]` | `LOOPBACK[3]` |