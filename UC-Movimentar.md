# Caso de uso - Movimento do jogador
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de movimentar. Essa funcionalidade é composta por controle de execução de animações e deslocamento do jogador.

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar com seu controle desbloqueado, e ter executado ação da pressionar a tecla de movimento.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| F1. O caso de uso inicia quando o jogador aciona o caso de uso [Movimentar](UC-Movimentar), pressionando as teclas para esquerda(a) ou direita(d). |  |
| | F2. O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Posiciona a direção do movimento, de acordo com a solicitação(direita ou esquerda);<li>Altera animação de estado parado para movimento;</li><li>Desloca o jogador para o ponto a que está sendo direcionado;</li><li>Reinicia o contador de inatividade.</li></ul> |
| F3. O jogador para de pressionar a tecla movimento. |  |
| | F4. O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera animação de estado movimento para parado;</li><li>Inicia o contador de inatividade.</li></ul> Em seguida finaliza este caso de uso |

### Fluxo Alternativo

#### A01 - Inatividade

Esse fluxo alternativo inicia quando o sistema identifica que jogador se encontra ausente, é alterado animação de estado parado para inativo, sendo possível alteração da animação a qualquer momento que for realizado uma interação, caso contrario, ao fim da animação de inatividade é retornado para animação parado, e por fim, retorna para o caso de uso.

### Fluxo de exceção

#### E01 - Parede

O sistema, ao identificar a existência de uma parede, realiza o bloqueio do deslocamento do jogador, em seguida, retorna para o caso de uso.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar deslocamento pelo no jogo, no qual possui uma animação direcionada para a movimentação.

## Regras do Negócio

1. O sistema não deve permitir que o jogador ultrapasse as paredes do jogo.
1. O sistema não deve permitir que seja executado mais de uma animação simultaneamente.

[a01]: UC-Movimentar#a01-inatividade

[e01]: UC-Movimentar#e01-parede