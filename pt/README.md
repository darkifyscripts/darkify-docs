# Visão geral

![Darkify Restaurant Creator](../assets/banner.svg)

Script de restaurantes com crafting, quiosques de pedidos (NUI moderna), máquinas de bebidas, gestão de pedidos para empregados e menu do chefe. Os restaurantes **não se configuram em ficheiros**: são criados e editados no jogo com `/restaurantcreator` e ficam guardados na base de dados.

## Funcionalidades

**Restaurant Creator no jogo** (`/restaurantcreator`): cria, edita e apaga restaurantes sem mexer em ficheiros. As alterações sincronizam com todos os jogadores em tempo real.
- **Zonas de craft** com três tipos: `grelha` (com efeito de fogo), `fritadeira` e `montar`. Cada receita usa vários ingredientes e dá um item.
- **Máquinas de bebidas**: encher o depósito, tirar uma bebida e ver o stock. O stock é persistente e sobrevive a reinícios.
- **Quiosques de pedidos** (NUI): o cliente vê o menu por categorias, monta o carrinho e paga em dinheiro ou banco.
- **Menu de pedidos dos empregados**: veem os pedidos ativos e passam-nos por `novo → a preparar → entrega → concluído`. O cliente é notificado em cada passo.
- **Menu do chefe**: o chefe ativa/desativa produtos e altera preços.
- **Tabuleiros**: um local fixo (com ou sem prop) onde os empregados "entregam" a comida. O target abre um pequeno inventário partilhado com 5 slots.
- **Faturas / caixa registadora**: o empregado emite uma fatura (preço + motivo) na caixa, o cliente paga lá em dinheiro ou banco, e qualquer empregado a pode cancelar.
- **Blips** por restaurante (ícone, cor, tamanho e nome).
- **Multi-idioma**: Português (Portugal) e Inglês incluídos.
- **Validação no servidor**: o cliente nunca é de confiança (preços, quantidades, distâncias, tempo mínimo de craft, cooldown de pedidos).

## Requisitos

[es_extended](https://github.com/esx-framework/esx_core)
- [ox_lib](https://github.com/overextended/ox_lib)
- [ox_target](https://github.com/overextended/ox_target)
- [ox_inventory](https://github.com/overextended/ox_inventory)
- [oxmysql](https://github.com/overextended/oxmysql)

> Por agora só o ESX é suportado. Outras frameworks poderão vir em futuras atualizações.

## Suporte

[Discord](https://discord.gg/Ny85BNqnYN) · [Tebex](https://darkify-scripts.tebex.store/) · [Video](https://youtu.be/u4vDhV82hLk)
