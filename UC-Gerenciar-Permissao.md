# Caso de uso - Gerenciar permissão
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar as permissões com base no cadastro do sistema, e que serão utilizados na administração de acesso dos jogadores.

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização dos dados de permissões.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Permissão** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de permissão com os seguintes componentes: <ul><li>Um botão com a legenda _Novo_ para Criar uma permissão; ([A01][a01])</li><li>Um campo no formato texto com a legenda *Nome*;</li><li>Um botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Permissão;</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome* com os dados da permissão que deseja buscar e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de permissões contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Nome;</li><li>Três botões com as respectivas legendas:<ul><li>_Alterar_; ([A02][a02])</li><li>_Excluir_; ([A03][a03])</li><li>_Atribuir_. ([A04][a04])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Criar permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Novo*. O sistema, recebendo essa ação, executa o caso de uso [Criar Permissão](UC-Permissao-Criar).

#### A02 - Alterar permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Alterar* em um dos registros da listagem de permissões. O sistema, recebendo essa ação, executa o caso de uso [Alterar Permissão](UC-Permissao-Alterar).

#### A03 - Excluir permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Excluir* em um dos registros da listagem de permissões. O sistema, recebendo essa ação, executa o caso de uso [Excluir Permissão](UC-Permissao-Excluir).

#### A04 - Atribuir permissão

O fluxo alternativo inicia quando o usuário aciona o botão *Atribuir* em um dos registros da listagem de permissões. O sistema, recebendo essa ação, executa o caso de uso [Atribuir Permissão](UC-Permissao-Atribuir).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhuma informação encontrada_, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o gerenciamento de permissões e disponibiliza suas informações para os casos de uso [Criar Permissão](UC-Permissao-Criar), [Alterar Permissão](UC-Permissao-Alterar) e [Atribuir Permissão](UC-Permissao-Atribuir).

## Regras do Negócio

1. O cadastro de base é classificado por **Administrador**, **Professor**, **Aluno**.
1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por permissões.

[a01]: UC-Gerenciar-Permissao#a01---criar-permissão
[a02]: UC-Gerenciar-Permissao#a02---alterar-permissão
[a03]: UC-Gerenciar-Permissao#a03---excluir-permissão
[a04]: UC-Gerenciar-Permissao#a04---atribuir-permissão

[e01]: UC-Gerenciar-Permissao#e01---sem-resultados