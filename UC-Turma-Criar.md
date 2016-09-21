# Caso de uso - Criar turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de cadastrar uma turma e garantir que seus dados estejam corretos.

## Diagrama do Caso de Uso (UML)
![galactus.criar.turma](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Criar-Turma.png)

## Atores Relacionados

1. Professor: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma) e ter acesso de incluir turma.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Criar turma](UC-Gerenciar-Turma#a01---criar-turma) no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de cadastro da turma com os seguintes componentes: <ul><li>Um campo no formato texto com a legenda *Nome*; ([E01][e01])</li><li>Um campo no formato seleção com a legenda *Ano*; ([E02][e02])</li><li>Dois botões com as respectivas legendas:<ul><li>*Gravar*;</li><li>*Fechar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome*, seleciona o campo *Ano*, e aciona o botão **Gravar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Gera o código da turma;</li><li>Gera o serial da turma;</li><li>Grava as informações no banco de dados; ([E03][e03])</li><li>Emite a mensagem: "Dados gravados com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).</li></ul> |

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

A conclusão deste caso de uso permite ao usuário cadastrar uma nova turma e disponibiliza suas informações para seleção no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 55 caracteres;

[a01]: UC-Turma-Criar#a01---fechar

[e01]: UC-Turma-Criar#e01---nome-em-branco
[e02]: UC-Turma-Criar#e02---ano-em-branco
[e03]: UC-Turma-Criar#e03---falha-ao-gravar