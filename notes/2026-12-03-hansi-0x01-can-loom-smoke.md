---
status: draft
owner: Hansi
last_reviewed: 2026-12-03
---

# Smoke during docking on 2026-12-02: the CAN loom to 0x01

## What happened

- On 2026-12-02, while testing the docking procedure, motor `0x01` came away from the main body and there was smoke. **[as built]** (team observation, no recording checked in)
- **Cause: the CAN loom.** Hansi confirmed this on 2026-12-03. The loom has been fixed. **[as built]**
- Not recorded: which wire or pin failed, which parts were damaged, and how the loom was repaired. Add them here if known.
- No session recording from 12-02 is in the repos (`tether_ros/bench_results` stops at 12-01). If the bridge recording still exists on the bench host (`rx.bin`, `events.jsonl`), it would show when `0x01` dropped and whether `0x02` and `0x07` faulted at the same time.

## Where 0x01 sits

- Board 11 drives the free end, EE_2: `0x01`, `0x02` and `0x07` on one local CAN bus, on one 6S pack. `0x01` is a DM-J4340P, and EE_2 hangs from it. Source: [11-27 calibration note](2026-11-27-steve-arm-calibration-imu-sim-controllers.md).
- When `0x01` separates from the body, its power and CAN loom carries the pull.

## Why a torn CAN loom can smoke

These are the mechanisms read from the docs. Which one happened was not determined. **[assumed]**

- **Ground lost first.** If the plug half unseats and the power ground breaks while 24 V and CAN stay connected, the motor's return current flows through the CAN wires, board 11's Waveshare transceiver and C5, and back to the pack through the buck's ground. That burns the thin CAN wire or the transceiver.
- **24 V onto CAN.** A crushed or crossed pin puts pack voltage on CANH or CANL. The old Cove README warns that CAN connectors sometimes come flipped and ports can be loose. A badly built loom has fooled us before: `0x05` went silent on CAN until its loom was swapped ([0x05 hold wiring note](2026-10-30-hansi-0x05-hold-wiring.md)).
- **Nothing limits the current.** There is no BMS (D-008) and no fuse is documented anywhere in the module power path. A short is limited only by the LiPo.

## Contributing factors

- **The 4340 mounts are weak.** The rear holes were damaged by M3 screws, then retapped to M4 with about 4 mm of thread ([stripped-threads note](2026-11-11-john-dm4340-stripped-threads.md), [rear-mount loads note](2026-11-22-john-dm4340-rear-mount-loads.md)). Docking puts bending load on them.
- **Same pattern as Cove.** On 2026-04-26 Cove's arm fell, and that left "fuses blown, CAN ports fried" ([robot.md](../truth/robot.md)).

## Before the next powered run

1. Check board 11's transceiver and that `0x02` and `0x07` still answer, if not already done after the repair.
2. Give the loom strain relief at `0x01`, so a pull lands on the mount, not on the connector.
3. Fit an inline fuse on each module pack lead.
4. Check the `0x01` mount screws before docking under power.
