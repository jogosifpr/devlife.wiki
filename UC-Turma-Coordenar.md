# Caso de uso - Coordenar turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de coordenar uma turma com base no cadastro do sistema, e que serão utilizados no gerenciamento da turma.

## Diagrama do Caso de Uso (UML)
![galactus.turma.coordenar](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/5.5_coordenar_turma.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de gerenciamento.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Coordenar turma](UC-Gerenciar-Turma#a05---coordenar-turma) no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de listagem de usuários na turma com os seguintes componentes: <ul><li>Botão com a legenda _Matricular usuário_; ([A01][a01])</li><li>Botão com a legenda _Editar turma_; ([A02][a02])</li><li>Botão com a legenda _Estatística da turma_; ([A03][a03])</li><li>Botão com a legenda _Voltar_; ([A04][a04])</li><li>Campo no formato texto com a legenda *Informar dados do usuário*;</li><li>Botão com a legenda *Buscar*;</li><li>Uma tabela com as seguintes colunas: <ul><li>Código;</li><li>Nome;</li><li>Bloqueado?;</li><li>Operações.</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Informar dados do usuário* com o que deseja e aciona o botão **Buscar**. | |
| | **F4.** O sistema, recebendo essa ação, atualiza a tabela com a lista de turmas contendo, para cada linha encontrada ([E01][e01]) de acordo com o valor do campo de pesquisa, as seguintes informações: <ul><li>Código;</li><li>Bloqueado?;</li><li>Três botões com as respectivas legendas:<ul><li>_Detalhar_; ([A05][a05])</li><li>_Desmatricular_; ([A06][a06])</li><li>_Estatística_; ([A07][a07])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Matricular usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Cadastrar Turma*. O sistema, recebendo essa ação, executa o caso de uso [Matricular Turma](UC-Turma-Matricular).

#### A02 - Editar turma

O fluxo alternativo inicia quando o usuário aciona o botão *Editar* em um dos registros da listagem de turmas. O sistema, recebendo essa ação, executa o caso de uso [Editar Turma](UC-Turma-Editar).

#### A03 - Estatística da turma

O fluxo alternativo inicia quando o usuário aciona o botão *Estatística da turma*. O sistema, recebendo essa ação, demostra os gráficos representados nos casos de usos [Exibir Desempenho](UC-Exibir-Desempenho), [Exibir Comportamento](UC-Exibir-Comportamento), [Exibir Influência na Sociedade](UC-Exibir-Influencia-Sociedade), [Exibir Conclusão do Jogo](UC-Exibir-Conclusao-Jogo) relacionados a todos os usuários matriculados na turma, além de permitir relacionar outras turmas na estatística da turma.

#### A04 - Voltar

O fluxo alternativo inicia quando o usuário aciona o botão *Voltar*. O sistema, recebendo essa ação, executa o caso de uso [Gerenciar Turma](UC-Turma-Gerenciar).

#### A05 - Detalhar usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Detalhar* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, executa o caso de uso [Detalhar Usuário](UC-Turma-Usuário).

#### A01 - Desmatricular usuário

Esse fluxo alternativo descreve os passos para simular uma tela de desmatricular. Em seguida finaliza este fluxo alternativo.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O fluxo alternativo inicia após o usuário executar o caso de uso [Coordenar Turma](UC-Gerenciar-Turma#a05---coordenar-turma) e acionar o botão Desmatricular. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de desmatricula da turma com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação do usuário* preenchido com seu código;</li><li>Uma mensagem para confirmar a desmatricula;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirmar*;</li><li>*Cancelar*. ([A08][a08])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão **Confirmar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Remove o relacionamento do usuário de acordo com código da turma; ([E02][e02])</li><li>Emite a mensagem: "Desmatricula realizada com sucesso!";</li><li>Atualiza os registros da tabela de usuários na turma;</li><li>Retorna ao caso de uso [Coordenar Turma](UC-Turma-Coordenar).</li></ul>  |

#### A07 - Estatística do usuário

O fluxo alternativo inicia quando o usuário aciona o botão *Estatística* em um dos registros da listagem de usuários. O sistema, recebendo essa ação, demostra os gráficos representados nos casos de usos [Exibir Desempenho](UC-Exibir-Desempenho), [Exibir Comportamento](UC-Exibir-Comportamento) e [Exibir Influência na Sociedade](UC-Exibir-Influencia-Sociedade), conforme o registro do usuário selecionado.

#### A08 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Coordenar Turma](UC-Turma-Coordenar).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, atualiza a tabela com a informação: _Nenhum registro encontrado_, e retorna para o fluxo alternativo.

#### E02 - Falha ao desmatricular

O sistema apresenta a mensagem: "Falha ao realizar desmatricula na turma!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar o coordenação de uma turma e disponibiliza suas informações para análise e controle de usuários.

## Regras do Negócio

1. O sistema deve desconsiderar letras maiúsculas ou minúsculas na busca por usuários.

[a01]: UC-Gerenciar-Coordenar#a01---matricular-usuário
[a02]: UC-Gerenciar-Coordenar#a02---editar-turma
[a03]: UC-Gerenciar-Coordenar#a03---gráficos-da-turma
[a04]: UC-Gerenciar-Coordenar#a04---voltar
[a05]: UC-Gerenciar-Coordenar#a05---detalhar-usuário
[a06]: UC-Gerenciar-Coordenar#a06---desmatricular-usuário
[a07]: UC-Gerenciar-Coordenar#a07---estatística-do-usuário
[a08]: UC-Gerenciar-Coordenar#a08---cancelar

[e01]: UC-Gerenciar-Coordenar#e01---sem-resultados
[e02]: UC-Gerenciar-Coordenar#e02---falha-ao-desmatricular