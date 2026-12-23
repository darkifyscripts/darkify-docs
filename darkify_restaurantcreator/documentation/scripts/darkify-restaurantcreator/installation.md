# Installation

1. Put the `darkify_restaurantcreator` folder in `resources`.
2. Make sure all dependencies start **before** it.
3. Add this to `server.cfg`:

```cfg
ensure darkify_restaurantcreator
```

4. Tables are created on first start. `darkify_restaurantcreator.sql` is there for reference or manual import.
5. Make sure every item used in recipes, drinks and menus exists in `ox_inventory`.
6. Join the server and run `/restaurantcreator`.
