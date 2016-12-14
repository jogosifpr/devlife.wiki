# Caso de uso - Bloquear usuário
- - - - 
## Descrição

Este caso de uso tem a finalidade de bloquear a utilização de um usuário no sistema.

## Diagrama do Caso de Uso (UML)
![galactus.atribuir.permissao](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.3_bloquear_usuario.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario) e ter acesso de bloqueio.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Bloquear Usuário](UC-Gerenciar-Usuário#a03---bloquear-usuário) no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, o usuário que será bloqueada e apresenta a ficha de confirmação do bloqueio com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação do usuário* preenchido com seu código;</li><li>Uma mensagem para confimar o bloqueio;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirma*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão **Confirma**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera na base de dados o status do usuário para **Bloqueado**; ([E01][e01])</li><li>Atualiza a linha da tabela, no qual o registro foi bloqueado atualizando seu status;</li><li>Habilita uma nova operação **Desbloquear**; ([A02][a02])</li><li>Retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).</li></ul>  |

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

#### A01 - Desbloquear

Esse fluxo alternativo descreve os passos para simular uma tela de desbloqueio. Em seguida finaliza este fluxo alternativo.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O fluxo alternativo inicia após o usuário executar o caso de uso [Bloquear Usuário](UC-Gerenciar-Usuario#a03---bloquear-usuário) e acionar o botão **Desbloquear**. | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, o usuário que será desbloqueada e apresenta a ficha de confirmação de desbloqueio com os seguintes componentes: <ul><li>Um campo no formato oculto para *Identificação da usuário* preenchido com seu código;</li><li>Uma mensagem para confimar o desbloqueio;</li><li>Dois botões com as respectivas legendas:<ul><li>*Confirma*;</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário aciona o botão **Confirma**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera na base de dados o status do usuário para **Desbloqueado**; ([E02][e02])</li><li>Atualiza a linha da tabela, no qual o registro foi desbloqueado atualizando seu status;</li><li>Habilita uma nova operação **Bloquear**; ([A02][a02])</li><li>Retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).</li></ul>  |

### Fluxo de exceção

#### E01 - Falha ao bloquear

O sistema apresenta a mensagem: "Falha ao bloquear o usuário!".

#### E02 - Falha ao desbloquear

O sistema apresenta a mensagem: "Falha ao desbloquear o usuário!".

## Pós-Condição

A conclusão deste caso de uso permite bloquear e desbloquear um usuário para o gerencimento do sistema.

## Regras do Negócio

1. O sistema somente deve considerar o status **Bloqueado** e **Desbloqueado**.

[a01]: UC-Usuario-Bloquear#a01---cancelar
[a02]: UC-Usuario-Bloquear#a01---desbloquear

[e01]: UC-Usuario-Bloquear#e01---falha-ao-bloquear
[e02]: UC-Usuario-Bloquear#e02---falha-ao-desbloquear