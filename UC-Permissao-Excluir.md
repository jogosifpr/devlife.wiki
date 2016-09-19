# Caso de uso - Excluir permissão
- - - - 
## Descrição

Este caso de uso tem a finalidade de excluir os dados de uma permissão.

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao) e ter acesso de excluir permissão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Excluir Permissão](UC-Gerenciar-Permissao#a03---excluir-permissão) no caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados da permissão que será alterado e apresenta a ficha de visualização da permissão com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da permissão* preenchido com seu código;</li><li>Um campo no formato texto, desabilitado, com a legenda *Nome*, preenchido com seu nome;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirma a exclusão?*;</li><li>*Fechar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão *Confirma a exclusão?*. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Exclui os dados da permissão; ([E01][e01]) ([E02][e02])</li><li>Emite a mensagem: "Dados excluídos com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).</li></ul>  |

### Fluxo Alternativo

#### A01 - Fechar

O fluxo alternativo inicia quando o usuário clica no botão *Fechar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).

### Fluxo de exceção

#### E01 - Falha ao excluir

O sistema apresenta a mensagem: "Falha ao excluir os dados da permissão!".

#### E02 - Não é possível excluir

O sistema apresenta a mensagem: "Não é possível excluir os dados da permissão, porque ele está sendo utilizado pelo sistema!", e retorna para o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário excluir dados de uma permissão que não serão mais utilizados pelo sistema.

## Regras do Negócio

1. O sistema não deve realizar a exclusão de uma permissão quando este tiver vínculo com um jogador.

[a01]: UC-Permissao-Excluir#a01---fechar

[e01]: UC-Permissao-Excluir#e01---falha-ao-excluir
[e02]: UC-Permissao-Excluir#e02---não-é-possível-excluir