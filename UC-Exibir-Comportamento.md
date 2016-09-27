# Caso de uso - Exibir Comportamento
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir o comportamento do usuário com base no banco de dados do sistema, e que serão utilizados na análise do jogador.

## Diagrama do Caso de Uso (UML)
![galactus.exibir.comportamento](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Exibir-Comportamento.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de comportamento.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Comportamento](UC-Visualizar-Estatistica#a02---exibir-comportamento) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados o desempenho realizado no jogo pelo jogador autenticado; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de cliques realizado pelo jogador, com os seguintes componentes:<ul><li>Gráfico no modelo linha;</li><li>Escala do eixo horizontal em dias do jogo;</li><li>Escala do eixo vertical com valores dos cliques;</li><li>Pontos em cada linha, representando os valores de cada clique. ([A01][a01])</li><li>Tipo do clique, sendo eles:<ul><li>Geral;</li><li>Email;</li><li>Projeto;</li><li>Trabalho;</li><li>Navegador;</li><li>Computador.</li></ul></li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Legenda

O fluxo alternativo inicia quando o usuário seleciona o ponto do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação do desempenho para que o usuário possa analisá-lo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Comportamento](UC-Exibir-Comportamento).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de comportamento, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado ao comportamento do usuário no jogo.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Comportamento#a01---legenda

[e01]: UC-Exibir-Comportamento#e01---sem-resultados