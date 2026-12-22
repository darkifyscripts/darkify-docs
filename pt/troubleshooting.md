# Resolução de problemas

## O `/restaurantcreator` não abre

O teu grupo ESX tem de ser `admin` ou `superadmin`, ou precisas da permissão ACE `restaurantcreator`.

## Uma receita ou bebida não funciona

Confirma que todos os itens existem no `ox_inventory`.

## Os empregados não veem opções

O nome do job do restaurante tem de ser igual ao job ESX.

## O dinheiro da fatura não chega à empresa

Com `payTo = 'society'`, a conta `society_<job>` tem de existir no `esx_addonaccount`.

## As faturas pendentes desapareceram

Ficam só em memória e não sobrevivem a um restart.

## Suporte

[Discord](https://discord.gg/Ny85BNqnYN) · [Tebex](https://darkify-scripts.tebex.store/) · [Video](https://youtu.be/u4vDhV82hLk)
