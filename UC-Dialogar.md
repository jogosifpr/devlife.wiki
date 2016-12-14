# Caso de uso - Diálogo entre os personagens
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de dialogar. Essa funcionalidade é composta por identificação do personagem e mensagem, de acordo com a leitura do arquivo XML contendo o diálogo.

## Diagrama do Caso de Uso (UML)
![devlife.dialogar](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/1_dialogar.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar dentro do campo de colisão de diálogo, e ter executado ação da tecla space/espaço.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o caso de uso [Dialogar](UC-Dialogar). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Bloqueio dos movimentos do jogador;</li><li>Leitura do diálogo definido no arquivo XML; ([E01][e01])</li><li>Apresenta os seguintes componentes:<ul><li>Uma caixa de diálogo semitransparente contendo:<ul><li>Ilustração do personagem;</li><li>Nome do personagem;</li><li>Mensagem do diálogo;</li><li>Um ícone de botão em animação do tipo space/espaço.</li></ul></li></ul></li></ul></li></ul> |
| **F3.** O jogador pressiona a tecla space/espaço, para seguir para próximo diálogo. |  |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica se existe próximo diálogo; ([A01][a01])</li><li>Verifica o tipo de diálogo que será apresentado na tela do jogo; ([A02][a02])</li><li>Atualiza a caixa de diálogo;</li><li>Apresenta as informações do diálogo definidas na leitura do arquivo XML.</li></ul> |

### Fluxo Alternativo

#### A01 - Finalizar diálogo

Esse fluxo alternativo inicia quando o sistema identifica que não existe diálogos disponíveis para continuação do caso de uso. Então, realiza o desbloqueio do controle do jogador, e por fim, remove a tela de diálogo.

#### A02 - Multidiálogo

Esse fluxo alternativo descreve os passos para simular uma tela de diálogo com opções de resposta. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** Esse fluxo alternativo inicia quando o jogador aciona o caso de uso [Dialogar](UC-Dialogar), e o sistema identifica que o tipo do diálogo é multidiálogo.| |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Apresenta os seguintes elementos:<ul><li>Ilustração do personagem;</li><li>Nome do personagem;</li><li>Três campos de texto contendo uma resposta distinta para ser selecionada;</li><li>Um botão com legenda **Voltar**. ([A03][a03])</li></ul></li><li>Apresenta a mensagem para o jogador: *Selecione a resposta utilizando o mouse para escolher*.</li></ul> |
| **F3.** O jogador seleciona o diálogo de resposta. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Atualiza a caixa de diálogo;</li><li>Apresenta as informações do diálogo, no qual foi definido na leitura do arquivo XML;</li></ul> Em seguida finaliza este caso de uso. |

#### A03 - Voltar

Esse fluxo alternativo inicia quando o jogador aciona o botão *Voltar* no fluxo alternativo ([A02][a02]). O sistema, ao receber essa ação, retorna para o diálogo anterior.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados no diálogo, realiza o desbloqueio do controle do jogador e encerra automaticamente a tela de diálogo, em seguida, retorna para o jogo.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar leitura do diálogo no jogo, no qual foi cadastrado previamente no sistema para disponibilizar suas informações ao longo do jogo.

## Regras do Negócio

1. O sistema deve realizar leitura de forma sequencial do id do dialogo, no qual foi definido no arquivo XML;
1. O sistema não deve permitir a exibição do diálogo com informações incompletas em relação a **Ilustração do personagem**, **Nome do personagem** e **Texto do diálogo**.

[a01]: UC-Dialogar#a01---finalizar-diálogo
[a02]: UC-Dialogar#a02---multidiálogo
[a03]: UC-Dialogar#a03---voltar

[e01]: UC-Dialogar#e01---sem-resultados