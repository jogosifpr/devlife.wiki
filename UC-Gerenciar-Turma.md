# Caso de uso - Gerenciar turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar as turmas com base no cadastro do sistema, e que serão utilizados no gerenciamento das turmas.

## Diagrama do Caso de Uso (UML)
![galactus.gerenciar.turma](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/5.0_gerenciar_turma.png)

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
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Turmas** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de turma com os seguintes componentes: <ul><li>Um botão com a legenda _Cadastrar Turma_ para incluir uma turma; ([A01][a01])</li><li>Um campo no formato texto com a legenda *Informar dados da turma*;</li><li>Um botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Nome;</li><li>Ano;</li><li>Alunos;</li><li>Bloqueado?;</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Informar dados da turma* com os dados que deseja e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de turmas contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Nome;</li><li>Ano;</li><li>Alunos;</li><li>Bloqueado?;</li><li>Quatro botões com as respectivas legendas:<ul><li>_Editar_; ([A02][a02])</li><li>_Excluir_; ([A03][a03])</li><li>_Bloquear_; ([A04][a04])</li><li></li>_Coordenar_; ([A05][a05])<li>_Matricular_. ([A06][a06])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Cadastrar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Cadastrar Turma*. O sistema, recebendo essa ação, executa o caso de uso [Cadastrar Turma](UC-Turma-Cadastrar).

#### A02 - Editar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Editar* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Editar Turma](UC-Turma-Editar).

#### A03 - Excluir turma

O fluxo alternativo inicia quando o usuário aciona o botão *Excluir* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Excluir Turma](UC-Turma-Excluir).

#### A04 - Bloquear turma

O fluxo alternativo inicia quando o usuário aciona o botão *Bloquear* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Bloquear Turma](UC-Turma-Bloquear).

#### A05 - Coordenar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Matricular* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Coordenar Turma](UC-Turma-Coordenar).

#### A06 - Matricular turma

O fluxo alternativo inicia quando o usuário aciona o botão *Matricular* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Matricular Turma](UC-Turma-Matricular).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhum registro encontrado_, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o gerenciamento de turmas e disponibiliza suas informações para os casos de uso [Cadastrar Turma](UC-Turma-Cadastrar), [Editar Turma](UC-Turma-Editar), [Bloquear Turma](UC-Turma-Bloquear ), [Coordenar Turma](UC-Turma-Coordenar) e [Matricular Turma](UC-Turma-Matricular).

## Regras do Negócio

1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por turmas.

[a01]: UC-Gerenciar-Turma#a01---cadastrar-turma
[a02]: UC-Gerenciar-Turma#a02---editar-turma
[a03]: UC-Gerenciar-Turma#a03---excluir-turma
[a04]: UC-Gerenciar-Turma#a04---bloquear-turma
[a05]: UC-Gerenciar-Turma#a05---coordenar-turma
[a06]: UC-Gerenciar-Turma#a06---matricular-turma

[e01]: UC-Gerenciar-Turma#e01---sem-resultados