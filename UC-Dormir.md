# Caso de uso - Ação de dormir
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de dormir. Essa funcionalidade é composta por controle de status do dia, envio de dados via webservice e restauração dos pontos de energia do jogador.

## Diagrama do Caso de Uso (UML)
![devlife.dormir](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/3_dormir.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.
2. Webservice: ator responsável por enviar os dados relacionados ao comportamento e desempenho do jogador.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar com seu controle desbloqueado, estar dentro do campo de colisão da cama, e ter executado ação da tecla space/espaço.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o caso de uso [Dormir](UC-Dormir). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Bloqueio dos movimentos do jogador;</li><li>Inicia animação de transição de período do tempo, durante o processo da animação é realizado: <ul><li>Troca do perído do relógio; ([A01][a01])</li><li>Realiza o envio dos dados do comportamento e desempenho do jogador via webservice para aplicação Galactus. ([A02][a02])</li></ul></li><li>Restaura os pontos de energia do jogador;</li></ul> Após o fim da animação de transição de período é realizado o desbloqueio dos movimentos do jogador, em seguida, é finalizado este caso de uso. |

### Fluxo Alternativo

#### A01 - Relógio

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** Esse fluxo alternativo inicia quando o jogador aciona o caso de uso [Dormir](UC-Dormir), e o sistema está processando animação de transição de período do tempo.| |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica qual período o jogo se encontra, sendo eles:<ul><li>**Manhã**;</li><li>**Tarde**;</li><li>**Noite**;</li><li>**Madrugada**.</li></ul></li><li>Realiza transição para o próximo período no relógio, de forma sequencial;</li><li>Atualiza o relógio.</li></ul> Em seguida finaliza este caso de uso. |

#### A02 - Webservice

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** Esse fluxo alternativo inicia quando o jogador aciona o caso de uso [Dormir](UC-Dormir), e o sistema está processando animação de transição de período do tempo.| |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica se período o jogo é madrugada, no qual é realizado transição de um dia para outro;</li><li>Realiza o envio dos dados via webservice; ([E01][e01])</li><li>Reinicia as informações coletadas para o próximo envio.</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo de exceção

#### E01 - Sem conexão com aplicação

O sistema, ao identificar a inexistência de conectividade com aplicação Galactus, desconsidera os dados enviados, em seguida, retorna para o caso de uso.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar ação de dormir, restaurando seus pontos de energia, e realizar o envio das informações coletadas pelo webservice ao longo de cada dia do jogo.

## Fluxo de status da transição do tempo

![uc.status.dormir](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Status/dormir.png)

1. **Manhã**: É o status inicial do dia.
1. **Tarde**: É o status definido quando o dia está em no segundo período.
1. **Noite**: É o status definido quando o dia está no terceiro período.
1. **Madrugada**: É o status final do dia.

## Regras do Negócio

1. O sistema deve considerar um ciclo do dia, a transição do período da **Manhã**, **Tarde**, **Noite** e **Madrugada**.
1. O sistema deve permitir o envio de dados via webservice, somente quando houver transição de um dia para outro.
1. O sistema deve incrementar o dia, após realizar um ciclo do dia.
1. O envio dos dados por webservice deve ser utilizado como referência o [documento de integração][webservice].

[a01]: UC-Dormir#a01---relógio
[a02]: UC-Dormir#a02---webservice

[e01]: UC-Dormir#e01---sem-conexão-com-aplicação

[webservice]: https://github.com/jogosifpr/devlife/wiki/webservice-unity