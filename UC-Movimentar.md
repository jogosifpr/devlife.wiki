# Caso de uso - Movimento do jogador
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de movimentar. Essa funcionalidade é composta por controle de execução de animações e deslocamento do jogador.

## Diagrama do Caso de Uso (UML)
![devlife.movimento](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/2_movimentar.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar com seu controle desbloqueado, e ter executado ação de pressionar a tecla de movimento.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o caso de uso [Movimentar](UC-Movimentar), pressionando as teclas para esquerda(a) ou direita(d). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Posiciona a direção do movimento, de acordo com a solicitação(direita ou esquerda);<li>Altera animação de status parado para movimento;</li><li>Desloca o jogador para o ponto a que está sendo direcionado; ([E01][e01])</li><li>Reinicia o contador de inatividade.</li></ul> |
| **F3.** O jogador para de pressionar a tecla de movimento. |  |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera animação de status movimento para parado;</li><li>Inicia o contador de inatividade. ([A01][a01])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Inatividade

Esse fluxo alternativo inicia quando o sistema identifica que o jogador se encontra ausente, é alterado animação de status parado para inativo, sendo possível alteração da animação a qualquer momento que for realizado uma interação, caso contrario, ao fim da animação de inatividade é retornado para animação parado, e por fim, retorna para o caso de uso.

### Fluxo de exceção

#### E01 - Parede

O sistema, ao identificar a existência de uma parede, realiza o bloqueio do deslocamento do jogador, em seguida, retorna para o caso de uso.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar deslocamento pelo no jogo, no qual possui uma animação direcionada para a movimentação.

## Fluxo de status da movimentação

![uc.status.movimentar](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Status/movimentar.png)

1. **Parado**: É o status inicial do jogador. Ele é definido quando o jogo está sem interação.
1. **Movimento**: É o status definido quando a solicitação de movimento é atribuída ao jogador.
1. **Inativo**: É o status definido quando o jogador se encontra ausente no jogo.

## Regras do Negócio

1. O sistema não deve permitir que o jogador ultrapasse as paredes do jogo.
1. O sistema não deve permitir que seja executado mais de uma animação simultaneamente.
1. O sistema interpreta como jogador ausente quando ultrapassar 2 minutos de jogo sem interação.

[a01]: UC-Movimentar#a01---inatividade

[e01]: UC-Movimentar#e01---parede