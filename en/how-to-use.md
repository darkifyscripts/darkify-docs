# How to use

### Creating a restaurant

1. Run `/restaurantcreator` (admin only).
2. Create a new restaurant and enter the **ESX job name** (letters, numbers, `_` and `-`).
3. Fill in the tabs: general (blip, employee menu, boss menu), craft zones and recipes, drink machines, kiosks and the kiosk menu.
4. Use the position picker to set coordinates: look at the spot and press **E** to confirm or **Backspace** to cancel. You can also use your current position.
5. Save. The restaurant is live for every player immediately.

Limits per restaurant: 30 zones, 40 crafts per zone, 12 ingredients per craft, 20 drink machines, 30 kiosks, 20 trays, 10 registers and 200 menu items.

**Trays and registers:** use the *Trays* and *Registers* tabs. Each one has a name, a rotation, a position and an optional prop (untick *Spawn a prop* to use only the target). Props are created only when a player is near and removed when they leave, so they cost nothing at a distance. To position the prop, press **Place prop**: the prop appears in front of you and you move/rotate it freely. Controls: **Arrows** move, **Page Up/Down** up/down, **Q/E or mouse wheel** rotate, **R/F** tilt front/back, **Z/X** tilt sideways, **G** snap to where you look, **Shift** faster, **Ctrl** slower, **Enter** confirm, **Backspace** cancel. You can also type the rotation values by hand. Trays are real `ox_inventory` stashes, so their contents are saved by `ox_inventory`; deleting a tray empties it. Invoices are kept in memory only: they expire on their own and do not survive a restart.

> The default tray model is `prop_food_tray_01`. If you want a tray with nothing on it, type another model in the *Prop model* field (a missing model is skipped and logged on the client console).

> The script warns you (without blocking the save) if an item does not exist in `ox_inventory` or if the job does not exist in ESX.

### Playing

- **Kiosk**: use the target on the kiosk, choose products and pay with cash or bank. A 10% tax is added to the total.
- **Craft zone** (employees only): use the target, pick a recipe and wait for the progress bar. Cancelling returns nothing and consumes nothing.
- **Drink machine** (employees only): *fill* the tank with the stock item, *get* a drink (needs the required item, e.g. a cup) or *check* the stock.
- **Orders menu** (employees): use the target at the orders point to see and update active orders.
- **Boss menu** (boss grade): enable/disable products and change prices. Changes are applied live for everyone.
- **Tray** (everyone): use the target to open the tray. Staff put the order inside, the customer takes it. The tray is always in the same place and keeps its contents.
- **Cash register**: an employee uses *Create invoice* and fills in the price and the reason. The customer then uses *Pay invoice* on the register and chooses bank or cash. While an invoice is pending, employees see *Cancel invoice* instead. Each register holds one pending invoice at a time.
