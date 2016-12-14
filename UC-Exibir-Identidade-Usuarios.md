# Caso de uso - Exibir Identidade de Usuários
- - - - 
## Descrição

Este caso de uso tem a finalidade de exibir a idadentidade de usuários com base no banco de dados do sistema, e que serão utilizados na análise.

## Diagrama do Caso de Uso (UML)

![galactus.exibir.conclusao](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/3.5_exibir_identidade_usuarios.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização da estatísticas de identidade de usuários.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Exibir Identidade de Usuários](UC-Visualizar-Estatistica#a05---exibir-identidade-de-usuários) no caso de uso [Visualizar Estatística](UC-Visualizar-Estatistica). | |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca no banco de dados os usuários existente no sistema, separados por faixa etaria e identidade de gênero; ([E01][e01])</li><li>Apresenta na tela de exibição o gráfico de identidade de usuários, com os seguintes componentes:<ul><li>Gráfico no modelo pirâmide;</li><li>Escala do eixo horizontal os gêneros: ([A01][a01])<ul><li>Masculino;</li><li>Feminino.</li></ul></li><li>Escala do eixo vertical separados por faixa etaria:<ul><li>05-09 anos;</li><li>10-14 anos;</li><li>15-19 anos;</li><li>20-24 anos;</li><li>25-29 anos;</li><li>30-34 anos;</li><li>35-39 anos;</li><li>40-44 anos;</li><li>45-49 anos;</li><li>50-54 anos;</li><li>55-59 anos;</li><li>60-64 anos.</li></ul></li><li>Barras em cada faixa etaria, representando a quantidade de cada gênero; ([A02][a02])</li><li>Caixa de seleção para download. ([A03][a03])</li></ul></li></ul></li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Ocultar

O fluxo alternativo inicia quando o usuário aciona o *Gênero*. O sistema, recebendo essa ação, oculta somente os dados dos respectivo gênero, inabilitando o mesmo para visualização, caso acionado novamente será exibido seus dados no gráfico, após está operação retorna para o caso de uso.

#### A02 - Legenda

O fluxo alternativo inicia quando o usuário seleciona o ponto do gráfico. O sistema, recebendo essa ação, apresenta a caixa de legenda contendo informação da identidade para que o usuário possa analisá-lo.

#### A03 - Download

O fluxo alternativo inicia quando o usuário seleciona a opção para download do gráfico. O sistema, recebendo essa ação, realiza o processo de exportação do gráfico para o computador do usuário, em seguida, finaliza o fluxo alternativo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados, apresenta a mensagem: "Não é possível exibir os dados da estatística!", e retorna para o caso de uso [Exibir Identidade de Usuários](UC-Exibir-Identidade-Usuarios).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização da estatística de identidade de usuários, transformando dados do sistema em informação, com objetivo de gerar conhecimento relacionado a proporção de usuário no sistema.

## Regras do Negócio

1. O sistema deve controlar os dados da estatística de acordo com usuário autenticado.

[a01]: UC-Exibir-Identidade-Usuarios#a01---ocultar
[a02]: UC-Exibir-Identidade-Usuarios#a02---legenda
[a03]: UC-Exibir-Identidade-Usuarios#a03---download

[e01]: UC-Exibir-Identidade-Usuarios#e01---sem-resultados