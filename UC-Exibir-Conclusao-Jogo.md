# Caso de uso - Exibir Conclusão do Jogo
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir a conclusão do jogo do usuário com base no banco de dados do sistema, e que serão utilizados na análise do usuário.

## Diagrama do Caso de Uso (UML)

![galactus.exibir.conclusao](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/3.4_exibir_conclusao_jogo.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de conclusão do jogo.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Conclusão do Jogo](UC-Visualizar-Estatistica#a04---exibir-conclusão-do-jogo) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados as conclusões realizado no jogo de todos os usuários; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de conclusões realizado pelos usuários, com os seguintes componentes:<ul><li>Gráfico no modelo pizza;</li><li>Fatia percentual de cada pedaço, representando a conclusão de cada usuário; ([A01][a01])</li><li>Caixa de seleção para download. ([A02][a02])</li><li>Tipo de conclusão ([A03][a03]), sendo eles:<ul><li>Concluído;</li><li>Financeiro;</li><li>Social;</li></ul></li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Legenda

O fluxo alternativo inicia quando o usuário seleciona o ponto do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação da conclusão para que o usuário possa analisá-lo.

#### A02 - Download

O fluxo alternativo inicia quando o usuário seleciona a opção para download do gráfico. O sistema, recebendo essa ação, realiza o processo de exportação do gráfico para o computador do usuário, em seguida, finaliza o fluxo alternativo.

#### A03 - Ocultar

O fluxo alternativo inicia quando o usuário aciona a *Tipo de conclusão*. O sistema, recebendo essa ação, oculta somente os dados dos respectivo tipo, inabilitando o mesmo para visualização, caso acionado novamente será exibido seus dados no gráfico, após está operação retorna para o caso de uso.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Conclusão do Jogo](UC-Exibir-Conclusão-Jogo).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de conclusão de jogo, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado a conclusão final do usuário no jogo.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Conclusão-Jogo#a01---legenda
[a02]: UC-Exibir-Conclusão-Jogo#a02---download
[a03]: UC-Exibir-Conclusão-Jogo#a03---ocultar

[e01]: UC-Exibir-Conclusão-Jogo#e01---sem-resultados