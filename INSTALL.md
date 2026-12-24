# rgarage_rtech — Installation

RT-tech speedometer / telemetry + manual gearbox system, persisted per player.
Works on **vRP / vRPeX / Creative (network & v5)**, **ESX** and **QBCore**.

---

## 1. Dependencies

- `oxmysql`
- `ox_lib`
- your framework (`vrp` / `es_extended` / `qb-core`)

Start them **before** `rgarage_rtech` in `server.cfg`.

The server also needs **OneSync** enabled and **GTA game build 3095 or newer**:

```cfg
set sv_enforceGameBuild 3095
```

A newer build than this one is fine: keep yours.

## 2. Import the database

Run `rgarage_rtech.sql` once. It stores telemetry / manual-gear state per player.

## 3. Add to server.cfg

```cfg
ensure oxmysql
ensure ox_lib
ensure rgarage_rtech
```

## 4. Choose your framework — `config.lua`

```lua
Config.Framework = "qb"   -- "vrp" | "vrpex" | "esx" | "qb" | "qbcore" | "creative_network" | "creative_v5" | "standalone"
```

| Value | Use for |
|---|---|
| `"vrp"` | classic vRP |
| `"vrpex"` | VRPeX |
| `"creative_network"` | Creative Network |
| `"creative_v5"` | Creative V5 |
| `"esx"` | ESX / es_extended |
| `"qb"` / `"qbcore"` | QBCore |
| `"standalone"` | no framework (no permission check) |

### vRP / vRPeX / Creative only — fxmanifest.lua

```lua
shared_scripts {
    '@vrp/lib/utils.lua',   -- vrp/vrpex/creative ONLY
    'locales.lua',
}
```

**For ESX / QB / standalone you MUST comment out / remove `@vrp/lib/utils.lua`** —
there is no `vrp` resource on those servers, so the path is invalid and the
resource fails to start. The `vrp` entry in `dependencies` is already commented out.

## 5. Command & permissions — `config.lua`

```lua
Config.Commands = {
    enabled = true,
    name    = "speedtest",   -- /speedtest
    groups  = {}             -- {} = anyone | restrict by group/job below
}
```

- **vRP / Creative**: key = group/permission name (exact case from `Groups.lua`).
- **ESX**: key matches the permission group (`getGroup()`) **or** the job name.
- **QBCore**: key matches the **job** name or the **gang** name.

### Install with no item — `/rtechinstall`

```lua
Config.InstallCommand = {
    enabled = true,
    name    = "rtechinstall",
    groups  = {}             -- {} = ANY player | restrict to your staff here, same keys as above
}
```

From the driver's seat: pick the model, place the device, confirm. The install then runs on the
device's own screen. **Add your staff group before opening the server**, or every player can install for free.

### Keys

- **Hold `,` (comma)** or SELECT on a gamepad: opens the menu, same as `/rtech`. The device writes the key on its screen.
  A quick tap keeps its old job (comma = traction control, `M` / SELECT = manual gearbox). `Config.MenuKey`.
- **Shift keys**: "RTECH: shift up / shift down" in ESC > Settings > Key Bindings > FiveM. Empty until the player picks
  them; the game's own keys keep working unless `Config.GearKeys.blockGameKeys = true`.

### Manual gearbox: what the server needs

- Game build **3095 or newer** (`sv_enforceGameBuild`). The gearbox is the game's own.
- The `strAdvancedFlags` line in the vehicle's `handling.meta`. Many add-on cars do not have it and RTECH warns the player.
  **`tools/add_advanced_flags.bat`** (Windows) adds it: put the file inside your vehicles folder and double click. It lists
  the cars without the line, asks before writing, keeps a copy of every file and adds the flag as `0`, which changes nothing
  in how the car drives. Restart the server afterwards. If the server is on Linux, run it on your PC and upload the files.

## 6. Creating the item (step by step)

The item name is set in `config.lua`:

```lua
Config.Item = {
    enabled = true,    -- false = install without consuming an item
    name    = "rtech", -- name of the item in your inventory
}
```

Using the item opens the RT-tech panel. You never touch `client.lua` /
`server.lua`.

### A) ox_inventory (works on QB and ESX)

Open `ox_inventory/data/items.lua` and paste:

```lua
['rtech'] = {
    label = 'RT-Tech Chip',
    weight = 500,
    stack = true,
    close = true,
    description = 'Open the RT-tech panel in your vehicle',
    server = { export = 'rgarage_rtech.useRtechItem' }
},
```

Done — using the item opens the panel. **Nothing else to do.**

### B) QBCore with qb-inventory (no ox_inventory)

1. Open `qb-core/shared/items.lua` and add:

```lua
rtech = { name = 'rtech', label = 'RT-Tech Chip', weight = 500, type = 'item', image = 'rtech.png', unique = false, useable = true, shouldClose = true, description = 'RT-tech chip' },
```

2. In **any of your own server files**, add:

```lua
local QBCore = exports['qb-core']:GetCoreObject()
QBCore.Functions.CreateUseableItem('rtech', function(src)
    TriggerClientEvent('rtech_speedtest:useItem', src)
end)
```

### C) ESX without ox_inventory

1. Add `rtech` to your ESX items (DB `items` table).
2. In **any of your own server files**, add:

```lua
ESX = exports['es_extended']:getSharedObject()
ESX.RegisterUsableItem('rtech', function(src)
    TriggerClientEvent('rtech_speedtest:useItem', src)
end)
```

### D) vRP / vRPeX

1. Add `rtech` to your itemlist.
2. Where your itemlist handles "use item", trigger:

```lua
TriggerClientEvent('rtech_speedtest:useItem', source)
```

## 7. Notify / Progress — `config.lua`

```lua
Config.Notify   = { enabled = true, type = "ox_lib" }
Config.Progress = { enabled = true, type = "event" }
```

---

## 8. The physical device — `config.lua`

The RTECH is also a prop inside the car, with the live screen on its glass (four models: RT450, RT550, RT600, RT700).

- When installing, the player picks the model; the panel on the screen takes the same look.
- Right after that he places it: keyboard and mouse or gamepad, the keys are shown on the screen. The place is saved per plate.
- To move it later, or to add it to a car that already had the RTECH: `DEVICE` button in the hub.
- The screen is on while the engine is running, for everyone in the car and next to it.
- `Config.Device` has the options; `enabled = false` keeps only the panel on the screen.

The two new database columns are created by the script when it starts. After updating, run `refresh`, restart the resource and
have the players reconnect once: the models are streamed files.

## Quick start per framework

**vRP / Creative**: pick the matching `Config.Framework`, **uncomment** `@vrp/lib/utils.lua` and `'vrp'` in `dependencies`, run SQL, `ensure`.
**ESX**: `Config.Framework = "esx"`, leave `@vrp/lib/utils.lua` commented out, run SQL, add item, `ensure`.
**QBCore**: `Config.Framework = "qb"`, leave `@vrp/lib/utils.lua` commented out, run SQL, add item, `ensure`.
