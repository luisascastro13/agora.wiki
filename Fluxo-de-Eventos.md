# Índice
1. [Acompanhar votação](https://github.com/luisascastro13/agora/wiki/Fluxo-de-Eventos#acompanhar-vota%C3%A7%C3%A3o)
2. [Acompanhar assembleia](https://github.com/luisascastro13/agora/wiki/Fluxo-de-Eventos#2-acompanhar-assembleia)
--------------------------
## 1. Acompanhar Votação
* Resumo: Qualquer indivíduo que tenha acesso ao site consegue acompanhar uma votação, ou seja, ver gráficos durante a realização da mesma.
* Tipo: Concreto
* Ator: primário: Usuário não autenticado

### Fluxo Principal
1. O usuário escolhe a opção "Acompanhe", clicando no botão com esse nome;
2. O sistema exibe uma tela com campos para código da assembleia ou votação;
3. O usuário preenche os campos com os valores que possui;
4. O sistema verifica o código e exibe um menu com as perguntas anteriores já realizadas e seus resultados, e no cabeçalho, a pergunta atual e os gráficos embaixo. Além dessas opções, ainda existe o botão de sair, que retorna à página inicial;
5. O usuário clica no botão sair para retornar à página inicial.

### Fluxo Alternativo
#### Ver votações anteriores (P5)
1. Ao final do passo seis, o usuário decide ver as votações anteriores, clicando no menu;
2. O sistema abre uma lista com todas as votações anteriores;
3. O usuário clica na votação desejada, através do título;
4. O sistema exibe os gráficos dos resultados dessa votação em específico.

### Fluxo de Exceção
#### Código errado (P4)
1. O usuário inseriu o código errado no campo;
2. O sistema exibe a mensagem 01 e retorna à tela de "Acompanhe".

## 2. Acompanhar assembleia
* Resumo: Qualquer indivíduo que tenha acesso ao site consegue acompanhar uma assembleia, ou seja, ver a ordem do dia, a barra de progresso da reunião, e os comentários enviados pelos presentes.
* Tipo: Concreto
* Ator: primário: Usuário não autenticado

### Fluxo Principal
1. O usuário escolhe a opção "Acompanhe", clicando no botão com esse nome;
2. O sistema exibe uma tela com campos para código da assembleia ou votação;
3. O usuário preenche os campos com os valores que possui;
4. O sistema verifica o código e exibe um menu com as perguntas anteriores já realizadas e seus resultados, e no cabeçalho, a pergunta atual e os gráficos embaixo. Além dessas opções, ainda existe o botão de sair, que retorna à página inicial;
5. O usuário clica no botão sair para retornar à página inicial.

### Fluxo Alternativo
#### Ver votações anteriores (P5)
1. Ao final do passo seis, o usuário decide ver as votações anteriores, clicando no menu;
2. O sistema abre uma lista com todas as votações anteriores;
3. O usuário clica na votação desejada, através do título;
4. O sistema exibe os gráficos dos resultados dessa votação em específico.

### Fluxo de Exceção
#### Código errado (P4)
1. O usuário inseriu o código errado no campo;
2. O sistema exibe a mensagem 01 e retorna à tela de "Acompanhe".



