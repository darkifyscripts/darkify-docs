# Instalação

1. Coloca a pasta `darkify_restaurantcreator` na pasta `resources`.
2. Garante que as dependências (ver Visão geral) arrancam **antes** deste recurso.
3. Adiciona ao `server.cfg`:
   ```cfg
   ensure darkify_restaurantcreator
   ```
4. As tabelas são criadas automaticamente no primeiro arranque. O `darkify_restaurantcreator.sql` serve apenas de referência ou para importação manual.
5. Confirma que todos os itens usados nas receitas, bebidas e menus existem no `ox_inventory`.
6. Entra no servidor e usa `/restaurantcreator`.
