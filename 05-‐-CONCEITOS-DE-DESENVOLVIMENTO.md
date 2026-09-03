# Interação via teclado/mouse

o jogado usará os botões do teclado e do mouse para progredir no jogo. Abaixo estará a função de cada botão:

* tecla "**W**": andar para frente;
* tecla "**A**": andar para à esquerda;
* tecla "**S**": andar para traz;
* tecla "**D**": andar para à direita;
* tecla de "**ESPAÇO**": para pular;
* tecla "**F**": para defender ataques inimigos;
* "**botão direito do mouse**": executar função de ataque;
* tecla "**ESC**": abrir tela de configurações. 

# Colisões

A colisões serão necessárias para proporcionar um maior desafio, se o jogador encostar nos inimigos, ele perde vida. Também será possível encostar em objetos que estarão no cenário. 

# Física

alguns dos objetos do jogo terão gravidade, por exemplo:

* a possibilidade de pular utilizando da gravidade aplicada no jogo;

* ao empurrar objetos do mapa.

Assim dando uma maior imersão na hora do jogo. 

# Junções

Alguns objetos do cenário serão conectados utilizando junções (Joints), permitindo que eles possuam uma relação física entre si. Um exemplo será a utilização de uma corrente ou objeto pendurado no cenário, que permanecerá conectado a um ponto fixo enquanto possuir movimentação física.

# Raycast

O Raycast será utilizado principalmente no comportamento dos inimigos. Os inimigos poderão lançar um raio em direção ao jogador para verificar se ele está em seu campo de visão. Caso não exista nenhum obstáculo entre o inimigo e o jogador, o inimigo poderá detectar o personagem e iniciar uma perseguição ou ataque.

# Iluminação

A iluminação será utilizada para criar a ambientação das diferentes áreas do jogo. As áreas relacionadas a Hades poderão possuir uma iluminação mais escura e sombria, enquanto outras áreas poderão possuir uma iluminação mais clara. O jogador também poderá alterar o nível de iluminação através das configurações do menu inicial.

# Orientação a Objetos

A orientação a objetos será utilizada na programação dos elementos do jogo, separando suas características e comportamentos em diferentes classes. O jogador, os inimigos, o chefe Hades e outros elementos poderão possuir seus próprios atributos e métodos. Dessa forma, será possível organizar e reutilizar os códigos durante o desenvolvimento do jogo.