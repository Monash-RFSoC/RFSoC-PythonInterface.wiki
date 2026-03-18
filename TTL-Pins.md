
## TTL Crossbar inputs

| Index  | Input Side   | Output Side |
| :----: | :-----------: | :-----------: |
| 0      | `PUSH_BUTTON[0]` | `LED[0]` |
| 1      | `PUSH_BUTTON[1]`      | `LED[1]`|
| 2      | `PUSH_BUTTON[2]`      | `LED[2]`|
| 3      | `PUSH_BUTTON[3]`      | `LED[3]`|
| 4      | `SOFTWARE[0]`      | `DIGITISER_TRIGGER[0]`|
| 5      | `SOFTWARE[1]`      | `DIGITISER_TRIGGER[1] (NOT IMPLEMENTED)`|
| 6      | `SOFTWARE[2]`      | `DIGITISER_TRIGGER[2] (NOT IMPLEMENTED)`|
| 7      | `SOFTWARE[3]`      | `DIGITISER_TRIGGER[3] (NOT IMPLEMENTED)`|
| 8      | `SYZYGY_IN[0] (S16)`      | `PULSE_BLASTER_RUN`|
| 9      | `SYZYGY_IN[1] (S18)`      | `PULSE_BLASTER_TRIGGER`|
| 10     | `SYZYGY_IN[2] (S20)`      | `PULSE_BLASTER_ARESETN`|
| 11     | `SYZYGY_IN[3] (S22)`      | `PULSE_BLASTER_ISR`|
| 12     | `PULSE_BLASTER_TTL[0]`      |`NC` |
| 13     | `PULSE_BLASTER_TTL[1]`      |`NC` |
| 14     | `PULSE_BLASTER_TTL[2]`      |`SYZYGY_OUT[0] (S24)` |
| 15     | `PULSE_BLASTER_TTL[3]`      |`SYZYGY_OUT[1] (S26)` |
| 16     | `PULSE_BLASTER_TTL[4]`      |`SYZYGY_OUT[2] (S17)` |
| 17     | `PULSE_BLASTER_TTL[5]`      |`SYZYGY_OUT[3] (S19)` |
| 18     | `PULSE_BLASTER_TTL[6]`      |`SYZYGY_OUT[4] (S21)` |
| 19     | `PULSE_BLASTER_TTL[7]`      |`SYZYGY_OUT[5] (S23)` |
| 20     | `PULSE_BLASTER_TTL[8]`      |`SYZYGY_OUT[6] (S25)` |
| 21     | `PULSE_BLASTER_TTL[9]`      |`SYZYGY_OUT[7] (S27)`|
| 22     | `PULSE_BLASTER_TTL[10]`      |`NC` |
| 23     | `PULSE_BLASTER_TTL[11]`      |`NC` |
| 24     | `NC` | `NC`|
| 25     | `NC`| `NC`|
| 26     | `NC`| `NC`|
| 27     | `LOOP_BACK[0]` | `LOOP_BACK[0]` |
| 28     | `LOOP_BACK[1]` | `LOOP_BACK[1]` |
| 29     | `LOOP_BACK[2]` | `LOOP_BACK[2]` |
| 30     | `LOOP_BACK[3]` | `LOOP_BACK[3]` |