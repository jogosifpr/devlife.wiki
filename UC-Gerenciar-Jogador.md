# Caso de uso - Gerenciar jogador
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar os jogadores com base no cadastro do sistema, e que serão utilizados na administração de jogadores.

## Diagrama do Caso de Uso (UML)
![galactus.gerenciar.jogador](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Gerenciar-Jogador.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundários responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização dos dados dos jogadores.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Jogador** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de jogador com os seguintes componentes: <ul><li>Um botão com a legenda _Novo_ para Criar um jogador; ([A01][a01])</li><li>Um campo no formato texto com a legenda *Nome*;</li><li>Um botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Jogador;</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome* com os dados do jogador que deseja buscar e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de jogadores contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Nome;</li><li>Três botões com as respectivas legendas:<ul><li>*Alterar*; ([A02][a02])</li><li>*Detalhar*. ([A03][a03])</li><li>*Permissão*. ([A04][a04])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Criar jogador

O fluxo alternativo inicia quando o usuário aciona o botão *Novo*. O sistema, recebendo essa ação, executa o caso de uso [Criar Jogador](UC-Jogador-Criar).

#### A02 - Alterar jogador

O fluxo alternativo inicia quando o usuário aciona o botão *Alterar* em um dos registros da listagem de jogadores. O sistema, recebendo essa ação, executa o caso de uso [Alterar Jogador](UC-Jogador-Alterar).

#### A03 - Detalhar jogador

O fluxo alternativo inicia quando o usuário aciona o botão *Detalhar* em um dos registros da listagem de jogadores. O sistema, recebendo essa ação, executa o caso de uso [Detalhar Jogador](UC-Jogador-Detalhar).

#### A04 - Atribuir Permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Permissão* em um dos registros da listagem de jogadores. O sistema, recebendo essa ação, executa o caso de uso [Atribuir Permissão](UC-Atribuir-Permissao).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhuma informação encontrada_, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o gerenciamento dos jogadores e disponibiliza suas informações para os casos de uso [Criar Jogador](UC-Jogador-Criar), [Alterar Jogador](UC-Jogador-Alterar) e [Detalhar Jogador](UC-Jogador-Detalhar).

## Regras do Negócio

1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por jogadores.

[a01]: UC-Gerenciar-Jogador#a01---criar-jogador
[a02]: UC-Gerenciar-Jogador#a02---alterar-jogador
[a03]: UC-Gerenciar-Jogador#a03---detalhar-jogador

[e01]: UC-Gerenciar-Jogador#e01---sem-resultados