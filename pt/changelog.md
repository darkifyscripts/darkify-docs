# Registo de alterações

**1.1.1**
- Modo de posicionamento do prop em tempo real para tabuleiros e caixas (mover e rodar à vontade, rotação X/Y/Z completa guardada).
- Corrigido erro no cliente quando os novos ficheiros não estavam no manifest (agora mostra uma mensagem clara na consola).

**1.1.0**
- Novo: tabuleiros (stash de 5 slots do `ox_inventory` num local fixo, com ou sem prop).
- Novo: faturas na caixa registadora (criar com preço + motivo, pagar com banco/dinheiro, cancelar pelos empregados).
- Novos separadores *Tabuleiros* e *Caixas* no `/restaurantcreator`.
- Os props aparecem por distância (só são criados quando há um jogador perto).

**1.0.0**
- O stock das máquinas é carregado com uma só query por restaurante e guardado numa transação.
- Os números de encomenda são únicos e sequenciais; pedidos concluídos e abandonados são limpos automaticamente.
- Adicionado cooldown de pedidos e validação da distância ao quiosque.
- Targets separados em estáticos e dependentes do job, com reconstrução em debounce (sem zonas duplicadas).
- Removido um callback ao servidor por jogador a cada gravação do creator.
- Lista de pedidos ordenada; caches para secções de idioma, nomes de itens e props.
- Ao mudar o estado de um pedido, a lista só é reaberta ao empregado que fez a alteração.
