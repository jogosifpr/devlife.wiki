# Caso de uso - Visualizar estatística
- - - - 
## Descrição

Este caso de uso tem a finalidade de listar as estatísticas com base no cadastro do sistema, e que serão utilizados na análise dos usuários.

## Diagrama do Caso de Uso (UML)
![galactus.visualizar.estatistica](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Visualizar-Estatistica.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso de visualização das estatísticas.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Estatística** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, desloca a barra do menu, contendo a listagem das estatísticas com as respectivas legendas: ([E01][e01])<ul><li>Desempenho; ([A01][a01])</li><li>Comportamento; ([A02][a02])</li><li>Influência na Sociedade; ([A03][a03])</li><li>Conclusão do Jogo; ([A04][a04])</li><li>Identidade de Usuários; ([A05][a05])</li><li>Região de Usuários. ([A06][a06])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Exibir Desempenho

O fluxo alternativo inicia quando o usuário aciona a estatística *Desempenho*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Desempenho](UC-Exibir-Desempenho).

#### A02 - Exibir Comportamento

O fluxo alternativo inicia quando o usuário aciona a estatística *Comportamento*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Comportamento](UC-Exibir-Comportamento).

#### A03 - Exibir Influência na Sociedade

O fluxo alternativo inicia quando o usuário aciona a estatística *Influência na Sociedade*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Influência na Sociedade](UC-Exibir-Influência-na-Sociedade).

#### A04 - Exibir Conclusão do Jogo

O fluxo alternativo inicia quando o usuário aciona a estatística *Conclusão do Jogo*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Conclusão do Jogo](UC-Exibir-Conclusão-do-Jogo).

#### A05 - Exibir Identidade de Usuários

O fluxo alternativo inicia quando o usuário aciona a estatística *Identidade de Usuários*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Identidade de Usuários](UC-Exibir-Identidade-Usuarios).

#### A06 - Exibir Região de Usuários

O fluxo alternativo inicia quando o usuário aciona a estatística *Região de Usuários*. O sistema, recebendo essa ação, executa o caso de uso [Exibir Região de Usuários](UC-Exibir-Regiao-Usuarios).

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de estatística, bloqueia a lista de estatística do menu do sistema, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário realizar a visualização das estatísticas disponíveis para análise e disponibiliza suas informações para os casos de uso [Exibir Desempenho](UC-Exibir-Desempenho), [Exibir Comportamento](UC-Exibir-Comportamento), [Exibir Influência na Sociedade](UC-Exibir-Influência-na-Sociedade), [Exibir Conclusão do Jogo](UC-Exibir-Conclusão-do-Jogo), [Exibir Identidade de Usuários](UC-Exibir-Identidade-Usuarios) e [Exibir Região de Usuários](UC-Exibir-Regiao-Usuarios).

## Regras do Negócio

1. O sistema deve controle o acesso dos jogadores para visualização das estatísticas.

[a01]: UC-Visualizar-Estatistica#a01---exibir-desempenho
[a02]: UC-Visualizar-Estatistica#a02---exibir-comportamento
[a03]: UC-Visualizar-Estatistica#a03---exibir-influência-na-sociedade
[a04]: UC-Visualizar-Estatistica#a04---exibir-conclusão-do-jogo
[a05]: UC-Visualizar-Estatistica#a05---exibir-identidade-de-usuários
[a06]: UC-Visualizar-Estatistica#a06---exibir-região-de-usuários

[e01]: UC-Visualizar-Estatistica#e01---sem-resultados