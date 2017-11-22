Página dos relatórios semanais do aluno Hugo Mitsumori para a disciplina MAC0214

### Semana 1 - 06/08 a 11/08

* Organização inicial do projeto (definição da ideia geral, escopo, ferramentas)
* Familiarização e testes com a biblioteca de áudios do love2d

### Semana 2 - 14/08 a 18/08 (branch player-hp)

* Implementação da interface do usuário (HUD): Barra de vida e atributos são mostrados na parte superior da tela
* Sistema básico de vida: jogador perde vida ao atirar
* Sistema de mensagens: Ao perder toda a vida, é mostrada uma mensagem de Game Over


### Semana 3 - 20/08 a 25/08 (branch enemy)

* Game Over Reset: ao receber a mensagem de Game Over, o jogador pode pressionar uma tecla para iniciar o jogo novamente 
* Dano do inimigo: ao entrar em contato com o jogador, os inimigos passam a infligir dano ao jogador
* Drop do inimigo: após o jogador destruir o inimigo, há uma chance de este deixar cair uma partícula que recupera vida ou aumenta um atributo aleatoriamente
* Ao fim da semana, percebemos que a arquitetura do código estava bem inconsistente e decidimos refatorar o código utilizando a arquitetura Entidade-Componente. Para isso, adotamos a biblioteca Lovetoys, que fornece os mecanismos para a implementação dessa arquitetura.

### Semana 4 - 28/08 a 01/09 (branch entity-component-refactor)

* Adaptação à nova arquitetura: a forma de pensar é bem diferente do Orientado a Objetos que estávamos acostumados. Todo o código está sendo reestruturado e organizado de um jeito diferente, baseado em Sistemas, Entidades e Componentes, ao invés de associações de classes
* Início do Sistema de Colisões: checagem de colisão com os cantos da tela
* Testes de colisão com a biblioteca padrão de física do love2d (love.physics). Implementado a colisão da Bullet.

### Semana 5 - 04/09 a 08/09
* (Semana dedica a outros trabalhos com prazos mais curtos, estudo de outras disciplinas e descanso)

### Semana 6 - 11/09 a 15/09
* Discussão sobre a necessidade de utilizar uma biblioteca de física e colisão (por hora, não será usada)
* Sistema básico de mensagens de usuário e debug
* Discussão de estratégias de resolução de colisões
* Implementação do sistema de menus

### Semana 7 - 18/09 a 22/09
* Composição de 2 samples de trilha sonora
* Implementação inicial do sistema de som

### Semana 8 - 25/09 a 29/09
* Refatoração do Controlador de Som30
* Finalização das 3 samples e inclusão no projeto para fins de teste

### Semana 9 - 02/10 a 06/10
* Implementação do controlados de menus
* Implementação dos menus de pause, opções, game over
* Implementação da interface de upgrade de stats do personagem

### Semana 10 - 09/10 a 13/10
* (Semana dedica a outros trabalhos com prazos mais curtos, estudo de outras disciplinas)

### Semana 11 - 16/10 a 20/10
* Sistema de Armadilhas (armadilha de dano, cura e empurrão)

### Semana 12 - 23/10 a 27/10 
* Finalização da Interface básica de Upgrade de Status do Player
* Adição de Status para os Inimigos
* Interação Player-Inimigo com cálculo baseado nos Status

### Semana 13 - 30/10 a 03/11
* Refatoração do Upgrade de Status do Player
* Implementação do ataque em área do jogador com interface de carga
* Melhoramento da música ambiente da Wave

### Semana 14 - 06/11 a 10/11
* Desenvolvimento da música ambiente da wave

### Semana 15 - 13/11 a 17/11
* Finalização da música ambiente da wave
* Seleção de efeitos sonoros
* Finalização da música ambiente da luta com o chefe final
* Música de GameOver
* Melhorias no sistema controlador de som
* Finalização da música do menu inicial

### Semana 16 - 20/11 a 21/11
* Implementação do menu inicial e tela de créditos
* Correções rápidas
* Tela ensinando como jogar