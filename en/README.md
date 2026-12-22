# Overview

![Darkify Restaurant Creator](../assets/banner.svg)

Restaurant script with crafting, kiosk ordering (modern NUI), drink machines, employee order management and a boss menu. Restaurants are **not configured in files**: you create and edit them in-game with `/restaurantcreator` and they are saved in the database.

## Features

**In-game Restaurant Creator** (`/restaurantcreator`): create, edit and delete restaurants without touching any file. Changes sync to all players in real time.
- **Craft zones** with three types: `grelha` (grill, with fire effect), `fritadeira` (fryer) and `montar` (assemble). Each recipe takes several ingredients and gives one item.
- **Drink machines**: refill the tank, get a drink and check the stock. Stock is persistent and survives restarts.
- **Order kiosks** (NUI): customers browse the menu by category, build a cart and pay with cash or bank.
- **Employee orders menu**: staff see active orders and move them through `new → preparing → delivery → done`. The customer is notified at each step.
- **Boss menu**: bosses enable/disable products and change prices.
- **Serving trays**: a fixed spot (with or without a prop) where staff "deliver" the food. The target opens a small shared inventory with 5 slots.
- **Invoices / cash register**: staff issue an invoice (price + reason) at a register, the customer pays it there with cash or bank, and any employee can cancel it.
- **Blips** per restaurant (sprite, colour, scale and label).
- **Multi-language**: Portuguese (Portugal) and English included.
- **Server-side validation**: the client is never trusted (prices, quantities, distances, minimum craft time, order cooldown).

## Requirements

[es_extended](https://github.com/esx-framework/esx_core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_target](https://github.com/overextended/ox_target)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- [oxmysql](https://github.com/overextended/oxmysql)

> Only ESX is supported for now. Other frameworks may come in future updates.

## Support

[Discord](https://discord.gg/Ny85BNqnYN) · [Tebex](https://darkify-scripts.tebex.store/) · [Video](https://youtu.be/u4vDhV82hLk)
