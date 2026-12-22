# BrewShift V1.0

**Brew-by-weight, app control and recipes for the Sage / Breville Bambino.**

BrewShift is an open-source controller board that sits inside a Sage/Breville Bambino and makes an entry-level espresso machine behave like a far more expensive one. It pairs with a Bluetooth scale, stops the shot at the exact weight you want, and lets you run the machine and your recipes from your phone or an optional round touchscreen. The machine's own mains electronics are never cut or replaced: BrewShift only talks to the low-voltage signals, and the Bambino works as stock when you unplug it.

Website and kit sign-up: [getbrewshift.com](https://getbrewshift.com)

<p align="center">
  <img src="images/brewshift-v1-countertop.jpg" width="760" alt="The BrewShift V1.0 controller board">
</p>

**Table of Contents**
1. [What V1.0 does](#what-v10-does)
2. [Project Sponsor](#project-sponsor)
3. [Hardware](#hardware)
4. [The app](#the-app)
5. [Kits](#kits)
6. [Safety](#safety)
7. [Coming next: V2.0](#coming-next-v20)
8. [Credits and license](#credits-and-license)

## What V1.0 does
- **Brew by weight with automatic stop.** Set a target yield and BrewShift ends the shot for you, by pressing the machine's own One Cup button through an optocoupler.
- **Learns the drip.** After every shot it measures how much still drips into the cup and stops a little earlier next time, per recipe.
- **Ignores cup bumps.** Moving the cup mid-shot doesn't confuse the stop.
- **Auto tare** when the shot starts, plus manual tare from the phone or the screen.
- **App control.** Start, stop and purge from your phone, with a live shot graph and shot history.
- **Recipes.** Dose, yield and a starting grind setting per recipe, stored on the board.
- **Long shots.** Go past the Bambino's own shot length and brew to any weight.
- **Guided brew and dial-in coach.** Grind, dose, cup, brew, then a result with advice for your next shot.
- **Round touchscreen** (optional): a Waveshare 1.75" AMOLED as an on-machine terminal.
- **Flow and temperature readouts.** V1.0 reads the Bambino's own flow meter and temperature sensor and shows them live. These are early readings and are not calibrated yet.
- **In the works: filter-style coffee shots.**
- **Fully reversible.** Plug-in harnesses on the Bambino's existing connectors. No cut wires and no soldering on the machine.

## Project Sponsor
<p align="center">
  <a href="https://www.pcbway.com"><img src="images/pcbway-logo.png" width="320" alt="PCBWay"></a>
</p>

**BrewShift V1.0 is sponsored by [PCBWay](https://www.pcbway.com)!** A huge thank you to them for making this version possible.

If you build electronics, you probably know the name. PCBWay makes circuit boards, and also offers SMT assembly, CNC machining, 3D printing, sheet metal and injection molding, so every part of a hobby project can come from one place.

The BrewShift V1.0 controller boards were made and assembled by PCBWay. <!-- TODO Wouter: one or two sentences in your own words about the order: board quality, how their engineers checked the BOM and placement with you, photos they sent, turnaround. -->

<p align="center">
  <img src="images/brewshift-v1-hero.jpg" width="640" alt="BrewShift V1.0, top view">
</p>

Sponsors like this are what let a one-person project go from a breadboard to a real board. Please [check them out](https://www.pcbway.com) and consider them for your next project!

## Hardware
<!-- TODO: photo of the board fitted in the machine -->

### Controller board V1.0
| Block | Part |
|---|---|
| MCU | ESP32-S3-WROOM-1 (N16R8), WiFi + Bluetooth LE |
| Power | 12 V from the Bambino's own main board, fused, TVS and reverse-polarity protected; on-board 5 V and 3.3 V regulators |
| Shot start/stop | 4N35 optocoupler across the One Cup button |
| Flow | Pass-through of the Bambino flow meter |
| Temperature | Pass-through of the Bambino NTC |
| Screen | UART + power header for the round Waveshare screen |
| Expansion | 6-pin header reserved for a future pump module |
| USB-C | Native USB for flashing and logs |
| Status | RGB LED |

### How it connects to the machine
BrewShift sits between the Bambino's own cables and its main board: the button panel cable, the flow meter cable and the NTC cable each plug into BrewShift, and BrewShift passes them on. The Bambino keeps doing all mains switching, heating and safety itself. BrewShift only reads sensors and "presses" a button.

### Supported scales
BrewShift talks to your scale over Bluetooth. New scales are a firmware update, so every scale below that is "coming" will also work on V1.0 boards.

| Scale | Status | Notes |
|---|---|---|
| Timemore Dot | ✅ Supported | Close the Timemore app before pairing: the scale allows one connection at a time. |
| Other Timemore Bluetooth scales (Black Mirror Basic 2, Nano) | 🧪 Likely next | Probably the same protocol as the Dot. Not tested yet. |
| Acaia Lunar, Pearl S | 🔜 Coming next | Bluetooth protocol is already known from open-source projects. |
| Felicita Arc | 🔜 Coming next | Bluetooth protocol is already known from open-source projects. |
| Bookoo Themis Mini / Ultra | 🔜 Coming next | Bluetooth protocol is already known from open-source projects. |
| Decent Scale | 🔜 Coming next | Decent publishes its [Bluetooth API](https://decentespresso.com/decentscale_api). |
| Varia AKU, Eureka Precisa, Hiroia Jimmy | 💭 Wish list | Popular scales we'd like to support. Their protocols still need work. |

Using a scale that isn't listed? Open an issue and tell us which one.

## The app
The phone app is served by the board itself, so there is nothing to install and no cloud account. Join the board's WiFi once, then open `brewshift.local` on your phone and add it to your home screen.

<p align="center">
  <img src="images/app-ipad-iphone-1.jpg" width="760" alt="BrewShift app on an iPad Air during a live shot, and the home screen on an iPhone 17 Pro">
</p>
<p align="center">
  <img src="images/app-ipad-iphone-2.jpg" width="760" alt="Shot result with dial-in advice on an iPad Air, and a live shot on an iPhone 17 Pro in landscape">
</p>

*Real app and screen UI with simulated shot data, shown on an iPad Air 11", an iPhone 17 Pro and the 1.75" round AMOLED touchscreen.*

## Kits
**BrewShift V1.0 kits are coming soon.** Sign up at [getbrewshift.com](https://getbrewshift.com) to hear first when they're available.

Until then, everything you need to build your own is in this repository.
<!-- TODO: link hardware/ (gerbers, BOM, schematic PDF) and firmware/ once they're added -->

## Safety
**Read this before you open your machine.**

- **The inside of an espresso machine is dangerous.** The Bambino runs on mains voltage (230 V or 120 V) and has a 1500 W heater, boiling water and pressurised steam. Mains voltage can kill.
- **Always unplug the machine from the wall** before you open it, and let it cool down. Switching it off is not enough.
- **BrewShift itself is low-voltage.** The board runs on 12 V from the machine and never touches mains. You do work right next to mains parts when you fit it.
- **Don't change anything on the mains side** of the machine. BrewShift doesn't need it.
- **Close the machine completely** before you plug it back in, with every cover and screw in place. Never run it open.
- **Route the cables away** from the heater, the steam path and sharp edges, and check that nothing gets pinched when you close the case.
- **Never leave a modified machine running unattended** while you're still testing it.
- **Opening your machine voids its warranty.** BrewShift is an independent hobby project. You build, fit and use it at your own risk.

If you're not comfortable working inside a mains appliance, wait for the kits or ask someone qualified to help.

## Coming next: V2.0
V2.0 is a separate, new hardware revision. It is still in design and is **not** part of the V1.0 release or the sponsorship above.

Planned improvements:
- Connectors that match the Bambino's own cables pin for pin, so everything plugs straight in
- A hot-water button output, for purges through the steam wand
- Per-recipe brew temperature, through a temperature-offset network on the NTC line
- A protected, keyed pump-module header that detects the module
- A better flow input and an optional pressure-sensor input
- A 4-layer board with a cleaner layout

Planned add-on modules:
- **Pump dimmer module**: pre-infusion, pressure-style ramps and flow profiles, with a fail-safe relay that falls back to stock behaviour
- **Estimated pressure** in the app, based on pump power and flow

Follow along at [getbrewshift.com](https://getbrewshift.com).

## Credits and license
- Bambino reverse engineering (schematic, board photos, datasheets): [techdregs/Breville_Bambino_Data](https://github.com/techdregs/Breville_Bambino_Data). This project would have been much harder without it.
- V1.0 boards made by [PCBWay](https://www.pcbway.com).
- License: <!-- TODO Wouter: pick licenses, e.g. CERN-OHL-S-2.0 for the hardware and MIT for the firmware -->

BrewShift is an independent project. It is not affiliated with or endorsed by Breville or Sage Appliances. Bambino is a trademark of its owner.
