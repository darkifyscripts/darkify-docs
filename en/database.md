# Database & languages

## Database

| Table | Purpose |
| --- | --- |
| `darkify_restaurant_creator` | Restaurants created in-game (JSON). |
| `darkify_restaurant_machine_stock` | Persistent stock of each drink machine. |
| `darkify_restaurant_boss_items` | Only the changes made by the boss (price / availability). |

## Adding a language

1. Copy `locales/en.lua` to `locales/<code>.lua`.
2. Translate it.
3. Set `Config.Locale = '<code>'`.

Missing keys fall back to English.
