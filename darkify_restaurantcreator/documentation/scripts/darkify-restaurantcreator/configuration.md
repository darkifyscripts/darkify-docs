# Configuration

Edit `config.lua`.

| Option                         | Default                     | Description                                       |
| ------------------------------ | --------------------------- | ------------------------------------------------- |
| `Config.Locale`                | `'pt'`                      | `'pt'` or `'en'`                                  |
| `Config.Framework`             | `'auto'`                    | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'` or `'ox'` |
| `Config.Inventory`             | `'auto'`                    | `'auto'`, `'ox'` or `'qb'`                        |
| `Config.Boss.grades`           | `{ 'boss' }`                | Grades with the boss menu                         |
| `Config.Boss.maxPrice`         | `100000`                    | Highest price                                     |
| `Config.Creator.command`       | `'restaurantcreator'`       | Command name                                      |
| `Config.Creator.groups`        | `{ 'admin', 'superadmin' }` | Groups with access                                |
| `Config.Tray.slots`            | `5`                         | Tray slots                                        |
| `Config.Tray.maxWeight`        | `20000`                     | Max weight (grams)                                |
| `Config.Invoice.payTo`         | `'society'`                 | `'society'`, `'employee'` or `'none'`             |
| `Config.Invoice.maxAmount`     | `50000`                     | Highest invoice                                   |
| `Config.Invoice.expireMinutes` | `10`                        | Invoice expiry                                    |

Job bosses (`isboss` on QBCore and Qbox, top grade on ox\_core) always have the boss menu.

### Permissions

On ESX the player group is checked. On QBCore, Qbox and ox\_core access is checked through ACE permissions (e.g. `group.admin`). You can also grant it with:

```cfg
add_ace group.admin restaurantcreator allow
```
