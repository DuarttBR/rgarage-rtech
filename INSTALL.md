# rgarage_rtech — Installation

RT-tech speedometer / telemetry + manual gearbox system, persisted per player.
Works on **vRP / vRPeX / Creative (network & v5)**, **ESX** and **QBCore**.

---

## 1. Dependencies

- `oxmysql`
- `ox_lib`
- your framework (`vrp` / `es_extended` / `qb-core`)

Start them **before** `rgarage_rtech` in `server.cfg`.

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

## Quick start per framework

**vRP / Creative**: pick the matching `Config.Framework`, **uncomment** `@vrp/lib/utils.lua` and `'vrp'` in `dependencies`, run SQL, `ensure`.
**ESX**: `Config.Framework = "esx"`, leave `@vrp/lib/utils.lua` commented out, run SQL, add item, `ensure`.
**QBCore**: `Config.Framework = "qb"`, leave `@vrp/lib/utils.lua` commented out, run SQL, add item, `ensure`.
