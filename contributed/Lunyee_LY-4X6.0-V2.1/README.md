# Lunyee 4040 Nova: FluidNC on the stock controller (LY-4X6.0-V2.1)

[Deutsche Fassung](README.de.md)

These two configs let you replace the stock firmware of the **Lunyee 4040 Nova**
with FluidNC. The stock controller board stays in the machine; nothing is rewired.

- `4040_Nova_XYZ_Relay.yaml`: router on the on-board relay (normal milling)
- `4040_Nova_XYZ_Laser.yaml`: laser module on the board's laser connector

Tested on one machine in December 2026 with FluidNC v4.1.1 and gSender 1.6.6.
Use at your own risk, and check every step on your own machine.

## Why replace the stock firmware

The stock firmware is a modified Grbl_ESP32 ("1.1f (20231030)"). On the tested
machine it caused these problems:

- It boots into Hold. gSender then sends no startup commands until you click Resume.
- It does not lock the machine until homing is done, even with `$22=1`.
- After a reset, a Stop or a homing cycle, the stored G54 offset is not applied.
  The work position silently becomes 0,0,0 at wherever the machine stands.
- After a hard-limit alarm and Unlock, buffered moves kept running. The tool
  plunged into the workpiece.

FluidNC with these configs fixes all four: `must_home`, persistent offsets,
soft limits on, and a clean alarm behaviour.

## Identify your board

- Machine: Lunyee 4040 Nova. The tested one has a 700 W router.
- Controller silkscreen: **LY-4X6.0-V2.1**. MCU: ESP32 (ESP32-D0WD-V3), 8 MB flash.
  USB: CH340.
- `$I` on the stock firmware shows `[VER:1.1f.20231030:]`. It also opens a WiFi
  access point called `GRBL_ESP`.

**This is not the Lunyee 3020 board** (LY-3axis-5.2, GD32 MCU). Those
grblHAL builds do not fit the 4040 Nova.

## Pin map

The limit and probe pins come from the stock firmware's boot messages. The
stepper and relay pins were read from the stock firmware binary.

| Function | Pin | Note |
|---|---|---|
| X step / dir | gpio.33 / gpio.32 | dir inverted (`:low`) |
| Y step / dir | gpio.26 / gpio.25 | |
| Z step / dir | gpio.14 / gpio.27 | dir inverted (`:low`) |
| (4th driver) A step / dir | gpio.12 / gpio.15 | not used here |
| Shared stepper disable | gpio.13 | HIGH = disabled |
| X / Y / Z limit | gpio.34 / 39 / 36 | active LOW; both switches of an axis share one input |
| Probe | gpio.35 | active LOW |
| Spindle relay | gpio.2 | on/off |
| Laser PWM | gpio.4 | 10 kHz in the stock fw |
| "Macro" button | gpio.22 | active LOW, pull-up; used as feed hold |

Mechanics taken from the stock settings: 800 steps/mm on all axes, 4000/4000/800
mm/min, 50 mm/s², travel 400 × 400 × 130 mm. Homing: Z up first, then X and Y
to their minimum. Machine position is 0,0,0 at home.

## 1. Back up the stock firmware (do this first)

The ESP32 on this board has no flash encryption and no secure boot, so the
whole flash can be read back. Install a current esptool (`pip install esptool`).
The Ubuntu package esptool 4.7 has a broken stub, so don't use that.

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 read-flash 0 0x800000 stock_8MB.bin
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 read-flash 0 0x800000 stock_8MB_2.bin
sha256sum stock_8MB*.bin
```

Read it twice and compare. Only a few bytes in the NVS area (around 0xB000)
may differ, because the board writes there at every boot. Keep this file.

## 2. Flash FluidNC

Use the FluidNC release bundle (`fluidnc-vX.Y.Z-posix.zip` or `-win64.zip`) and
run `install-wifi.sh` or `install-wifi.bat`. The manual equivalent is:

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 230400 --before default-reset --after hard-reset \
  write-flash -z --flash-mode dio --flash-freq 80m --flash-size detect \
  0x1000 wifi/bootloader.bin 0xe000 common/boot_app0.bin \
  0x10000 wifi/firmware.bin 0x8000 wifi/partitions.bin
```

## 3. Upload the configs

Upload one or both YAML files to the controller. You can use FluidTerm
(Ctrl-U, XMODEM) or the FluidNC WebUI. Then select one:

```
$Config/Filename=4040_Nova_XYZ_Relay.yaml
$Bye
```

To switch between router and laser, change the filename and send `$Bye` again.
Two gSender macros with those two lines work well for this.

## 4. Check it before cutting

1. The boot log must show no `ERR`. Status must be `Alarm` (waiting for homing).
2. Press each limit switch and the probe. Send `?` each time: `Pn:` must show
   X, Y, Z or P only while the input is pressed.
3. Run the first `$H` with a hand on the E-stop. Z must go up, then X left and
   Y to the front. Each axis touches its switch twice.
4. Jog +10 mm on X and Y and −10 mm on Z. Check the direction and the distance.
5. Send `M3 S1000`: the router must start (relay clicks). `M5` stops it.

## Notes

- **WiFi:** The `esp32-wifi` build starts an open access point. Turn it off with
  `$WiFi/Mode=Off`. To join your home network, use `$Sta/SSID=…`,
  `$Sta/Password=…`, `$Hostname=…` and `$WiFi/Mode=STA`. FluidNC has no login,
  so keep the machine off untrusted networks.
- **Serial reset:** Opening the USB port resets the ESP32, so the machine must
  home again. A telnet connection (port 23) does not reset it.
- **gSender:** Connect with firmware type "Grbl". gSender lists only `ttyUSBx`.
  If you set the saved port to a udev alias (for example `/dev/cnc4040`) and
  turn on "Reconnect automatically", it connects to that path on start.
- **Probe:** Polarity was checked by touching it. Check yours before the first
  probing move.

## Going back to the stock firmware

```
esptool --chip esp32 -p /dev/ttyUSB0 -b 460800 write-flash 0 stock_8MB.bin
```

## Credits

- [dragonudr750](https://github.com/dragonudr750/Lunyee-4040-Nova-Advanced-CNC-Control)
  first reported that this board can run FluidNC.
- The pin map and configs above were worked out independently.
