# Configuration

| Option | Default | Description |
| --- | --- | --- |
| `Config.Locale` | `'pt'` | Language: `'pt'` or `'en'`. |
| `Config.Framework` | `'esx'` | Only `'esx'` for now. |
| `Config.Boss.grades` | `{ 'boss' }` | ESX `grade_name` values allowed to use the boss menu. |
| `Config.Boss.maxDistance` | `6.0` | Max distance to the boss menu (checked on the server). |
| `Config.Boss.maxPrice` | `100000` | Highest price a boss can set. |
| `Config.Creator.command` | `'restaurantcreator'` | In-game command name. |
| `Config.Creator.groups` | `{ 'admin', 'superadmin' }` | ESX groups allowed to open the creator. |
| `Config.Creator.acePermission` | `'restaurantcreator'` | Optional ACE permission. |
| `Config.Tray.slots` | `5` | Slots of the tray inventory. |
| `Config.Tray.maxWeight` | `20000` | Max weight (grams) of the tray inventory. |
| `Config.Tray.model` | `'prop_food_tray_01'` | Default tray prop (editable per tray in the creator). |
| `Config.Invoice.payTo` | `'society'` | Who receives the money: `'society'` (`esx_addonaccount` account `society_<job>`), `'employee'` (bank of whoever issued it) or `'none'`. |
| `Config.Invoice.maxAmount` | `50000` | Highest amount of an invoice. |
| `Config.Invoice.expireMinutes` | `10` | Unpaid invoices are cancelled automatically after this time. |
| `Config.Invoice.maxDistance` | `3.5` | Max distance to the register (checked on the server). |
| `Config.Invoice.model` | `'prop_till_01'` | Default register prop (editable per register in the creator). |

### Permissions

Besides the ESX groups, you can grant access with ACE:

```cfg
add_ace group.admin restaurantcreator allow
```
