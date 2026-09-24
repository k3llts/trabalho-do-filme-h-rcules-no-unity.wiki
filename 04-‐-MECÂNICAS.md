# Movimentação

A movimentação do jogador utiliza as teclas **W**, **A**, **S** e **D**.

* **W**: movimenta para frente;
* **A**: movimenta para a esquerda;
* **S**: movimenta para trás;
* **D**: movimenta para a direita.

O personagem utiliza um CharacterController para realizar seu deslocamento.

## **Pulo**

A tecla Espaço executa o pulo quando o jogador está sobre o chão.

A possibilidade de pular é controlada pela verificação de contato com o solo.

## **Corrida**

Enquanto o personagem se movimenta, a configuração de corrida aumenta sua velocidade.

A animação de corrida também é ativada quando a ação correspondente está sendo executada.

## **Combate**

Hércules utiliza sua espada para atacar os inimigos.

O ataque é acionado pelo botão configurado no Input Manager como:

**attack**

O ataque ativa temporariamente um objeto de colisão chamado attack.

Esse objeto funciona como uma área de dano.

Quando a área de ataque atinge um inimigo, o inimigo recebe dano.

## **Sistema de poder**

Durante a fase existe um poder que pode ser coletado pelo jogador.

Quando Hércules estiver próximo do poder, uma mensagem será exibida.

A tecla utilizada para coletá-lo é:

F

Após a coleta:

* o poder é destruído;
* a mensagem desaparece;
* o valor de ataque do jogador aumenta;
* o próximo ataque utiliza esse novo valor.

## **Sistema de vida**

O jogador começa com:

**100 pontos de vida.**

Quando entra em contato com um inimigo, perde:

**10 pontos de vida.**

A barra de vida é atualizada conforme o valor atual.

Exemplo:

100 / 100 = 100%
90 / 100 = 90%
80 / 100 = 80%
70 / 100 = 70%
...
0 / 100 = 0%

Quando a vida chega a zero, o personagem entra no estado de morte.

## **Morte**

Quando:

lifePlayer <= 0

o personagem:

1. para de se movimentar;
2. executa a animação de morte;
3. aguarda o tempo definido;
4. carrega a cena de derrota.

O cursor também é liberado para utilização da interface.

## **Inimigos**

Os inimigos utilizam NavMeshAgent para realizar sua movimentação pelo cenário.

O inimigo procura o jogador e pode persegui-lo quando consegue detectá-lo.

Quando chega próximo o suficiente, inicia seu ataque.

## **Detecção por Raycast**

O inimigo utiliza **Physics.Raycast** para verificar se existe uma linha de visão entre ele e o jogador.

O processo é:

Inimigo
   ↓
Raycast
   ↓
Existe um objeto bloqueando?
   ↓
Não → jogador detectado
   ↓
Perseguição / ataque

Essa verificação evita que o inimigo detecte o jogador através de objetos sólidos.

**Menu durante a partida**

A tecla:

**M**

abre e fecha o menu de configurações durante o jogo.

Quando o menu está aberto:

o tempo do jogo é congelado;
o cursor aparece;
o cursor fica livre;
o jogador deixa de executar movimentações e ataques.

Quando o menu é fechado:

o tempo volta ao normal;
o cursor desaparece;
o cursor volta a ficar preso ao centro.

## **Fluxo de vitória e derrota**
### **Derrota**
Vida chega a 0 => Animação de morte => Tela de derrota => Créditos => Menu inicial

### **Vitória**
Confronto final concluído => Tela de vitória => Créditos => Menu inicial