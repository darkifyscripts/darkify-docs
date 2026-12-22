# Base de dados e idiomas

## Base de dados

| Tabela | Função |
| --- | --- |
| `darkify_restaurant_creator` | Restaurantes criados no jogo (JSON). |
| `darkify_restaurant_machine_stock` | Stock persistente de cada máquina de bebidas. |
| `darkify_restaurant_boss_items` | Apenas as alterações do chefe (preço / disponibilidade). |

## Adicionar um idioma

1. Copia `locales/en.lua` para `locales/<código>.lua`.
2. Traduz o ficheiro.
3. Define `Config.Locale = '<código>'`.

As chaves em falta usam o inglês como alternativa.
