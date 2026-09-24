# **Adaptação do filme Hércules**

O projeto tem como objetivo desenvolver um protótipo de jogo inspirado no filme de animação **Hércules**, lançado pela Disney em 1997.

A proposta transforma parte da história do filme em uma experiência interativa, colocando o jogador no controle de Hércules durante sua jornada para enfrentar as ameaças enviadas por Hades.

Durante a partida, o jogador deverá explorar o cenário, movimentar o personagem, enfrentar inimigos, utilizar ataques, coletar um poder especial e avançar até o confronto final.

## **Estrutura do jogo**

O projeto é dividido em diferentes momentos:

Menu inicial → Cena jogável → Vitória ou derrota → Créditos → Menu inicial

### **Menu inicial**

***

<img width="1028" height="542" alt="Captura de tela 2026-09-23 212811" src="https://github.com/user-attachments/assets/8d043690-d68b-4d41-af5a-13fd3d4fa247" />

***

O menu inicial apresenta as opções disponíveis para o jogador:

* Iniciar jogo;
* Configurações;
* Créditos;
* Sair.

### **Cena jogável**

É o principal momento de interação do projeto. O jogador controla Hércules em um cenário de combate e exploração.

***

<img width="1024" height="572" alt="Captura de tela 2026-09-23 212901" src="https://github.com/user-attachments/assets/31d638f3-a7ba-4314-a9b4-4d81e6840cdc" />

***

Durante a fase são utilizados:

* movimentação;
* pulo;
* corrida;
* combate;
* sistema de vida;
* inimigos controlados por inteligência artificial;
* coleta de poder;
* menu de pausa.

### **Tela de derrota**

É exibida quando a vida do jogador chega a zero.

***

<img width="1017" height="564" alt="Captura de tela 2026-09-23 212958" src="https://github.com/user-attachments/assets/d08db2cd-6050-4be0-aa21-c241bbc13e31" />

***

Após a derrota, o jogador poderá acessar os créditos e retornar ao menu inicial para iniciar novamente a partida.

### **Tela de vitória**

É exibida quando o jogador conclui o confronto final.

***

<img width="1017" height="559" alt="Captura de tela 2026-09-23 213035" src="https://github.com/user-attachments/assets/bba86fb3-9828-400c-a33d-f21810b87041" />

***

Após a vitória, os créditos são exibidos e o jogador poderá retornar ao menu inicial.

### **Créditos**

A tela de créditos apresenta os integrantes responsáveis pelo desenvolvimento do projeto e as informações relacionadas à produção.

***

<img width="1020" height="567" alt="Captura de tela 2026-09-23 212836" src="https://github.com/user-attachments/assets/4d7fa3e0-ed19-4e36-9d78-c1cd4cdc5f83" />

***

### **Objetivos técnicos**

Durante o desenvolvimento foram utilizados conceitos fundamentais de desenvolvimento de jogos:

* interação por teclado e mouse;
* colisões e triggers;
* movimentação e gravidade;
* Character Controller;
* NavMesh e NavMeshAgent;
* Raycast;
* Joint;
* iluminação;
* animações;
* orientação a objetos;
* gerenciamento de cenas;
* interface gráfica.