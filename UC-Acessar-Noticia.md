# Caso de uso - Acessar notícia
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de acessar notícia. Essa funcionalidade é composta por controle de notícias do jogo.

## Diagrama do Caso de Uso (UML)
![devlife.acessar.noticia](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/5.2_acessar_noticia.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar na cena do computador, e ter executado o caso de uso [Acessar Computador](UC-Acessar-Computador).

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o ícone de navegador no caso de uso [Acessar Computador](UC-Acessar-Computador). |  |
| | **F2.** O sistema, recebendo essa ação, apresenta uma tela contendo uma lista de notícias com os seguintes componentes: ([E01][e01])<ul><li>Título da notícia;</li><li>Texto da notícia;</li><li>Imagem ilustrativa;</li><li>Barra de rolagem para auxiliar na visualização das notícias;</li><li>Botão com ícone de fechar; ([A01][a01])</li><li>Botão com ícone de desligar. ([A02][a02])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Fechar

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de fechar. Então, o sistema remove a tela de acesso as notícias, em seguida, encerra este caso de uso e retorna para o caso de uso [Acessar Computador](UC-Acessar-Computador).

#### A02 - Desligar computador

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de desligar. Então, o sistema realiza a troca da cena do computador para casa, desbloqueio do personagem e a restauração dos objetos que fazem parte da casa, em seguida, finaliza este caso de uso.

### Fluxo de exceção

#### E01 - Nenhum conteúdo disponível

O sistema, ao identificar a inexistência de notícias, apresenta a tela com a lista de notícias em branco.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar acesso as notícias para leitura ao longo do jogo.

## Regras do Negócio

1. O sistema não deve permitir informações incompletas na tela de acesso as notícias.
1. O sistema deve inserir uma nova notícia após concluir um projeto na estação de trabalho.
1. O sistema deve inserir uma nova notícia após passar um dia caso o projeto foi recusado pelo jogador.
1. O sistema deve remover a notícia para consulta após ultrapassar 5 dias, desde a sua instância no navegador.

[a01]: UC-Acessar-Noticia#a01---fechar
[a02]: UC-Acessar-Noticia#a02---desligar-computador

[e01]: UC-Acessar-Noticia#e01---nenhum-conteúdo-disponível