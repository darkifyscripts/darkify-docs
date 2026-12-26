# Installation

1. Put the `darkify_restaurantcreator` folder in `resources`.
2. Make sure your framework and all dependencies start **before** it.
3. Add this to `server.cfg`:

```cfg
ensure darkify_restaurantcreator
```

4. Tables are created on first start. `darkify_restaurantcreator.sql` is there for reference or manual import.
5. Make sure every item used in recipes, drinks and menus exists in your inventory (`ox_inventory`, or `qb-core/shared/items.lua` with qb-inventory).
6. Join the server and run `/restaurantcreator`.

### Framework detection

The framework and inventory are detected automatically. To force them, set `Config.Framework` and `Config.Inventory` in `config.lua`.

### Company money

| Framework    | Where society money goes                           |
| ------------ | -------------------------------------------------- |
| ESX          | `esx_addonaccount`                                 |
| QBCore, Qbox | `Renewed-Banking`, `qb-banking` or `qb-management` |
| ox\_core     | Group account                                      |
