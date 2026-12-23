# Configuration

Edit `config.lua`.

| Option                         | Default                     | Description                           |
| ------------------------------ | --------------------------- | ------------------------------------- |
| `Config.Locale`                | `'pt'`                      | `'pt'` or `'en'`                      |
| `Config.Boss.grades`           | `{ 'boss' }`                | Grades with the boss menu             |
| `Config.Boss.maxPrice`         | `100000`                    | Highest price                         |
| `Config.Creator.command`       | `'restaurantcreator'`       | Command name                          |
| `Config.Creator.groups`        | `{ 'admin', 'superadmin' }` | Groups with access                    |
| `Config.Tray.slots`            | `5`                         | Tray slots                            |
| `Config.Tray.maxWeight`        | `20000`                     | Max weight (grams)                    |
| `Config.Invoice.payTo`         | `'society'`                 | `'society'`, `'employee'` or `'none'` |
| `Config.Invoice.maxAmount`     | `50000`                     | Highest invoice                       |
| `Config.Invoice.expireMinutes` | `10`                        | Invoice expiry                        |

### ACE permission

```cfg
add_ace group.admin restaurantcreator allow
```
