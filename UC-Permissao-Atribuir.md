# Caso de uso - Atribuir permissão
- - - - 
## Descrição

Este caso de uso tem a finalidade de realizar a atribuição de uma permissão.

## Diagrama do Caso de Uso (UML)
![galactus.atribuir.permissao](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.4_atribuir_permissao.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissão) e ter acesso de atribuir permissão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Atribuir Permissão](UC-Gerenciar-Permissao#a04---atribuir-permissao) no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de atribuição da permissão com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação do usuário* preenchido com seu código;</li><li>Um campo no formato seleção, com a legenda *Permissão*;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirmar*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário seleciona o campo *Permissão* e aciona o botão *Confirmar*. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Registra o relacionamento do usuário de acordo com código da permissão; ([E01][e01])</li><li>Emite a mensagem: "Permissão realizado com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).</li></ul>  |

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

### Fluxo de exceção

#### E01 - Falha ao atribuir

O sistema apresenta a mensagem: "Falha ao realizar atribuição de permissão!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar atribuição de uma permissão, no qual será tratado pela sistema seus respectivos acessos.

## Regras do Negócio

1. O sistema não deve permitir que o usuário tenha vínculo com mais de uma permissão.

[a01]: UC-Permissao-Atribuir#a01---cancelar

[e01]: UC-Permissao-Atribuir#e01---falha-ao-atribuir