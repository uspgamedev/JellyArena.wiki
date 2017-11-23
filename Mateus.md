## Relatórios semanais

Página dos relatórios semanais do aluno Mateus Rocha Mazzari para a disciplina MAC0214

### Semana 1 - 06/08 a 12/08

Tarefas realizadas:
* Escrita da proposta
* Configuração do ambiente
* Estudo sobre lua e LOVE2D
* Inicio do desenvolvimento do jogo:
  * Movimentação básica do personagem
  * Implementação simples de projétil

### Semana 2 - 13/08 a 19/08
* Revisão da proposta
* Discussão da estrutura do projeto
* Implementação de um inimigo que segue o jogador
* Início da implementação da interação do inimigo com o jogador:
  * Colisão do projétil com o inimigo

### Semana 3 - 20/08 a 26/08
* Estudo de arquitetura entidade-componente
* Discussão sobre utilização de uma biblioteca para facilitar a arquitetura de entidade-componente
  * Após teste de uma implementação nossa e uma implementação da biblioteca [lovetoys](https://github.com/lovetoys/lovetoys) decidimos utilizar a biblioteca
* Refatoração do nosso código que estava com  orientação a objeto para entidade-componente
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

### Semana 6 - 10/09 a 16/09
* Implementação do HP drop quando a bala alcança seu *range* máximo
* Implementação do sistema de colisão e seus componentes
  * Colisão Player e HP drop: recupera HP
  * Colisão Enemy e Bullet: mata o inimigo
  * Colisão Enemy e Player: tira HP do player
* Melhoramento do Inimigo
  * Adição de um Timer ao ataque do inimigo (impede que o inimigo de dano a cada frame)
* Implementação de uma entidade Damage
  * Entidade que não aparece na tela pois é criada e removida no mesmo frame
  * Caso o inimigo possa atacar e esteja próximo o suficiente do jogador, cria essa entidade simulando um ataque
  * Colisão Player e Damage: tira HP do player (substitui a colisão Player e Enemy)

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

## Semana 10 - 08/10 a 14/10
* Implementação da geração da Wave, inicialmente gera uma wave aleatória
* Estudo para armazenamento das estatísticas e da aprendizagem

### Semana 11 - 15/10 a 21/10
* Implementação da geração de estatísticas, por enquanto o único dado é o dano dado ao jogador
* Implementação de um score baseado na estatística, cada ação recebe um score em cada wave, esse score é somado ao score total dessa ação da seguinte forma: 80% do score da ação + 20% do score da wave
  * Score da wave é o total de dano dado ao jogador independente da ação
* Geração do conjunto de inimigos baseados nesse score, quanto maior o score maior a chance de ser escolhido
* Implementação de uma aprendizagem simples: seguindo a ideia de aprendizagem por reforço, waves iniciais tem mais chance de não seguir o score mas ser completamente aleatória, dessa forma os dados gerados serão mais precisos
* Implementação de um sistema de log (em progresso)

### Semana 12 - 22/10 a 28/10
* Finalização da implementação do sistema de log
* Implementação da câmera do jogo utilizando a biblioteca HUMP
  * Atualização do sistema de borda, agora a arena não é limitada pela janela mas por um valor fixo
* Implementação da colisão do jogador com o inimigo:
  * Essa colisão não gera dano ao jogador - o dano é gerado a partir de uma nova entidade criada pela inteligêcia artificial do inimigo e a colisão do jogador com essa entidade que causa dano
  * Dessa forma, o inimigo "apenas" empurra o jogador
* Implementação da cor do inimigo baseada no seu conjunto de ações:
  * Inimigos com o mesmo conjunto de ações tem a mesma cor
  * Cor é gerada automaticamente a partir de uma funções de hash

### Semana 13 - 29/10 a 04/11
* Refatoração de boa parte do código, principis mudanças:
  * snake_case => camelCase
  * global functions => global table of functions
  * global funtions => local functions
  * if a ~= nil => if a
  * if a == true => if a
* Tentativa de correção do bug [#42](https://github.com/uspgamedev/JellyArena/issues/42) sem sucesso

### Semana 14 - 05/11 a 11/11
* Refatoração do arquivo Util.lua, muitas funções não relaiconadas estavam lá, principais mudanças:
  * Funções de cálculo de _status_ foram movidas para o componente
  * Função de som foi movida para a sua respectiva _controller_
* Mudança de todas as _controllers_ para uma pasta própria
* **GameState** deixa de ser composta por funções globais, agora é um tabela global
* Correção do bug [#42](https://github.com/uspgamedev/JellyArena/issues/42), principal alteração é que apenas o sistema de CleanUp que pode remover entitades da _engine_

### Semana 15 - 12/11 a 18/11
* Aperfeiçoamento da geração de estatísticas:
  * Normaliza os dados a partir da quantidade de inimigos com aquela ação, dessa forma, uma ação não vai ter uma pontuação muito alta simplemente porque a probabilidade era muito alta
  * Duração da horda adiciona uma pontuação a todas as ações presentes
  * O mesmo ocorre a quantidade de tiros errados do jogador
* Aperfeiçoamento da aprendizagem com a adição de uma taxa de aprendizagem, hordas iniciais tem uma maior taxa de aprendizagem enquanto hordas finais a experiência é mais importante que a nova aprendizagem
* Refatoração na criação do inimigo de forma que seja mais fácil definir seus status, dessa forma, é possível criar novos inimigos com o conjunto de ações já implementados
  * A criação do inimigo foi dividida em etapas
  * As ações de ataque foram generalizadas e desacopladas de forma que novas ações podem ser derivadas dela
  * Os ataques tem seus status como multiplicadores do status do inimigo

### Semana 16 - 19/11 a 25/11
* Adição de novos ataques:
  * Big ranged
  * Sniper ranged
  * Slow and big dash
  * Big ranged
  * Light melee
* Alterações nos inimigos:
  * Substituição dos stats dos inimigos por um único valor de level que sobe com o avanço do jogo
  * Velocidade de movimento, HP e projéteis são baseados nos ataques do inimigo
  * A movimentação de dash é dependente da velocidade de movimento do inimigo
* Agora o jogador inicia o jogo com 5 pontos de stats e ganha 2 após cada horda, totalizando 15 pontos até o confronto com o chefe
