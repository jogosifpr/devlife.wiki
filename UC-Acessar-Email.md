# Caso de uso - Acessar e-mail
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de acessar e-mail. Essa funcionalidade é composta por controle de e-mails do jogo.

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar na cena do computador, e ter executado o caso de uso [Acessar Computador](UC-Acessar-Computador).

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o ícone de e-mail no caso de uso [Acessar Computador](UC-Acessar-Computador). |  |
| | **F2.** O sistema, recebendo essa ação, apresenta uma tela contendo uma lista de e-mails com os seguintes componentes: ([E01][e01])<ul><li>Remetente e-mail;</li><li>Título do e-mail;</li><li>Dia do que foi enviado o e-mail;</li><li>Barra de rolagem para auxiliar na visualização dos e-mails;</li><li>Botão com ícone de fechar; ([A01][a01])</li><li>Botão com ícone de desligar. ([A02][a02])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Fechar

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de fechar. Então, o sistema remove a tela de acesso as notícias, em seguida, encerra este caso de uso e retorna para o caso de uso [Acessar Computador](UC-Acessar-Computador).

#### A02 - Desligar computador

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de desligar. Então, o sistema realiza a troca da cena do computador para casa, desbloqueio do personagem e a restauração dos objetos que fazem parte da casa, em seguida, finaliza este caso de uso.

### Fluxo de exceção

#### E01 - Nenhum conteúdo disponível

O sistema, ao identificar a inexistência de e-mails, apresenta a tela com a lista de e-mails em branco.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar acesso aos e-mails para leitura ao longo do jogo e disponibilizar as informações para o caso de uso [Escolher Projeto](UC-Escolher-Projeto).

## Regras do Negócio

1. O sistema deve gerar os e-mails uma vez por dia.
1. O sistema deve gerar os e-mails de forma aleatória.
1. O sistema não deve permitir informações incompletas na tela de acesso ao e-mail.

[a01]: UC-Acessar-Email#a01-desligar-computador
[A02]: UC-Acessar-Email#a02-fechar

[e01]: UC-Acessar-Email#e01-nenhum-conteudo-disponivel