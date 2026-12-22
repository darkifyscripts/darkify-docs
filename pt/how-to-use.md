# Como usar

### Criar um restaurante

1. Usa `/restaurantcreator` (só admins).
2. Cria um novo restaurante e indica o **nome do job ESX** (letras, números, `_` e `-`).
3. Preenche os separadores: geral (blip, menu de empregados, menu do chefe), zonas de craft e receitas, máquinas de bebidas, quiosques e menu do quiosque.
4. Usa o seletor de posição para definir coordenadas: olha para o local e carrega em **E** para confirmar ou **Backspace** para cancelar. Também podes usar a tua posição atual.
5. Guarda. O restaurante fica ativo para todos os jogadores de imediato.

Limites por restaurante: 30 zonas, 40 crafts por zona, 12 ingredientes por craft, 20 máquinas de bebidas, 30 quiosques, 20 tabuleiros, 10 caixas e 200 itens no menu.

**Tabuleiros e caixas:** usa os separadores *Tabuleiros* e *Caixas*. Cada um tem nome, rotação, posição e um prop opcional (desmarca *Criar um prop* para usar só o target). Os props só são criados quando há um jogador perto e removidos quando ele se afasta, por isso não custam nada à distância. Para posicionar o prop, carrega em **Posicionar prop**: o prop aparece à tua frente e moves/rodas à vontade. Controlos: **Setas** mover, **Page Up/Down** subir/descer, **Q/E ou roda do rato** rodar, **R/F** inclinar frente/trás, **Z/X** inclinar de lado, **G** pôr onde estás a olhar, **Shift** mais rápido, **Ctrl** mais lento, **Enter** confirmar, **Backspace** cancelar. Também podes escrever os valores da rotação à mão. Os tabuleiros são stashes reais do `ox_inventory`, por isso o conteúdo é guardado por ele; apagar um tabuleiro esvazia-o. As faturas ficam só em memória: expiram sozinhas e não sobrevivem a um restart.

> O modelo predefinido do tabuleiro é `prop_food_tray_01`. Se quiseres um tabuleiro sem nada em cima, escreve outro modelo no campo *Modelo do prop* (um modelo que não exista é ignorado e registado na consola do cliente).

> O script avisa (sem bloquear a gravação) se um item não existir no `ox_inventory` ou se o job não existir no ESX.

### Em jogo

- **Quiosque**: usa o target no quiosque, escolhe os produtos e paga em dinheiro ou banco. É adicionada uma taxa de 10% ao total.
- **Zona de craft** (só empregados): usa o target, escolhe a receita e espera pela barra de progresso. Se cancelares, não gastas nada.
- **Máquina de bebidas** (só empregados): *enche* o depósito com o item de stock, *tira* uma bebida (precisa do item necessário, ex.: um copo) ou *vê* o stock.
- **Menu de pedidos** (empregados): usa o target no ponto de pedidos para ver e atualizar os pedidos ativos.
- **Menu do chefe** (grade de chefe): ativa/desativa produtos e altera preços. As alterações aplicam-se em direto a todos.
- **Tabuleiro** (todos): usa o target para abrir o tabuleiro. O empregado coloca lá o pedido e o cliente tira-o. O tabuleiro fica sempre no mesmo sítio e mantém o conteúdo.
- **Caixa registadora**: o empregado usa *Criar fatura* e preenche o preço e o motivo. O cliente usa *Pagar fatura* na caixa e escolhe banco ou dinheiro. Enquanto há uma fatura pendente, os empregados veem *Cancelar fatura*. Cada caixa tem uma fatura pendente de cada vez.
