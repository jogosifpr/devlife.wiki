# Caso de uso - Gerenciar usuário
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar os usuários com base no cadastro do sistema, e que serão utilizados no gerencimento de usuários.

## Diagrama do Caso de Uso (UML)
![galactus.gerenciar.jogador](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.0_gerenciar_usuario.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso.
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Usuários** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de usuário com os seguintes componentes: <ul><li>Um botão com a legenda _Cadastrar Usuário_ para incluir um usuário; ([A01][a01])</li><li>Um campo no formato texto com a legenda *Informar dados do usuário*;</li><li>Um botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Nome;</li><li>Bloqueado?;</li><li>Turma(s);</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Informar dados do usuário* com os dados que deseja e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de usuários contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Nome;</li><li>Bloqueado?;</li><li>Turma(s);</li><li>Três botões com as respectivas legendas:<ul><li>*Editar*; ([A02][a02])</li><li>*Bloquear*; ([A03][a03])</li><li>*Detalhar*. ([A04][a04])</li><li>*Permissão*. ([A05][a05])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Cadastrar usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Cadastrar Usuário*. O sistema, recebendo essa ação, executa o caso de uso [Cadastrar Usuário](UC-Usuario-Cadastrar).

#### A02 - Editar usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Editar* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, executa o caso de uso [Editar Usuário](UC-Usuario-Editar).

#### A03 - Bloquear usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Bloquear* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, executa o caso de uso [Bloquear Usuário](UC-Usuario-Bloquear).

#### A04 - Detalhar usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Detalhar* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, executa o caso de uso [Detalhar Usuário](UC-Usuario-Detalhar).

#### A05 - Atribuir Permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Permissão* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, executa o caso de uso [Atribuir Permissão](UC-Atribuir-Permissao).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhum registro encontrado_, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o gerenciamento dos usuários e disponibiliza suas informações para os casos de uso [Cadastrar Usuário](UC-Usuario-Cadastrar), [Editar Usuário](UC-Usuario-Editar), [Detalhar Usuário](UC-Usuario-Detalhar) e [Atribuir Permissão](UC-Atribuir-Permissao).

## Regras do Negócio

1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por usuários.

[a01]: UC-Gerenciar-Usuario#a01---cadastrar-usuário
[a02]: UC-Gerenciar-Usuario#a02---editar-usuário
[a03]: UC-Gerenciar-Usuario#a03---bloquear-usuário
[a04]: UC-Gerenciar-Usuario#a04---detalhar-usuário
[a05]: UC-Gerenciar-Usuario#a05---atribuir-permissão

[e01]: UC-Gerenciar-Usuario#e01---sem-resultados