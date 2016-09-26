# Caso de uso - Login de autenticação
- - - - 
## Descrição

Este caso de uso tem a finalidade de realizar login de autenticação no sistema, no qual é identificado o usuário no sistema para liberar o seu devido acesso.

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário deve acessar a página do sistema.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário acessa a pagina do sistema pela primeira vez. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de login contendo:<ul><li>Um campo no formato texto, com a legenda E-mail; </li><li>Um campo no formato texto, com a legenda Senha;</li><li>Dois botões com a seguinte leegenda:<ul><li>Entrar; ([E01][e01])</li><li>Inscrição. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo e-mail e senha, em seguida, aciona o botão *Entrar*. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica se o e-mail e senha existe no banco de dados;</li><li>Verifica o tipo de acesso ao sistema;</li><li>Libera acesso para tela inicial do jogador autenticado.</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Inscrição

O fluxo alternativo inicia quando o usuário aciona o botão *Maximizar*. O sistema, recebendo essa ação, altera a tela do jogo para modo fullscreen, e retorna para o caso de uso [Jogar](UC-Jogar).

### Fluxo de exceção

#### E01 - Falha de acesso

O sistema, ao identificar a falha ao realizar acesso no sistema, é realizado o bloqueio e apresenta a mensagem: "Falha ao realizar acesso!", e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador iniciar seu acesso ao sistema e disponibiliza suas informações para os casos de uso [Jogar](UC-Jogar), [Visualizar Estatística](UC-Visualizar-Estatistica), [Gerenciar Turma](UC-Gerenciar-Turma), [Gerenciar Jogador](UC-Gerenciar-Jogador) e [Atualizar Perfil](UC-Atualizar-Perfil).

## Regras do Negócio

1. O sistema deve controle o acesso dos jogadores para visualização, criação, exclusão e alteração.

[a01]: UC-Login#a01---maximizar

[e01]: UC-Login#e01---falha-de-acesso