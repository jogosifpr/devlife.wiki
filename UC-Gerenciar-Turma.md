# Caso de uso - Gerenciar turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar as turmas com base no cadastro do sistema, e que serão utilizados na administração das turmas.

## Diagrama do Caso de Uso (UML)
![galactus.gerenciar.turma](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Gerenciar-Turma.png)

## Atores Relacionados

1. Professor: ator responsável por executar o caso de uso;
1. Aluno: ator secundários responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização dos dados de turmas.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Turma** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de turma com os seguintes componentes: <ul><li>Um botão com a legenda _Novo_ para Criar uma turma; ([A01][a01])</li><li>Um campo no formato texto com a legenda *Nome*;</li><li>Um botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Turma;</li><li>Serial;</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome* com os dados da turma que deseja buscar e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de turmas contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Nome;</li><li>Serial;</li><li>Três botões com as respectivas legendas:<ul><li>_Alterar_; ([A02][a02])</li><li>_Excluir_; ([A03][a03])</li><li>_Matricular_. ([A04][a04])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Criar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Novo*. O sistema, recebendo essa ação, executa o caso de uso [Criar Turma](UC-Turma-Criar).

#### A02 - Alterar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Alterar* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Alterar Turma](UC-Turma-Alterar).

#### A03 - Excluir turma

O fluxo alternativo inicia quando o usuário aciona o botão *Excluir* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Excluir Turma](UC-Turma-Excluir).

#### A04 - Matricular turma

O fluxo alternativo inicia quando o usuário aciona o botão *Matricular* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Matricular Turma](UC-Turma-Matricular).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhuma informação encontrada_, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o gerenciamento de turmas e disponibiliza suas informações para os casos de uso [Criar Turma](UC-Turma-Criar), [Alterar Turma](UC-Turma-Alterar), [Excluir Turma](UC-Turma-Excluir) e [Matricular Turma](UC-Turma-Matricular).

## Regras do Negócio

1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por turmas.

[a01]: UC-Gerenciar-Turma#a01---criar-turma
[a02]: UC-Gerenciar-Turma#a02---alterar-turma
[a03]: UC-Gerenciar-Turma#a03---excluir-turma
[a04]: UC-Gerenciar-Turma#a04---matricular-turma

[e01]: UC-Gerenciar-Turma#e01---sem-resultados