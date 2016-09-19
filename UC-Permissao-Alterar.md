# Caso de uso - Alterar permissão
- - - - 
## Descrição

Este caso de uso tem a finalidade de alterar os dados de uma permissão.

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao) e ter acesso de alterar permissão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Alterar permissão](UC-Gerenciar-Permissao#a02---alterar-permissão) no caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados da permissão que será alterado e apresenta a ficha de alteração da permissão com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da permissão* preenchido com seu código;</li><li>Um campo no formato texto com a legenda *Nome*, preenchido com seu nome; ([E01][e01])</li><li>Dois botões com as respectivas legendas:<ul><li>*Gravar*;</li><li>*Fechar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário altera os dados do campo *Nome* e aciona o botão **Gravar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Grava as informações no banco de dados; ([E02][e02])</li><li>Emite a mensagem: "Dados gravados com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).</li></ul></li></ul> |

### Fluxo Alternativo

#### A01 - Fechar

O fluxo alternativo inicia quando o usuário clica no botão *Fechar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).

### Fluxo de exceção

#### E01 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E02 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao gravar os dados da permissão!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário alterar os dados de uma permissão, e disponibiliza suas informações para seleção no caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissão).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 15 caracteres;

[a01]: UC-Permissao-Alterar#a01---fechar

[e01]: UC-Permissao-Alterar#e01---nome-em-branco
[e02]: UC-Permissao-Alterar#e02---falha-ao-gravar