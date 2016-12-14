# Caso de uso - Exibir Região de Usuários
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir a região de usuários com base no banco de dados do sistema, e que serão utilizados na análise.

## Diagrama do Caso de Uso (UML)

![galactus.exibir.conclusao](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/3.6_exibir_regiao_usuarios.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de região de usuários.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Região de Usuários](UC-Visualizar-Estatistica#a06---exibir-região-de-usuários) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados os usuários existente no sistema, separados por regiões do Brasil; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de região de usuários, com os seguintes componentes:<ul><li>Gráfico no modelo mapa;</li><li>Os 26 estados e 1 Distrito Federal, representando a quantidade de usuário em cada região, sendo eles: ([A01][a01])<ul><li>SP;</li><li>MA;</li><li>PA;</li><li>SC;</li><li>BA;</li><li>AP;</li><li>MS;</li><li>MG;</li><li>GO;</li><li>RS;</li><li>TO;</li><li>PI;</li><li>AL;</li><li>PB;</li><li>CE;</li><li>SE;</li><li>RR;</li><li>PE;</li><li>PR;</li><li>ES;</li><li>RJ;</li><li>RN;</li><li>AM;</li><li>MT;</li><li>DF;</li><li>AC;</li><li>RO.</li></ul></li><li>Caixa de seleção para download; ([A03][a03])</li><li>Barra de calor representado cada região, conforme a maior quantidade de usuários em determinado estado.</li></ul></li></ul></li></ul> Em seguida finaliza este caso de uso. |



### Fluxo Alternativo

#### A01 - Legenda

O fluxo alternativo inicia quando o usuário seleciona o ponto do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação da região para que o usuário possa analisá-lo.

#### A02 - Download

O fluxo alternativo inicia quando o usuário seleciona a opção para download do gráfico. O sistema, recebendo essa ação, realiza o processo de exportação do gráfico para o computador do usuário, em seguida, finaliza o fluxo alternativo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Região de Usuários](UC-Exibir-Regiao-Usuarios).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de região de usuários, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado a região de cada usuário no sistema.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Identidade-Usuarios#a01---ocultar
[a02]: UC-Exibir-Identidade-Usuarios#a02---legenda
[a03]: UC-Exibir-Identidade-Usuarios#a03---download

[e01]: UC-Exibir-Identidade-Usuarios#e01---sem-resultados