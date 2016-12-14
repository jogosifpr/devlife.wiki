# Caso de uso - Exibir Influência na Sociedade
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir a influência na sociedade com base no banco de dados do sistema, e que serão utilizados na análise do usuário.

## Diagrama do Caso de Uso (UML)
![galactus.exibir.influencia](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/3.3_exibir_influencia_sociedade.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de influência na sociedade.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Influência na Sociedade](UC-Visualizar-Estatistica#a03---exibir-influência-na-sociedade) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados a influência realizado no jogo pelo usuário autenticado; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de influência na sociedade do usuário, com os seguintes componentes:<ul><li>Gráfico no modelo radar;</li><li>Pontos em cada área, representando a quantidade do projeto; ([A01][a01])</li><li>Área da Sociedade, sendo elas:<ul><li>Saúde;</li><li>Educação;</li><li>Tecnologia;</li><li>Criminalidade;</li><li>Meio Ambiente;</li><li>Desigualdade Social.</li></ul><li>Dois botões com as respectivas legendas:<ul><li>Projeto aceito; ([A02][a02])</li><li>Projeto recusado. ([A03][a03])</li></ul><li>Caixa de seleção para download. ([A04][a04])</li></li></li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Legenda

O fluxo alternativo inicia quando o usuário seleciona o ponto do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação da influência para que o usuário possa analisá-lo.

#### A02 - Projeto aceito

O fluxo alternativo inicia quando o usuário aciona o botão *Projeto aceito*. O sistema, recebendo essa ação, oculta somente os dados dos projetos que foram aceitos pelo usuário.

#### A03 - Projeto recusado

O fluxo alternativo inicia quando o usuário aciona o botão *Projeto recusado*. O sistema, recebendo essa ação, oculta somente os dados dos projetos que foram recusados pelo usuário.

#### A04 - Download

O fluxo alternativo inicia quando o usuário seleciona a opção para download do gráfico. O sistema, recebendo essa ação, realiza o processo de exportação do gráfico para o computador do usuário, em seguida, finaliza o fluxo alternativo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Influencia na Sociedade](UC-Exibir-Influencia-Sociedade).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de influência na sociedade, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado na influência nas áreas dos projetos que foram aceitos e recusados pelo usuário no jogo.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Influencia-na-Sociedade#a01---legenda
[a02]: UC-Exibir-Influencia-na-Sociedade#a02---projeto-aceito
[a03]: UC-Exibir-Influencia-na-Sociedade#a03---projeto-recusado
[a04]: UC-Exibir-Influencia-na-Sociedade#a04---download

[e01]: UC-Exibir-Influencia-na-Sociedade#e01---sem-resultados