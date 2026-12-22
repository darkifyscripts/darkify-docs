# Configuração

| Opção | Predefinição | Descrição |
| --- | --- | --- |
| `Config.Locale` | `'pt'` | Idioma: `'pt'` ou `'en'`. |
| `Config.Framework` | `'esx'` | Por agora só `'esx'`. |
| `Config.Boss.grades` | `{ 'boss' }` | `grade_name` do ESX com acesso ao menu do chefe. |
| `Config.Boss.maxDistance` | `6.0` | Distância máxima ao menu do chefe (verificada no servidor). |
| `Config.Boss.maxPrice` | `100000` | Preço máximo que o chefe pode definir. |
| `Config.Creator.command` | `'restaurantcreator'` | Nome do comando no jogo. |
| `Config.Creator.groups` | `{ 'admin', 'superadmin' }` | Grupos ESX com acesso ao creator. |
| `Config.Creator.acePermission` | `'restaurantcreator'` | Permissão ACE (opcional). |
| `Config.Tray.slots` | `5` | Slots do inventário do tabuleiro. |
| `Config.Tray.maxWeight` | `20000` | Peso máximo (gramas) do inventário do tabuleiro. |
| `Config.Tray.model` | `'prop_food_tray_01'` | Prop predefinido do tabuleiro (editável por tabuleiro no creator). |
| `Config.Invoice.payTo` | `'society'` | Quem recebe o dinheiro: `'society'` (conta `society_<job>` do `esx_addonaccount`), `'employee'` (banco de quem emitiu) ou `'none'`. |
| `Config.Invoice.maxAmount` | `50000` | Valor máximo de uma fatura. |
| `Config.Invoice.expireMinutes` | `10` | As faturas por pagar são canceladas automaticamente passado este tempo. |
| `Config.Invoice.maxDistance` | `3.5` | Distância máxima à caixa (verificada no servidor). |
| `Config.Invoice.model` | `'prop_till_01'` | Prop predefinido da caixa (editável por caixa no creator). |

### Permissões

Além dos grupos ESX, podes dar acesso por ACE:

```cfg
add_ace group.admin restaurantcreator allow
```
