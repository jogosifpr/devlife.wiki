# Caso de uso - Exibir Desempenho
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir o desempenho do usuário com base no banco de dados do sistema, e que serão utilizados na análise do usuário.

## Diagrama do Caso de Uso (UML)
![galactus.exibir.desempenho](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/3.1_exibir_desempenho.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de desempenho.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Desempenho](UC-Visualizar-Estatistica#a01---exibir-desempenho) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados o desempenho realizado no jogo pelo usuário autenticado; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de dinheiro obtido pelo usuário, com os seguintes componentes:</li><ul><li>Gráfico no modelo de barra;</li><li>Escala do eixo horizontal em dias do jogo;</li><li>Escala do eixo vertical com valor do dinheiro; ([A01][a01])</li><li>Caixa de seleção para download. ([A02][a02])</li></ul></li><li>Apresenta na tela de exibição o gráfico de despesas do usuário, com os seguintes componentes:</li><ul><li>Gráfico no modelo barra;</li><li>Escala do eixo horizontal em dias do jogo;</li><li>Escala do eixo vertical com a quantidade de despesas no jogo; ([A01][a01])</li><li>Caixa de seleção para download. ([A02][a02])</li></ul></li><li>Apresenta na tela de exibição o gráfico de nível social do usuário, com os seguintes componentes:</li><ul><li>Gráfico no modelo barra;</li><li>Escala do eixo horizontal em dias do jogo;</li><li>Escala do eixo vertical com nível de social; ([A01][a01])</li><li>Caixa de seleção para download. ([A02][a02])</li></ul></ul><ul><li>Apresenta na tela de exibição o gráfico de progresso de trabalho, com os seguintes componentes:</li><ul><li>Gráfico no modelo barra;</li><li>Escala do eixo horizontal em percentual de progresso em cada projeto; ([A01][a01])</li><li>Escala do eixo vertical em dias do jogo;</li><li>Caixa de seleção para download. ([A02][a02])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Legenda

O fluxo alternativo inicia quando o usuário seleciona a barra do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação do desempenho para que o usuário possa analisá-lo.

#### A02 - Download

O fluxo alternativo inicia quando o usuário seleciona a opção para download do gráfico. O sistema, recebendo essa ação, realiza o processo de exportação do gráfico para o computador do usuário, em seguida, finaliza o fluxo alternativo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Desempenho](UC-Exibir-Desempenho).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de desempenho, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado ao seu desempenho do usuário no jogo.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Desempenho#a01---legenda
[a02]: UC-Exibir-Desempenho#a02---download

[e01]: UC-Exibir-Desempenho#e01---sem-resultados