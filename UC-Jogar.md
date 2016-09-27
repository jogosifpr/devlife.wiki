# Caso de uso - Jogar (gameplay)
- - - - 
## Descrição

Este caso de uso tem a finalidade de iniciar o jogo Dev Life, no qual foi integrado com sistema, e que será utilizado para extração de dados dos jogadores.

## Diagrama do Caso de Uso (UML)
![galactus.jogar](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Jogar.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Professor: ator secundário por executar o caso de uso;
1. Aluno: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, e ter acesso para jogar.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o botão **Jogar** no menu de acesso do sistema. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela do jogo contendo: ([E01][e01])<ul><li>Tela do jogo; </li><li>Um botão para maximizar a tela do jogo; ([A01][a01])</li></ul> |
| **F3.** O usuário começa a jogar. | |
| | **F4.** O sistema, recebendo essa ação, executa processo de extração de dados do jogador, sendo eles: <ul><li>Desempenho, sendo eles:<ul><li>Nível social do jogador;</li><li>Quantidade de despesas pendentes;</li><li>Valor do dinheiro obtido no dia;</li><li>Percentual de progresso nos projetos.</li></ul></li><li>Comportamento, sendo eles:<ul><li>Quantidade de cliques, categorizados por:<ul><li>Geral;</li><li>E-mail;</li><li>Projeto;</li><li>Trabalho;</li><li>Navegador;</li><li>Computador.</li></ul></li><li>Tempo de ação, em relação:<ul><li>Passagem dos dias para o jogador;</li><li>Tempo final de jogo.</li></ul></ul></li></li><li>Influência na Sociedade, sendo os projetos que foram aceitos e recusados nas seguintes áreas:<ul><li>Saúde;</li><li>Educação;</li><li>Tecnologia;</li><li>Criminalidade;</li><li>Meio Ambiente;</li><li>Desigualdade Social.</li></ul></li><li>Conclusão do Jogo, sendo a finalidade do jogador:<ul><li>Concluído;</li><li>Falência;</li><li>Divorciado.</li></ul></li></ul> O caso de uso encerra a partir do momento que o jogador terminar o jogo. |

### Fluxo Alternativo

#### A01 - Maximizar

O fluxo alternativo inicia quando o usuário aciona o botão *Maximizar*. O sistema, recebendo essa ação, altera a tela do jogo para modo fullscreen, e retorna para o caso de uso [Jogar](UC-Jogar).

### Fluxo de exceção

#### E01 - Falha ao carregar

O sistema, ao identificar a falha no carregamento do jogo, bloqueia a tela do jogo, e retorna para o fluxo alternativo.

## Pós-Condição

A conclusão deste caso de uso permite ao usuário iniciar jogo (gameplay) do Dev Life e disponibiliza suas informações para os casos de uso [Exibir Desempenho](UC-Exibir-Desempenho), [Exibir Comportamento](UC-Exibir-Comportamento), [Exibir Influência na Sociedade](UC-Exibir-Influência-na-Sociedade), [Exibir Conclusão do Jogo](UC-Exibir-Conclusão-do-Jogo) e [Exibir Comparação de Turmas](UC-Exibir-Comparação-de-Turmas).

## Regras do Negócio

1. O sistema deve controle o acesso dos jogadores para jogar.

[a01]: UC-Jogar#a01---maximizar

[e01]: UC-Jogar#e01---falha-ao-carregar