## Relatórios semanais

Página dos relatórios semanais do aluno Felipe Brigalante para a disciplina MAC0214

### Semana 1 - 06/08 a 12/08
* Elaboração da proposta
* Estudo da biblioteca LOVE2D
* Implementação da movimentação do personagem e disparo de projéteis
* Implementação simples de projétil

### Semana 2 - 13/08 a 19/08
* Revisão da proposta
* Discussão da estrutura do projeto (Provavelmente iremos utilizar a arquitetura Entidade-Componente)
* Implementação de oponente básico que segue o jogador e recebe dano de projéteis

### Semana 3 - 20/08 a 26/08
* Estudo de arquitetura Entidade-Componente
  * Estudo da biblioteca [lovetoys](https://github.com/lovetoys/lovetoys)
* Reescrita do projeto utilizando a nova arquitetura
  * Movimentação do player
  * Tiros
  * HUD
  * Inimigo que segue o player

### Semana 4 - 27/08 a 02/09
* Discussão sobre funcionamento da inteligência artificial dos inimigos
* Implementação do sistema de wave
* Estudo sobre como implementar a inteligência artificial das waves

### Semana 5 - 03/09 a 09/09
(Semana dedica a outros trabalhos com prazos mais curtos, estudo de outras disciplinas e descanso)

### Semana 6 - 09/09 a 15/09
* Implementação do sistema de colisão utilizando a arquitetura entidade componente
* Organização do código para permitir inimigos com diversos tipos de ataque/movimento

### Semana 7 - 17/09 a 23/09
* Estudo sobre IA em jogos de modo geral
* Discussão sobre IA do jogo: impasse entre **Behavior Tree** e **GOAP**, GOAP nos pareceu melhor para implementar aprendizagem
* Refatoração do código, principalmente com a declaração de variáveis locais

### Semana 8 - 24/09 a 30/09
* Inicio do desenvolvimento da IA dos inimigos:
  * 3 ações adicionadas: MeleeAttack, RangedAttack, FollowPlayer
  * 2 pré-requisitos: InRange, AttackAvailable
* Adição do inimigo com ataque a distância
* Mudança dos ataques de componentes para entidades, agora um inimigo tem várias entidades filhas que são os ataques e cada ataque tem suas próprias propriedades e seu próprio timer. Com essa mudança, podemos criar um inimigo que ataca tanto a distância como de perto, como a IA decide qual o melhor ataque ainda não foi implementado.

### Semana 9 - 01/10 a 07/10
* Refatoração nos componentes de ataque, ao invés de um unico componente guardar todos atributos, dividiu-se em vários componentes
* Inicio da implementação de um ataque do tipo "dash"
* Implementação de estado para as ações (ações podem durar mais de um frame agora)

### Semana 10 - 08/10 a 14/10
(Semana dedica a outros trabalhos com prazos mais curtos, estudo de outras disciplinas e descanso)

### Semana 11 - 15/10 a 21/10
* Finalizado ataque "dash"
* Adicionado custo aos objetivos dos inimigos (agora eles podem tomar decisões diferentes dependendo do estado do jogo)

### Semana 12 - 22/10 a 28/10
* Refatoração do GameState, permitindo maior flexibilidade para manipular o estado do jogo e especificar transições entre estados.

### Semana 13 - 29/10 a 05/11
* Adicionado pequenos intervalos entre as waves
* Inimigos nascem em pequenos intervalos nos cantos do mapa
* Informações extras adicionadas os HUD do usuário (Estado do jogo, inimigos vivos, etc)

### Semana 14 - 06/11 a 12/11
* Implementada geração dos Boss final utilizando as ações que proporcionaram mais dificuldade ao jogador
* Alteração na implementação de algumas ações para evitar glitches no Boss

### Semana 15 - 13/11 a 19/11
* Implementação do Boss com multiplos ataques
* Criação do mapa (background) do jogo
* Implementação do mapa no jogo

### Semana 16 - 20/11 a 26/11
* Corrigido bug onde alguns inimigos eram gerados sem nenhuma ação causando um crash no jogo
* Adicionada fonte no estilo pixel art dentro do jogo
* Corrigido bug nos menus
* Corrigido textos dentro do jogo
* Armadilhas readicionadas no jogo através de um novo tipo de inimigo que não ataca diretamente o jogador, mas fica colocando armadilhas que causam dano ao jogador no mapa