<details>
<summary>Acompanhar Votação</summary>
<br>

* Resumo: Qualquer indivíduo que tenha acesso ao site consegue acompanhar uma votação, ou seja, ver gráficos durante a realização da mesma.
* Tipo: Concreto
* Ator: primário: Usuário não autenticado

### Fluxo Principal
1. Na tela inicial, o usuário escolhe a opção "Acompanhe", clicando no botão com esse nome;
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
</details>

<details>
<summary>Criar Assembleia</summary>
<br>

* Resumo: Usuário consegue criar uma assembleia (evento) e documentos referentes.
* Tipo: Concreto
* Ator: primário: Usuário autenticado

### Fluxo Principal
1. Na página inicial, o usuário escolhe a opção "Criar Assembleia", clicando no botão com esse nome;
2. O sistema exibe uma tela com as opções de documentos que podem ser criados para essa assembleia;
3. O usuário marca os valores desejados;
4. O sistema cria a assembleia e os documentos informados e os mostra na tela.
5. O usuário preenche os documentos e clica no botão "Salvar".
6. O sistema salva as informações e retorna o usuário à tela de Página Inicial.

</details>

<details>
<summary>Criar Anotação</summary>
<br>

* Resumo: Criar um documento do tipo "Anotação" em uma assembleia.
* Tipo: Concreto
* Pré-condição: ter executado o CdUCriarAssembleia
* Ator: primário: Usuário autenticado

### Fluxo Principal
1. O usuário clica na opção "Criar Anotação", na página da assembleia que desejar;
2. O sistema exibe os campos para preenchimento, como nome e descrição;
3. O usuário preenche e aperta em "Ok";
4. O sistema exibe o espaço para anotações.
5. O usuário escreve suas anotações e quando desejar finalizar, aperta em "Salvar".
6. O sistema salva as alterações e redireciona o usuário para a página inicial.
</details>



<details>
<summary>Autenticar-se</summary>
<br>

* Resumo: Conseguir acesso às funcionalidades de um ator com autenticação através da efetivação de _login_.
* Tipo: Concreto
* Ator: primário: Usuário não autenticado

### Fluxo Principal
1. O usuário acessa a página inicial do sistema;
2. O sistema exibe todas as funcionalidades: Acompanhe, Acesse e Saiba mais;
3. O usuário clica na opção "_Acesse_";
4. O sistema exibe na tela as opções de fazer _login_ ou se cadastrar;
5. O usuário escolhe fazer _login_, preenchendo os campos disponíveis (login e senha do _Moodle_) e aperta o botão para confirmar as credenciais;
6. O sistema autentica as credenciais e exibe a página inicial privada de um usuário.

### Fluxo de Exceção
#### Credenciais erradas (P6)
1. Ao validar as credenciais inseridas pelo usuário, o sistema verifica que as mesmas não podem ser verificadas através do _token_ do Moodle. O sistema exibe a mensagem XX (Credenciais inválidas) e retorna à tela de fazer _login_ ou cadastro.
2. O usuário reinsere as credenciais;
3. Retorna ao passo P6.
</details>



<details>
<summary>Criar Votação</summary>
<br>

* Resumo: Criar um documento do tipo "Votação" em uma assembleia.
* Tipo: Concreto
* Pré-condição: ter executado o CdUCriarAssembleia
* Ator: primário: Usuário autenticado

### Fluxo Principal
1. O usuário clica na opção "Criar Votação", na página da assembleia que desejar;
2. O sistema exibe os campos para preenchimento, como nome e descrição;
3. O usuário preenche e aperta em "Ok";
4. O sistema exibe o espaço para elaboração da votação. 
5. O usuário cria perguntas e novos tipos de perguntas, e, quando desejar finalizar, aperta em "Salvar".
6. O sistema salva as alterações e redireciona o usuário para a página inicial.

</details>



<details>
<summary>Criar Lista de Presença</summary>
<br>

* Resumo: Criar um documento do tipo "Lista de Presença" em uma assembleia.
* Tipo: Concreto
* Pré-condição: ter executado o CdUCriarAssembleia
* Ator: primário: Usuário autenticado

### Fluxo Principal
1. O usuário clica na opção "Criar Lista de Presença", na página da assembleia que desejar;
2. O sistema exibe os campos para preenchimento, como nome e descrição;
3. O usuário preenche e aperta em "Ok";
4. O sistema exibe o espaço para criação da lista. 
5. O usuário seleciona as pessoas desejadas, ou importa-as de uma lista já existente no sistema, e, quando desejar finalizar, aperta em "Salvar".
6. O sistema salva as alterações e redireciona o usuário para a página inicial.

</details>


<details>
<summary>Cadastrar Local</summary>
<br>

* Resumo: Cadastrar um local (físico) para ocorrer uma assembleia.
* Tipo: Concreto
* Ator: primário: Usuário autenticado

### Fluxo Principal
1. Na tela inicial, o usuário seleciona o botão "Cadastrar Local";
2. O sistema exibe os campos para preenchimento;
3. O usuário preenche e aperta em "Ok";
4. O sistema exibe o cadastro feito, salva-o e redireciona o usuário para a página inicial.

</details>



<details>
<summary>Criar Núcleo</summary>
<br>
</details>

<details>
<summary>Acompanhar assembleia</summary>
<br>
</details>

<details>
<summary>Enviar comentário</summary>
<br>
</details>


<details>
<summary>Participar da votação</summary>
<br>
</details>
