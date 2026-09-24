## Interação via teclado e mouse

O jogo utiliza teclado e mouse para permitir a interação com o jogador.

### Teclado

* **WASD:** movimentação;
* **Espaço:** pulo;
* **F:** coleta do poder;
* **M:** abrir e fechar o menu durante o jogo;
* **shift Esquerdo:** correr.

***
Comando para o pulo:

<img width="410" height="312" alt="image" src="https://github.com/user-attachments/assets/5de7fbdf-7195-4b88-a937-a04359e253ea" />

***
Comando para abrir o menu com a tecla **M**:

<img width="481" height="296" alt="image" src="https://github.com/user-attachments/assets/bd00a940-7c27-4907-8d80-7eaf79d52c42" />

***
Comando para coletar poder com a tecla **F**:

<img width="574" height="283" alt="image" src="https://github.com/user-attachments/assets/75b36892-2a25-4fb5-afee-e4332c2f2ee6" />

***
Comandos para executar ataque junto da animação:

<img width="425" height="71" alt="image" src="https://github.com/user-attachments/assets/baf7ea68-c302-4f52-9285-2ffa45861ca9" />

***

<img width="274" height="136" alt="image" src="https://github.com/user-attachments/assets/a636b38e-0c24-4562-96f7-b175316f3547" />

***

<img width="439" height="308" alt="image" src="https://github.com/user-attachments/assets/b9febb90-2f64-41d2-a79d-047894328294" />

***

<img width="255" height="82" alt="image" src="https://github.com/user-attachments/assets/c897083f-1e3d-4a77-bbd4-0d58d2bac313" />

***

### Mouse

O mouse é utilizado para controlar a câmera e executar o ataque configurado no Input Manager.

***

<img width="1204" height="529" alt="image" src="https://github.com/user-attachments/assets/d0c16241-d966-4452-91a8-daa860e090fc" />

***

Durante a partida o cursor fica bloqueado.

Quando o menu é aberto, o cursor fica visível e livre para interação com os elementos da interface.

## Colisões

As colisões são utilizadas para controlar diferentes interações.

O jogador utiliza `OnTriggerEnter` para identificar o contato com inimigos.

***

<img width="477" height="191" alt="image" src="https://github.com/user-attachments/assets/ace5a3bf-717b-43f3-ae6b-de56333b9aca" />

***

Quando a colisão correspondente ocorre, a vida do jogador é reduzida.

O ataque também utiliza um Collider configurado como Trigger para identificar quando a área de ataque atinge um inimigo.

## Física

A física é utilizada principalmente na movimentação vertical do jogador.

A gravidade é aplicada por código:

```csharp
velocity.y += gravity * Time.deltaTime;
```

O cálculo do salto utiliza a altura configurada e a gravidade:

```csharp
velocity.y = Mathf.Sqrt(jumpHeight * -2f * gravity);
```

Dessa forma, o personagem possui movimentação vertical, queda e salto.

## Junções

Foi utilizado um componente **Joint** em um objeto físico do cenário.

Um exemplo de configuração é o **Hinge Joint**, que pode ser utilizado em uma corrente, portão ou objeto pendurado.

O Joint permite manter dois elementos relacionados fisicamente enquanto um deles pode executar determinado movimento.

### Configuração

No objeto selecionado:

```text
Add Component
↓
Hinge Joint
```

A configuração deve possuir um objeto conectado no campo:

```text
Connected Body
```

quando necessário.

## Raycast

O Raycast é utilizado no comportamento dos inimigos.

Trecho principal:

```csharp
Physics.Raycast(
    origin,
    direction,
    out RaycastHit hit,
    distance,
    ~0,
    QueryTriggerInteraction.Ignore
);
```

O objetivo é verificar se o jogador pode ser detectado diretamente pelo inimigo.

## Iluminação

A iluminação é utilizada para construir a ambientação do cenário.

As luzes podem ser configuradas no Unity utilizando componentes como:

* Directional Light;
* Point Light;
* Spot Light.

A intensidade, posição e alcance das luzes podem ser utilizados para diferenciar áreas do cenário e criar uma ambientação relacionada ao mundo de Hércules e ao submundo de Hades.

Exemplo da utilização:

<img width="201" height="128" alt="image" src="https://github.com/user-attachments/assets/135608df-8e82-458a-bb68-064b136aed0a" />

***

## Orientação a Objetos

A programação foi organizada em diferentes classes, cada uma responsável por uma função específica.

### `playerMoviment`

Responsável pela:

* movimentação;
* pulo;
* vida;
* morte;
* ataque;
* menu;
* poder do jogador.

### `monsterMoviment`

Responsável pela:

* movimentação do inimigo;
* perseguição;
* Raycast;
* ataque;
* dano;
* morte.

### `powerPlayer`

Responsável pela coleta do poder especial.

### `vida`

Responsável pela atualização da barra de vida.

### `playerAttack`

Responsável pela área de ataque e pelo dano causado aos inimigos.

### `menuController`

Responsável pelo controle das telas, botões, menus e troca de cenas.

### `mouseLook`

Responsável pelo controle da câmera através do mouse.

A separação das responsabilidades em diferentes classes facilita a organização, manutenção e reutilização do código.

---

# 06 - CÓDIGO E IMPLEMENTAÇÃO

## Estrutura dos scripts

Os principais scripts utilizados no projeto são:

```text
Assets/
└── Scripts/
    ├── playerMoviment.cs
    ├── playerAttack.cs
    ├── powerPlayer.cs
    ├── vida.cs
    ├── monsterMoviment.cs
    ├── menuController.cs
    └── mouseLook.cs
```

## `playerMoviment.cs`

Controla o jogador, sua movimentação, vida, ataque, poder e menu de pausa.

## `playerAttack.cs`

Controla a área de dano do ataque do jogador.

O dano recebido pelo inimigo é baseado no valor de `power` enviado pelo jogador.

## `powerPlayer.cs`

Controla a coleta do poder especial.

## `vida.cs`

Atualiza visualmente a barra de vida.

## `monsterMoviment.cs`

Controla o inimigo, o `NavMeshAgent`, a perseguição, o Raycast, o ataque e a morte.

## `menuController.cs`

Controla as interfaces e as transições das telas.

## `mouseLook.cs`

Controla a rotação da câmera utilizando o mouse.

## Configurações necessárias no Unity

### Tags

Os objetos principais devem possuir as seguintes tags:

```text
Player
monster
attack
```

### Objeto de ataque

O objeto `attack` deve possuir:

* Collider;
* `Is Trigger` ativado;
* tag `attack`;
* `playerAttack.cs`.

<img width="237" height="339" alt="image" src="https://github.com/user-attachments/assets/cfda5fca-f2f1-491f-b6df-b629619adb80" />

***

### Inimigo

O inimigo deve possuir:

* Collider;
* NavMeshAgent;
* Animator;
* `monsterMoviment.cs`.

<img width="286" height="242" alt="image" src="https://github.com/user-attachments/assets/eac78352-4659-4032-960b-e60f5338277e" />

***

### Jogador

O jogador deve possuir:

* CharacterController;
* Animator;
* Collider/CharacterController;
* `playerMoviment.cs`.

<img width="292" height="209" alt="image" src="https://github.com/user-attachments/assets/5145f9bc-a17e-4307-a9b5-64ddb6c35cb6" />

***

### Barra de vida

***

<img width="99" height="56" alt="image" src="https://github.com/user-attachments/assets/8ec3c3d5-6e88-46ad-8641-0d6b237cfd2d" />

***

O objeto de interface deve possuir:

```text
Canvas
└── Image
```

O `Image` deve estar configurado para preencher a barra de acordo com `fillAmount`.

***

<img width="145" height="56" alt="image" src="https://github.com/user-attachments/assets/2663a346-c05f-4cad-9ffc-0258de1527d4" />

***

### Joint

Pelo menos um objeto do cenário deve possuir um componente Joint, como:

```text
Hinge Joint
```

### Cenas

As cenas utilizadas pelo projeto devem estar adicionadas ao Build Settings/Build Profiles.

Exemplo:

```text
menu
jogo
gameOver
creditos
gameWin
```
<img width="471" height="162" alt="image" src="https://github.com/user-attachments/assets/92ced24b-54b3-4bc3-886e-a1d4a74bdc37" />

## Considerações finais

O projeto utiliza conceitos de programação e desenvolvimento de jogos para transformar uma parte da história de Hércules em uma experiência interativa.

A implementação reúne movimentação, combate, vida, inimigos, interface, gerenciamento de cenas, Raycast, física, Joint, iluminação e orientação a objetos.

O código-fonte completo da aplicação deve ser mantido dentro do repositório do projeto, permitindo que o processo de desenvolvimento seja consultado.