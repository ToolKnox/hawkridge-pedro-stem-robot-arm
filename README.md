# Pedro 4-Axis STEM Robot Arm with Planetary Gears

![Assembled Pedro robot arm in yellow PLA with the Pedro board in its base](images/cover.jpg)

A small desktop robot arm made for classrooms and first robotics projects. Four continuous-rotation micro servos drive printed planetary gears at the base, shoulder and elbow, and a fourth servo works the gripper. The parts snap and slide together without tools. An ATmega32U4 board with a small OLED screen runs the arm: drive each joint with three buttons, record a motion and replay it, send commands over USB serial, or add a Bluetooth module for phone control and a radio module to link two arms. The board charges its 2-cell battery from USB.

Remix of [Pedro](https://github.com/almtzr/Pedro3DFiles) by Almoutazar Saandi, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The four print plates are in `print-files/`. Everything else the guide refers to is in `source/upstream/` of this repository: the STEP files in `source/upstream/stp/`, the board order files in `source/upstream/companion-repos/PedroBoard/gerber_files/PedroBoard_Rev3.1/`, the firmware library in `source/upstream/companion-repos/PedroFirmware/` and the STEM lessons with the step-by-step assembly pictures in `source/upstream/companion-repos/PedroSTEMLessons/`.

Pedro is a small desktop robot arm built for classrooms. Four 360 degree continuous-rotation micro servos turn printed planetary gears at the base, shoulder and elbow, and a fourth servo opens and closes the gripper. The Pedro board (an ATmega32U4, programmed like an Arduino Micro) has a 0.96 inch OLED screen, three buttons, four joint LEDs, a battery charger and sockets for an optional Bluetooth (HC-05) and radio (NRF24L01+) module. The printed parts slide and twist together; the only screws are printed ones.

### What you need

- **The Pedro board, Rev3.1.** It is a small surface-mount board, so order it assembled. The GitHub repo holds the board house files in `source/upstream/companion-repos/PedroBoard/gerber_files/PedroBoard_Rev3.1/`: `Gerber_pedro_rev3.1.zip`, `BOM.csv` and `CPL.csv` (pick-and-place). The BOM uses LCSC part numbers, so it loads directly into JLCPCB assembly; other services that assemble from Gerber + BOM + pick-and-place also work. The OLED, HC-05 and NRF24L01+ sockets, the four servo headers and the XH battery jack are in that BOM.
- The parts in the Bill of Material: four 360 degree micro servos, two 608 bearings, a 7.4 V 2-cell battery pack, the OLED screen, the optional Bluetooth and radio modules, a Pro Micro and jumper wires for the one-time bootloader step, a Micro-USB data cable and PLA filament.
- A computer with the Arduino IDE.

**Servos:** use continuous-rotation (360 degree) servos, not ordinary 180 degree ones. The firmware turns each joint for as long as you hold a button, and the planetary gears do the positioning. A 180 degree servo will only move a short way and stop.

**Battery:** the upstream kit uses a 7.4 V 2S 18650 pack (two 18650 cells side by side, about 3500 mAh) with a protection board and a white 2-pin JST XH plug. Buy a pack with a protection board, and check that its plug is a JST XH 2-pin (2.5 mm pitch) or fit one. Check the polarity against the 7.4V marking beside the board's battery jack before you plug it in; a reversed pack can destroy the board.

### 1. Burn the bootloader (new boards only)

A freshly assembled board has a factory bootloader on the ATmega32U4, so the Arduino IDE cannot program it yet. You load the Arduino bootloader once, with a Pro Micro as the programmer:

1. Open the Arduino IDE, plug in the Pro Micro and select **Arduino Pro Micro (ATmega32U4)** as the board (add SparkFun's board package if it is not listed; an Arduino Leonardo or Micro selection also works for this step).
2. Upload **File > Examples > ArduinoISP > ArduinoISP** to the Pro Micro, then unplug it.
3. Wire the Pedro board's SPI bootloader pins to the Pro Micro with six jumper wires: GND to GND, VCC to VCC, SCK to pin 15, MI to pin 14, MO to pin 16, RST to pin 10.
4. Plug the Pro Micro back into the computer. Keep the board selection, set **Tools > Programmer > Arduino as ISP** and run **Tools > Burn Bootloader**.
5. Remove the six wires, plug the Pedro board into the computer with the Micro-USB data cable and check that it appears under **Tools > Port**.

### 2. Install the firmware

1. Put the OLED screen into its 4-pin socket on the board (match the GND, VCC, SCL, SDA order printed on the module to the board).
2. In the Arduino IDE open **Tools > Manage Libraries** and install **PedroFirmware**, **U8glib** and **RF24**. The pinned copy of the firmware is also in the GitHub repo under `source/upstream/companion-repos/PedroFirmware`.
3. Select the Pedro board's port, and set **Tools > Board > Arduino AVR Boards > Arduino Micro**.
4. Open **File > Examples > PedroFirmware > Pedro**, then compile and upload.

When the upload finishes, the screen shows **MANUAL** mode. Press **A0**: each press lights the LED of the next joint. D13 is the base servo (output D5), D11 the shoulder (D6), D8 the elbow (D9) and D7 the gripper (D10). **A1** and **A2** turn the selected servo one way or the other.

### 3. Print the parts

There are four print plates, `ARM.stl`, `BASE.stl`, `GEAR.stl` and `SERVO.stl` (22 parts in total). PLA works. The upstream settings:

| File | Infill | Supports |
|---|---|---|
| BASE.stl | 40 % | touching build plate |
| ARM.stl | 40 % | touching build plate |
| SERVO.stl | 40 % | everywhere |
| GEAR.stl | 40 % | none |

Clean the support off fully, especially inside the gear housings and the servo pockets; the planetary gears must turn freely by hand. The STEP files are in the GitHub repo (`source/upstream/stp/`) if you want to change a part.

### 4. Assemble the arm

Test every joint as you go: plug its servo in, select it with A0 and press A1 and A2. A joint that does not move is much easier to fix before the next part goes on. Always plug servo cables in the colour order printed beside the D5, D6, D9 and D10 headers.

**Base**

1. Place the Pedro board in the base and push the OLED into its socket.
2. Feed the battery cable through the round opening, plug it into the battery jack, lay the pack in the base and close it.
3. Press the ON/OFF button. The screen shows MANUAL and LED D13 lights. The 25 %, 50 % and 100 % LEDs show the battery level.
4. Fit the base servo into the base and plug it into D5. Press A1, then A2: the servo turns both ways.
5. Set the base gear unit over the servo, in the orientation the upstream lesson pictures show, and push the central (sun) gear in until it seats on the servo head. Test with A1/A2.

**Shoulder**

1. Fit the shoulder support, thread the shoulder servo cable through the shoulder and seat the servo in its pocket (orientation as pictured).
2. Set the shoulder into the base. Turn it slightly left and right until it drops into mesh with the base gear. Plug the shoulder servo into D6.
3. Test: with D13 selected, A1/A2 turns the whole shoulder; select D11 with A0 and A1/A2 turns the shoulder servo.
4. Fit the shoulder gear unit and push its central gear onto the servo head. Test again with D11, then fasten the three printed screws.

**Gripper**

1. Push the gripper servo into the gripper unit, then add the plain jaw, the simple gear and the servo gear (press it lightly onto the servo head).
2. Add the toothed jaw so it meshes with both gripper gears, and slide in the rod that limits its travel.
3. Plug the servo into D10, select D7 and check that the gripper opens and closes with A1/A2. Unplug it again.

**Elbow**

1. Pass the gripper cable through the elbow unit and twist the gripper unit to lock the two together.
2. Seat the elbow servo, fit the elbow gear unit and push its central gear onto the servo head.
3. Plug the elbow servo into D9, select D8 and test with A1/A2. Unplug it again.

**Arm**

1. Press the two 608 bearings into the left forearm and insert the forearm screw.
2. Route the gripper and elbow cables through the left forearm and plug them in: the shorter cable is the gripper (D10), the longer one the elbow (D9).
3. Fit the right forearm over both gear units and fasten it with its screw.

**Final test:** select each LED in turn with A0 (D13 base, D11 shoulder, D8 elbow, D7 gripper) and check that A1/A2 moves that joint both ways.

The step-by-step photos for every action above are in the upstream STEM lessons (`source/upstream/companion-repos/PedroSTEMLessons/stem_lessons/`, Lesson 3) and the `img/wrkp-*.png` renders.

### 5. Modes

Hold **A0** for about 4 seconds to open **SELECT MODE**. Choose a mode with A1/A2 and confirm with A0:

- **MANUAL:** drive the joints with the buttons, as above.
- **RECORD / REPLAY:** record a sequence of button moves, then play it back.
- **USB SERIAL** and **UART:** send commands from a computer or another board.
- **RADIO:** needs an NRF24L01+ module on each of two Pedros. Set the board switch to **NRF**, set one robot to TRANSMITTER and the other to RECEIVER, and give both the same code (1-99). The receiver then copies every move of the transmitter.
- **BLUETOOTH:** needs the HC-05 module. Set the switch to **BT**. To name the robot, hold the **BT->AT** button while you switch Pedro on, keep it held for about 3 s, then pick a name from PEDROROBOT1 to PEDROROBOT99. Pair your phone with that name and use a Bluetooth serial terminal app (for example Serial Bluetooth Terminal on Android). Send the text `1`, `2`, `3` or `4` to select base, shoulder, elbow or gripper, `5` or `6` to turn it like A1 or A2, and `7` to stop.

The STEM lessons PDF in the repo walks through every mode with classroom activities.

### 6. Charging

Plug the Micro-USB cable into any USB charger or computer port. The CR LED shows charging and the OK LED shows a full battery. Charge the pack only in the robot or in a charger made for 2S Li-ion packs, never leave it charging unattended, and stop using a pack that is swollen or damaged.

### Troubleshooting

- **No port in the Arduino IDE:** the bootloader is missing (section 1), or the USB cable is charge-only.
- **Screen stays blank:** check the OLED pin order and that it sits fully in its socket.
- **A joint does not move:** check the servo plug orientation and which output it is on, then check that the central gear is seated on the servo head.
- **A joint clicks or skips:** the planetary gears are binding. Remove leftover support and make sure the gear unit is in the pictured orientation.
- **A servo only moves a few degrees:** it is a 180 degree servo. Pedro needs 360 degree continuous-rotation servos.
- **Radio or Bluetooth does nothing:** check the NRF/BT switch position, that both radios use the same code, and that the module is in its socket the right way round.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-pedro-stem-robot-arm/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=pedro-stem-robot-arm)
- [Bill of Material (PDF)](docs/Pedro%204-Axis%20STEM%20Robot%20Arm%20with%20Planetary%20Gears%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Pedro%204-Axis%20STEM%20Robot%20Arm%20with%20Planetary%20Gears%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 4 print plates (STL): arm, base, gears and servo housings (22 parts), unchanged from the original.
- `source/upstream/` - the original Pedro3DFiles repository at commit `856d275f2052c5a1db6b48f75df08780bedc8162`: STL and STEP files, assembly renders, README and the Apache-2.0 `LICENSE`. The animated demo GIFs are left out; they stay at the original commit.
- `source/upstream/companion-repos/` - PedroBoard at commit `4fba166302c4157156986bdc52918ee8f152851e` (Gerber, BOM and pick-and-place files), PedroFirmware at commit `56c125d1595b02adb40bd4b3b5c7d5b5c1318080` (Arduino library) and PedroSTEMLessons at commit `a46a492e1e2bb9895b31f42bcfcfffc44e0c8f05` (English lesson book; the French copy and the classroom certificates are left out). Each keeps its Apache-2.0 `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: Almoutazar Saandi, Pedro - https://github.com/almtzr/Pedro3DFiles (commit `856d275f2052c5a1db6b48f75df08780bedc8162`).

Apache License 2.0 - see `LICENSE` (the upstream licence text, also kept at `source/upstream/LICENSE`). The board, firmware and STEM lessons repositories are Apache-2.0 as well; their `LICENSE` files are kept in `source/upstream/companion-repos/`.

Changes in this repository: a new build guide (ordering the assembled board, burning the bootloader and installing the firmware first, then printing, assembly joint by joint, modes, charging and troubleshooting) and Bill of Material, and the print files collected in `print-files/`. Board, firmware, lesson and print files are unchanged.
