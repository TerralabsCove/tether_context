---
status: draft
owner: Steve Lu
last_reviewed: 2026-11-28
---

# Why the arm lost its motor reports on 2.4 GHz: the traffic needs 159 % of the channel at 1 Mbit/s (2026-11-28)

Written by Steve's AI agent on 2026-11-28, from a session with Steve at the laptop. Not authoritative. Follows the
[arm session note](2026-11-28-steve-sim-planner-tags-arm-radio.md), which measured the loss, and the
[firmware note](2026-11-28-steve-firmware-monorepo-2g4.md), which moved every link to 2.4 GHz channel 11. Touches open
questions [14 and 15](../truth/open-questions.md).

**Nothing here is flashed or measured.** The cause is worked out from the firmware source and the 11-28
recordings; the fix compiles and is in review.

## Cause

The move to 2.4 GHz also took the ESP-NOW rate from 6 Mbit/s to 1 Mbit/s (`espnow_radio.h` default, the end
effector firmware's 2.4 GHz branch, and `TetherLink.h` setting no rate on 2.4 GHz) **[as built]** (tether-firmware
`main`, read from the code). At 1 Mbit/s a frame's fixed cost is large: an ESP-NOW frame is its body plus 43 bytes,
after a 192 µs preamble.

What the arm sends, and the share of the channel it needs at 1 Mbit/s, frames only **[assumed: computed from
frame sizes and rates, not measured]**:

| Frames | A second | Each | Share of the channel |
|---|---|---|---|
| Motor reports (STATE), 7 motors × 200 Hz | 1400 | 704 µs | 98.6 % |
| IMU, 3 modules × 100 Hz | 300 | 824 µs | 24.7 % |
| End-effector telemetry, 2 × 50 Hz | 100 | 816 µs | 8.2 % |
| Commands from the gateway, 46 Hz, each sent twice | 92 | 1048 µs | 9.6 % |
| Camera relay, 14 messages of 1400 bytes, acknowledged | 14 | 12.4 ms | 17.4 % |
| **All** | | | **159 %** |

- With 140-byte camera messages it is still 144 %. The same traffic on 5 GHz at 6 Mbit/s needed 25 %, which is why
  the arm lost 0.3 to 1.3 % there on 11-26.
- It fits the measurement: with the gateway silent, the 96 ms a second its commands had used came back as 149
  more motor reports a second (105 ms). The gateway's drop counters stayed at zero, so the loss is before its
  radio.
- Why the last motor of each module arrived least: a module called `esp_now_send` once per motor in one tick, in
  motor order, and a refused send was only counted. With the send queue full most of the time, the room freed each
  period went to the first motor **[assumed: from the code]**.
- Other people's Wi-Fi is not in that table. A scan from Steve's laptop on 11-28 (one scan, one place) saw 7 other
  networks on channel 11, three of them at −44 to −50 dBm, 5 on channel 6 and 1 on channel 1 **[verified: one
  scan]**. Where the arm was at the time of the 11-28 measurement relative to that scan is not recorded.

## Fix in review (stays on 2.4 GHz)

tether-firmware [PR 1](https://github.com/TerralabsCove/tether-firmware/pull/1) (`steve/radio-airtime`), with
tether_ros [PR 14](https://github.com/TerralabsCove/tether_ros/pull/14) for the laptop tools. Compiled for every
arm, gateway, end-effector and camera-link build. **Not flashed.**

- Rate back to 6 Mbit/s (802.11g) on every board, the end effectors and the camera link.
- Fewer frames: motor reports at 100 Hz per motor, IMU at 50 Hz, end-effector telemetry at 25 Hz. The bridge's
  loop runs at about 46 Hz.
- One motor report per tick, the module's motors spread over the period, and a refused send retried next tick
  with that motor first.
- The frame format, the watchdog, the slew and speed limits and `applied_seq` are unchanged.
- Computed load after: 16 % of the channel, frames only (about 36 % with an estimated gap between frames).
  Either change alone is not enough: the lower rates at 1 Mbit/s need 93 %, the old rates at 6 Mbit/s 27 %.

**Being added on 11-28, not done yet:** one frame per module carrying all its motors, commands sent once, and
rates chosen so the whole arm fits in about 40 % of the channel even at 1 Mbit/s. That covers the case that the
radios do not honour 6 Mbit/s on 2.4 GHz, which has never been tried on air. The laptop parser will turn the
module frame back into the same per-motor reports, and keep reading older boards. The channel becomes one build
setting for every board; it stays 11 unless someone decides otherwise.

## To do at the arm

1. Reflash all six boards from the one branch: gateway, 11, 12, 13, EE1, EE2. A board left on the old build keeps
   using about half the channel by itself.
2. Laptop listening, bridge stopped, one minute: every motor's reports at the new rate, gateway drop counters at
   zero.
3. Bridge running and enabled, two minutes: the arm stays enabled, no `stale`.

## Not known

- Whether the boards honour 6 Mbit/s on 2.4 GHz, and how OFDM fares against the Wi-Fi on the channel.
- Whether another channel is better where the arm runs. tethersmall's 10-11 result (channel 1 lost 10 to 34 %,
  channel 11 none) was in another place with two slaves.
- The BNO08x at a 20 ms report interval.
