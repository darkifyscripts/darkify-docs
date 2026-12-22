# Changelog

**1.1.1**
- Live prop placement mode for trays and registers (move and rotate freely, full X/Y/Z rotation saved).
- Fixed a client error when the new client files were missing from the manifest (now shows a clear console message).

**1.1.0**
- New: serving trays (5-slot `ox_inventory` stash at a fixed spot, with or without a prop).
- New: invoices at a cash register (create with price + reason, pay with bank/cash, cancel by staff).
- New *Trays* and *Registers* tabs in `/restaurantcreator`.
- Props are streamed by distance (created only when a player is near).

**1.0.0**
- Drink machine stock is loaded in a single query per restaurant and saved in a transaction.
- Order numbers are unique and sequential; finished and stale orders are cleaned up automatically.
- Added order cooldown and distance-to-kiosk validation.
- Targets are split into static and job-dependent, with a debounced rebuild (no duplicated zones).
- Removed one server callback per player on every creator save.
- Orders list is sorted; caches for locale sections, item labels and props.
- Changing an order status now reopens the orders list only for the employee who changed it.
