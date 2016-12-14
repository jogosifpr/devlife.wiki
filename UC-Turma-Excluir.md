# Caso de uso - Excluir turma
- - - - 
## Descrição

Este caso de uso tem a finalidade de excluir os dados de uma turma.

## Diagrama do Caso de Uso (UML)
![galactus.excluir.turma](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/5.3_excluir_turma.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma) e ter acesso de exclusão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Excluir Turma](UC-Gerenciar-Turma#a03---excluir-turma) no caso de uso [Gerenciar Turma](UC-Gerenciar-Turma). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados da turma que será excluido e apresenta a ficha de confirmação da exclusão da turma com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da turma* preenchido com seu código;</li><li>Uma mensagem para confimar a exclusão;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirma*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão **Confirma**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Exclui os dados da turma; ([E01][e01]) ([E02][e02])</li><li>Emite a mensagem: "Dados excluídos com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).</li></ul>  |

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

### Fluxo de exceção

#### E01 - Falha ao excluir

O sistema apresenta a mensagem: "Falha ao excluir os dados da turma!".

#### E02 - Não é possível excluir

O sistema apresenta a mensagem: "Não é possível excluir os dados da turma, porque ele está sendo utilizado pelo sistema!", e retorna para o caso de uso [Gerenciar Turma](UC-Gerenciar-Turma).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário excluir dados de uma turma que não serão mais utilizados pelo sistema.

## Regras do Negócio

1. O sistema não deve realizar a exclusão de uma turma quando este tiver vínculo com um jogador.

[a01]: UC-Turma-Excluir#a01---cancelar

[e01]: UC-Turma-Excluir#e01---falha-ao-excluir
[e02]: UC-Turma-Excluir#e02---não-é-possível-excluir