# Installation

1. Put the `darkify_restaurantcreator` folder in your `resources` directory.
2. Make sure the dependencies (see Overview) start **before** this resource.
3. Add to your `server.cfg`:
   ```cfg
   ensure darkify_restaurantcreator
   ```
4. Tables are created automatically on first start. `darkify_restaurantcreator.sql` is provided only for reference or manual import.
5. Make sure every item used in recipes, drinks and menus exists in `ox_inventory`.
6. Join the server and run `/restaurantcreator`.
