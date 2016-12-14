# Caso de uso - Acessar computador
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de acessar computador. Essa funcionalidade é composta por controle de cenas do jogo.

## Diagrama do Caso de Uso (UML)
![devlife.acessar.computador](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/5.0_acessar_computador.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar com seu controle desbloqueado, estar dentro do campo de colisão do computador, e ter executado ação da tecla space/espaço.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o caso de uso [Acessar Computador](UC-Acessar-Computador). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Bloqueio dos movimentos do jogador;</li><li>Salva os objetos da cena da casa;</li><li>Troca a cena da casa para computador; ([E01][e01])</li><li>Apresenta a tela do computador, com os seguintes componentes:<ul><li>Ícone de e-mail, com a legenda **E-MAILS**; ([A01][a01])</li><li>Ícone de navegador, com a legenda **NAVEGADOR**; ([A02][a02])</li><li>Ícone de computador, com a legenda **ESTAÇÃO DE TRABALHO**; ([A03][a03])</li><li>Botão com ícone de desligar; ([A04][a04])</li><li>Barra de pontos de energia do jogador.</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Acessar e-mail

Esse fluxo alternativo inicia quando o jogador aciona o ícone de e-mail. O sistema, ao receber essa ação, encerra este caso de uso e executa o caso de uso [Acessar E-mail](UC-Acessar-Email).

#### A02 - Acessar navegador

Esse fluxo alternativo inicia quando o jogador aciona o ícone de navegador. O sistema, ao receber essa ação, encerra este caso de uso e executa o caso de uso [Acessar Notícia](UC-Acessar-Noticia).

#### A03 - Acessar projeto

Esse fluxo alternativo inicia quando o jogador aciona o ícone de computador. O sistema, ao receber essa ação, encerra este caso de uso e executa o caso de uso [Acessar Projeto](UC-Acessar-Projeto).

#### A04 - Desligar computador

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de desligar. Então, o sistema realiza a troca da cena do computador para casa, desbloqueio do personagem e a restauração dos objetos que fazem parte da casa, em seguida, finaliza este caso de uso.

### Fluxo de exceção

#### E01 - Acesso indisponível

O sistema, ao identificar a inexistência da cena do computador, permanece na cena da casa, em seguida, finaliza o caso de uso.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar acesso ao computador e disponibilizar as informações para o caso de uso [Acessar Projeto](UC-Acessar-Projeto), [Acessar Notícia](UC-Acessar-Noticia) e [Acessar E-mail](UC-Acessar-Email).

## Regras do Negócio

1. O sistema deve possuir apenas uma cena ativa no jogo.

[a01]: UC-Acessar-Computador#a01---acessar-e-mail
[a02]: UC-Acessar-Computador#a02---acessar-navegador
[a03]: UC-Acessar-Computador#a03---acessar-projeto
[a04]: UC-Acessar-Computador#a04---desligar-computador

[e01]: UC-Acessar-Computador#e01---acesso-indisponível