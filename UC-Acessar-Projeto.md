# Caso de uso - Acessar projeto
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de acessar projeto. Essa funcionalidade é composta por controle de projetos do jogo.

## Diagrama do Caso de Uso (UML)
![devlife.acessar.projeto](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/5.1_acessar_projeto.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar na cena do computador, e ter executado o caso de uso [Acessar Computador](UC-Acessar-Computador).

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o ícone de computador no caso de uso [Acessar Computador](UC-Acessar-Computador). |  |
| | **F2.** O sistema, recebendo essa ação, apresenta uma tela com os seguintes componentes: ([E01][e01])<ul><li>Ícone para cada projeto;</li><li>Nome do projeto;</li><li>Quantidade de turnos para concluir;</li><li>Barra de progresso;</li><li>Botão com ícone de trabalhar; ([A01][a01])</li><li>Botão com ícone de desligar; ([A02][a02])</li><li>Botão com ícone de fechar. ([A03][a03])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Trabalhar

Esse fluxo alternativo descreve os passos para simular ação de trabalhar no projeto. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o ícone de trabalhar, no caso de uso [Acessar Projeto](UC-Acessar-Projeto). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Aumenta o progresso;</li><li>Diminui um turno para entrega;</li><li>Diminui um ponto de energia do jogador;</li><li>Altera para o próximo período do dia;</li><li>Verifica se o projeto chegou no nível de progresso 100%, para receber o pagamento pelo trabalho e gerar uma nova notícia no navegador.</li></ul> Em seguida finaliza este caso de uso. |

#### A02 - Desligar computador

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de desligar. Então, o sistema realiza a troca da cena do computador para casa, desbloqueio do personagem e a restauração dos objetos que fazem parte da casa, em seguida, finaliza este caso de uso.

#### A03 - Fechar

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de fechar. Então, o sistema remove a tela de acesso ao projeto, em seguida, encerra este caso de uso e retorna para o caso de uso [Acessar Computador](UC-Acessar-Computador).

### Fluxo de exceção

#### E01 - Nenhum conteúdo disponível

O sistema, ao identificar a inexistência de projetos, apresenta a tela com a lista de projetos em branco.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar acesso aos projetos e disponibilizar as informações para o caso de uso [Trabalhar](UC-Trabalhar).

## Regras do Negócio

1. O sistema não deve permitir interação de projetos superior à 100%.
1. O sistema não deve permitir informações incompletas na tela de acesso ao projeto.
1. Após realizar ação de trabalhar, o sistema deve aumentar o progresso do projeto em 20%.

[a01]: UC-Acessar-Projeto#a01---trabalhar
[a02]: UC-Acessar-Projeto#a02---desligar-computador
[a03]: UC-Acessar-Projeto#a03---fechar

[e01]: UC-Acessar-Projeto#e01---nenhum-conteúdo-disponível