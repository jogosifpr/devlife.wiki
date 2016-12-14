# Caso de uso - Matricular turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de realizar a matrícula de uma turma.

## Diagrama do Caso de Uso (UML)
![galactus.matricular.turma](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/5.6_matricular_turma.png)

## Atores Relacionados

1. Aluno: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma) e ter acesso de matricular-se em turma.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Matricular Turma](UC-Gerenciar-Turma#a06---matricular-turma) no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de matrícula da turma com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da turma* preenchido com seu código;</li><li>Um campo no formato texto, com a legenda *Senha de acesso*;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirmar*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Serial* e aciona o botão **Confirmar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Registra o relacionamento do usuário de acordo com código da turma; ([E01][e01]) ([E02][e02])</li><li>Emite a mensagem: "Matrícula realizada com sucesso!";</li><li>Habilita uma nova operação Desmatricular; ([A02][a02])</li><li>Retorna ao caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).</li></ul>  |

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

#### A02 - Desmatricular

Esse fluxo alternativo descreve os passos para simular uma tela de desmatricular. Em seguida finaliza este fluxo alternativo.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O fluxo alternativo inicia após o usuário executar o caso de uso [Matricular Turma](UC-Gerenciar-Turma#a06---matricular-turma) e acionar o botão Desmatricular. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de desmatricula da turma com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da turma* preenchido com seu código;</li><li>Uma mensagem para confirmar a desmatricula;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirmar*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão **Confirmar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Remove o relacionamento do usuário de acordo com código da turma; ([E03][e03])</li><li>Emite a mensagem: "Desmatricula realizada com sucesso!";</li><li>Habilita uma nova operação Matricular;</li><li>Retorna ao caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).</li></ul>  |

### Fluxo de exceção

#### E01 - Falha ao matricular

O sistema apresenta a mensagem: "Falha ao realizar matrícula na turma!".

#### E02 - Não é possível matricular

O sistema apresenta a mensagem: "Não é possível realizar a matrícula, porque você contém outra matrícula no momento!", e retorna para o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

#### E03 - Falha ao desmatricular

O sistema apresenta a mensagem: "Falha ao realizar desmatricula na turma!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar matrícula/desmatricula de uma turma.

## Regras do Negócio

1. O sistema não deve permitir que o jogador tenha vínculo com mais de uma turma.

[a01]: UC-Turma-Matricular#a01---cancelar
[a02]: UC-Turma-Matricular#a02---desmatricular

[e01]: UC-Turma-Matricular#e01---falha-ao-matricular
[e02]: UC-Turma-Matricular#e02---não-é-possível-matricular
[e03]: UC-Turma-Matricular#e03---falha-ao-desmatricular