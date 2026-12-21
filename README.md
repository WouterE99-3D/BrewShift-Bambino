# BrewShift

**Brew-by-weight, live shot data and a round touchscreen for the Sage / Breville Bambino.**

BrewShift is an open-source controller board that sits inside a Sage/Breville Bambino and makes an entry-level espresso machine behave like a far more expensive one. It reads the machine's own flow meter and temperature sensor, pairs with a Bluetooth scale, stops the shot at the exact weight you want, and shows everything live on your phone or on a round AMOLED screen. The machine's own mains electronics are never cut or replaced: BrewShift only talks to the low-voltage signals, and the Bambino works as stock if you unplug it.

Website: [getbrewshift.com](https://getbrewshift.com)

<p align="center">
  <img src="images/brewshift-v2-render.png" width="720" alt="BrewShift controller board, KiCad render">
</p>

**Table of Contents**
1. [Features](#features)
2. [Project Sponsor](#project-sponsor)
3. [Hardware](#hardware)
4. [The app and the screen](#the-app-and-the-screen)
5. [Add-ons](#add-ons)
6. [Status and real-world testing](#status-and-real-world-testing)
7. [Building one](#building-one)
8. [Safety](#safety)
9. [Credits and license](#credits-and-license)

## Features
- **Brew by weight with automatic stop.** Set a target yield and BrewShift ends the shot by pressing the machine's own One Cup button for you, through an optocoupler.
- **Learns the drip.** After every shot it measures how much still drips into the cup, and stops a little earlier next time, per recipe.
- **Ignores cup bumps.** Moving the cup mid-shot doesn't confuse the stop.
- **Auto tare** when the shot starts, plus manual tare from the phone or the screen.
- **Live flow rate and volume** from the Bambino's built-in flow meter.
- **Live brew temperature** from the Bambino's own NTC on the thermojet.
- **Machine state** (off, warming up, ready) shown before you brew.
- **Recipes** with dose, yield and a starting grind setting, stored on the board.
- **Phone app over WiFi** at `brewshift.local`: live shot graph, history, a dial-in coach and a guided brew (grind, dose, cup, brew, result).
- **Round touchscreen** (Waveshare ESP32-S3 1.75" AMOLED) as an optional on-machine terminal.
- **Start, stop and purge** from the phone or the screen.
- **First-start setup**: WiFi captive portal, grinder make and model, Simple or Dial-in mode.
- **Fully reversible.** Plug-in harnesses on the Bambino's existing connectors. No cut wires, no soldering on the machine.

## Project Sponsor
This project is sponsored by [PCBWay](https://www.pcbway.com)! A huge thank you to them for helping make BrewShift possible.

If you build electronics, you probably know the name. PCBWay makes circuit boards, and also offers SMT assembly, CNC machining, 3D printing, sheet metal and injection molding, so every part of a hobby project can come from one place.

The BrewShift V1 controller boards were made and assembled by PCBWay. <!-- TODO Wouter: one or two sentences in your own words about the order: quality of the boards, how the engineers checked the BOM/placement with you, photos they sent, turnaround, anything that went well. -->

Sponsors like this are what let a one-person project go from a breadboard to a real board, and from one revision to the next. Please [check them out](https://www.pcbway.com) and consider them for your next project!

<p align="center">
  <img src="images/v1-pcbway-closeup.jpg" width="360" alt="Close-up of the PCBWay-made BrewShift V1 board">
</p>

## Hardware
<!-- TODO Wouter: replace with a photo of the bare V1 board (top) and one of it fitted in the machine. -->

### Controller board (V1.0)
| Block | Part |
|---|---|
| MCU | ESP32-S3-WROOM-1 (N16R8), WiFi + Bluetooth LE |
| Power | 12 V from the Bambino's main board, fused, TVS and reverse-polarity protected; on-board 5 V and 3.3 V buck regulators |
| Shot start/stop | 4N35 optocoupler across the One Cup button |
| Flow | Pass-through of the Bambino flow meter (pulse input) |
| Temperature | Pass-through of the Bambino NTC (analog input) |
| Screen | 5-pin UART + 5 V header for the round Waveshare screen |
| Pump add-on | 6-pin JST PH header (trigger, zero-cross, relay select, 5 V, GND) |
| USB-C | Native USB for flashing and logs |
| Status | Addressable RGB LED |

### How it connects to the machine
BrewShift sits between the Bambino's own cables and its main board: the button panel cable, the flow meter cable and the NTC cable each plug into BrewShift, and BrewShift passes them on to the machine. The Bambino keeps doing all mains switching, heating and safety itself. BrewShift only reads sensors and "presses" a button.

<p align="center">
  <img src="images/v1-install-bambino.jpg" width="480" alt="Bambino opened up during V1 installation">
</p>

### V2 (in design)
V2 is a 4-layer board with the lessons from V1 built in: connectors that match the OEM cables pin for pin, a hot-water button output, a temperature-offset network for per-recipe brew temperature, a protected pump-module header and an optional pressure-sensor input.

<p align="center">
  <img src="images/brewshift-v2-top.png" width="720" alt="BrewShift V2 layout">
</p>

## The app and the screen
The phone app is served by the board itself, so there is nothing to install and no cloud account. Open `brewshift.local` on your phone and add it to your home screen.

<p align="center">
  <img src="images/app-home.png" width="240" alt="Home screen">
  <img src="images/app-result.png" width="240" alt="Shot result with dial-in advice">
</p>
<p align="center">
  <img src="images/app-brewing.png" width="720" alt="Live shot graph: weight, flow, temperature">
</p>

*Screenshots from the simulator.*

## Add-ons
- **Pump dimmer module** (in testing). A small mains module that plugs into the pump header and sits in series with the pump wire. It unlocks pre-infusion, pressure-style ramps and flow profiles using the flow meter. A fail-safe relay keeps the pump on stock behaviour when the module is unpowered.
- **More Bluetooth scales.** Today only the Timemore Dot is supported; Acaia, Felicita and Bookoo are planned.

<p align="center">
  <img src="images/pump-module-harness.png" width="720" alt="Pump module harness wiring">
</p>

## Status and real-world testing
BrewShift V1 runs daily on a Bambino (BES450, 230 V). What works today:

| Feature | Status |
|---|---|
| Brew by weight + learned drip stop | Working |
| Auto/manual tare, start/stop/purge | Working |
| Recipes, phone app, round screen | Working |
| Flow meter | Working, about 3 % off vs the scale before calibration |
| Temperature | Reading, calibration in progress |
| Pump profiling | Needs the pump module (in testing) |

Supported scale: **Timemore Dot**. Close the Timemore app before pairing, the scale allows one connection at a time.

## Building one
<!-- TODO: link the folders once they're in the repo -->
- `hardware/` KiCad project, schematic PDF, gerbers and BOM
- `firmware/` PlatformIO project for the controller (ESP32-S3) and the screen
- `docs/` wiring and installation guide

1. Order the board (gerbers and BOM in `hardware/`). PCBWay can make and assemble it from those files.
2. Flash the firmware over USB-C with PlatformIO.
3. Unplug the Bambino, open it, and plug the harnesses in between the machine's cables and its main board.
4. Power up, join the `BrewShift` WiFi network, and follow the setup page.

## Safety
An espresso machine runs on mains voltage and contains a 1500 W heater and boiling water. Always unplug the machine before opening it. BrewShift's controller board is low-voltage only, but the inside of the machine is not. Opening your machine voids its warranty. Build and use this at your own risk.

## Credits and license
- Bambino reverse engineering (schematic, board photos, datasheets): [techdregs/Breville_Bambino_Data](https://github.com/techdregs/Breville_Bambino_Data). This project would have been much harder without it.
- Boards made by [PCBWay](https://www.pcbway.com).
- Hardware: CERN-OHL-S-2.0. Firmware: MIT. <!-- TODO Wouter: confirm licenses -->

BrewShift is an independent project. It is not affiliated with or endorsed by Breville or Sage Appliances. Bambino is a trademark of its owner.
