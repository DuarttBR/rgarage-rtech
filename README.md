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

### Turbo & gearbox

- **Turbo tuning**: find the right boost target for each car and keep it by plate
- **Manual gearbox**: paddle or manual shifting, with a shift prompt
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

- `ox_lib`
- `oxmysql`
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
