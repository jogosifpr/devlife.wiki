# Caso de uso - Alterar turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de alterar os dados de uma turma.

## Diagrama do Caso de Uso (UML)
![galactus.alterar.turma](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Alterar-Turma.png)

## Atores Relacionados

1. Professor: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma) e ter acesso de alterar turma.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Alterar turma](UC-Gerenciar-Turma#a02---alterar-turma) no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados da turma que será alterado e apresenta a ficha de alteração da turma com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da turma* preenchido com seu código;</li><li>Um campo no formato texto com a legenda *Nome*, preenchido com seu nome; ([E01][e01])</li><li>Um campo no formato seleção com a legenda *Ano*, selecionado com seu ano; ([E02][e02])</li><li>Dois botões com as respectivas legendas:<ul><li>*Gravar*;</li><li>*Fechar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário altera os dados do campo *Nome*, *Ano* e aciona o botão **Gravar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Grava as informações no banco de dados; ([E03][e03])</li><li>Emite a mensagem: "Dados gravados com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).</li></ul></li></ul> |

### Fluxo Alternativo

#### A01 - Fechar

O fluxo alternativo inicia quando o usuário clica no botão *Fechar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

### Fluxo de exceção

#### E01 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E02 - Ano em branco

O sistema destaca o campo *Ano*, apresenta a mensagem: "O campo *Ano* não foi selecionado!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E03 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao gravar os dados da turma!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário alterar os dados de uma turma, e disponibiliza suas informações para seleção no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 55 caracteres;
1. O campo *Ano* aceita somente números inteiros;

[a01]: UC-Turma-Alterar#a01---fechar

[e01]: UC-Turma-Alterar#e01---nome-em-branco
[e02]: UC-Turma-Alterar#e02---ano-em-branco
[e03]: UC-Turma-Alterar#e03---falha-ao-gravar