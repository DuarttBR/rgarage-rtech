# Ryu Garage — RTech

An aftermarket-style digital dash on your screen, with telemetry, turbo tuning and a real manual gearbox.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7871091)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex and the CFX Portal.

---

<p align="center">
  <img src="images/cover.jpg" alt="RTech" width="900">
</p>

## What it does

The player installs the RTech in a car and gets a digital dash on screen, the kind tuners mount on the dashboard: speed, RPM, gear, boost, throttle and brake, in the layout and position they pick. From the same device they time 0-60 and 0-100 runs, find the right boost target for the car and drive with a manual gearbox. Everything is kept per plate.

## Features

### Dash & telemetry

- **4 dash layouts**: speed, RPM, gear, boost, throttle and brake
- **Movable** and resizable, with **wallpapers** and colours
- **Acceleration timers**: 0-60 and 0-100 runs timed on screen
- **Boost gauge**: a separate probe that follows the device

### The device in the car

- **A real prop on the dashboard** with the live screen on its glass, in four models, placed by the player
- **Hold a key** (comma by default) or SELECT on a gamepad to open the menu on the device itself
- Install by **item** or by **command** (`/rtechinstall`), with the progress shown on the device's own screen

### Turbo & gearbox

- **Turbo tuning**: find the right boost target for each car and keep it by plate
- **Manual gearbox**: shift with the game's keys or pick your own, with a full screen shift prompt and a beep
- **Normal, Sport and Eco** modes. Eco softens power and top speed and has its own trip screen

### Pops & bangs

- Pops on lift-off, **seen and heard by the other players** around the car

### Under the hood

- Saved **per plate**, database persistence
- Install item, permissions and notify/progress of your choice
- **10 languages**: EN, PT-BR, ES, FR, DE, IT, RU, ZH, JA, KO

<p align="center">
  <img src="images/screens.jpg" alt="RTech screens" width="900">
</p>

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql)
- **OneSync** enabled on the server
- **GTA game build 3095 or newer** (`sv_enforceGameBuild`): the manual gearbox is the game's own
- The `strAdvancedFlags` line in the `handling.meta` of the cars that will use the manual gearbox. Many add-on cars
  do not have it: `tools/add_advanced_flags.bat`, included, adds it for you
- Your framework, if any

## Frameworks

- vRP (Creative Network, Creative V5 and the other Creatives)
- VRPeX
- QBCore
- ESX

Step by step for every framework: **[INSTALL.md](INSTALL.md)**

## What is open

`config.lua`, the locales, the SQL file, every framework bridge and the whole UI ship
unencrypted and are yours to edit. Only the core logic is escrow protected.

## Support

Need help with the install? Open a ticket on our [Discord](https://discord.gg/WutjUKnpsa).
