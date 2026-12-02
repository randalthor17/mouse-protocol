# VXE R1 NK hardware notes

What was verified on one VXE R1 NK (mouse firmware 1.0.12, receiver firmware
1.0.20) for the BITMOUSE driver in `src/drivers/atk/bitmouse-hid.ts`. Raw traces
are in `captures/vxe-r1-nk/`.

## Sources

- The protocol notes and the capture tool come from
  [randalthor17/hw-re-docs](https://github.com/randalthor17/hw-re-docs)
  (`atk-vxe-r1-nk/`), including `PROTOCOL.md`, `FEATURES.md` and
  `tools/capture.py`, which produced the traces here.
- Working support for this mouse was added in
  [NasirA1991/atk-control issue 10](https://github.com/NasirA1991/atk-control/issues/10).

## Identity and transport

- Cable: `373b:124c`, product string "VXE R1 NK".
- Receiver: `373b:1216`, product string "NK mouse NANO dongle" (manufacturer
  "ATK" before receiver firmware 1.0.20, "MADLIONS" after). **Other NearLink mice
  enumerate behind this id**, so the driver reads the mouse's cid,mid (`0x4a`)
  before using the R1 NK tables and refuses a receiver paired with another model.
- cid,mid is `2,8`. The same pair means a VXE R1 Pro under Compx's `0x3554`, a
  different mouse; the BITMOUSE products are scoped to `0x373b`.
- Configuration channel: usage page `0xff05`, usage `0x0001`, report `08`, the
  same frames as the ATK ZERO. The mouse is addressed on target `0` over the cable
  and target `1` through the receiver.
- Memory reads (`0x17`) use paramLen 10, cmdLen 13 on both paths. A shorter
  command length through the receiver returns only two data bytes.

## Verified

Every setting below was written, read back, restored and compared against a
snapshot of memory `0x0000-0x0071` plus the config block, on the cable and
through the receiver (`wired-writes.json`, `receiver-writes.json`).

| Setting | Command | Notes |
| --- | --- | --- |
| Report rate | `0x01` | 500 and 1000 Hz exercised; the table has 125-1000. |
| Lift-off | `0x03` | 1 or 2 mm, sent as `[unknown parameter, mm - 1]`; the unknown parameter is config byte 3 and differs by profile, so the driver sends it back unchanged. What it does is unknown: the mouse stores any value and nothing readable reacts to it. |
| Motion sync, linear correction, ripple control | `0x0d`, `0x0b`, `0x0c` | |
| Debounce | `0x16` | 1, 2, 4, 8, 15, 20 ms; 4 and 8 exercised. |
| Sensor sleep | `0x15` | 30-1800 s list; 300 and 600 exercised. |
| Sensor mode | `0x1f` | 0 basic, 4 competitive; "competitive max" is not on this model. |
| Light | `0x14` | Written and read back; the driver does not expose it yet. |
| DPI stage value and colour | `0x02` | Any whole number is stored (825, 1234, 4321 and 199 were read back as written); the firmware clamps anything above 18000 to 18000. The driver accepts 200-18000 and offers the vendor tool's 50-DPI steps. Whether the sensor runs an off-step value was not measured. |
| Current DPI stage | `0x02` | Last argument `1` makes the stage current. |
| Back-button binding | `0x05` | Keyboard key and back to default; not exposed yet. |
| Profile | `0x0a` | Profiles 0-3; each has its own settings. |

Read-only: battery (`0x07`), charging state (`0x0f`), charge time (`0xae`),
firmware versions (`0x1c`, `0x88`), receiver link status (`0x81`, `0x84`).

## Things that matter to a host

- X and Y DPI are kept separately. Slot 4 (index 3) of the test unit held x = 3150,
  y = 3200 (set earlier with atk-control), and the mouse stored and returned the two
  values independently (the write tests read and restored them as they were). A
  stage write must keep the other axis and the colour from the read; the driver
  writes one value to both axes, which is what the vendor tool does.
- The model has no long-range mode; the driver never reads or writes it.
- A profile switch changes every setting, so the driver drops its cached state
  and the next status read loads the new profile.

## Not done

Macros, button remapping, light control, pairing, factory reset and firmware
update are not wired into the driver. The last three were not exercised at all.
Only this one unit was tested.
