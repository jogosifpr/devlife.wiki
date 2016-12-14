# Caso de uso - Pagar dívida
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de pagar dívida. Essa funcionalidade é composta por controle de despesas que são atribuídas ao jogador.

## Diagrama do Caso de Uso (UML)
![devlife.pagar.divida](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/4_pagar_divida.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar com seu controle desbloqueado, estar dentro do campo de colisão da dívida, e ter executado ação da tecla TAB.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o caso de uso [Pagar Dívida](UC-Pagar-Divida). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Bloqueio dos movimentos do jogador;</li><li>Verifica se existe dívidas que foram pagas; ([A01][a01])</li><li>Apresenta a tela de dívidas, contendo uma lista dupla de despesas, sobrepondo a tela do jogo, com os seguintes componentes:<ul><li>Título para cada lista com a legenda **À pagar** e **Antigas**;</li><li>Nome da dívida;</li><li>Valor da dívida;</li><li>Caixa de marcação;</li><li>Valor total das dívidas;</li><li>Botão com a legenda **Pagar**.</li></ul></li></ul> |
| **F3.** O jogador marca as dívidas que deseja e aciona o botão **Pagar**. |  |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera caixa de marcação como paga;</li><li>Desconta o dinheiro do jogador pelo valor total das dívidas  que foram marcadas na lista. ([E01][e01])</li></ul> |
| **F5.** O jogador aciona a tecla TAB. |  |
| | **F6.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Desbloqueio dos movimentos do jogador;</li><li>Remove a tela de dívidas.</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Carregar dívidas

Esse fluxo alternativo inicia quando o sistema identifica que existem dívidas que foram pagas. Então, o sistema realiza o carregamento prévio das despesas para apresentação da tela de dívidas, em seguida, retorna para o caso de uso.

### Fluxo de exceção

#### E01 - Sem dinheiro

O sistema, ao identificar a insuficiência de dinheiro, realiza o bloqueio do pagamento, em seguida, retorna para o caso de uso.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar pagamento das dívidas, desta forma, evitando o endividamento do jogador, e a consequência do game over.

## Regras do Negócio

1. O sistema deve gerar uma nova lista de dívidas a cada 15 dias do jogo.
1. O sistema deve gerar o game over, após o número de dívidas atrasadas ser maior que 10.
1. O sistema não deve permitir que o jogador realize o pagamento de uma dívida sem possuir dinheiro suficiente.

[a01]: UC-Pagar-Divida#a01---carregar-dívidas

[e01]: UC-Pagar-Divida#e01---sem-dinheiro