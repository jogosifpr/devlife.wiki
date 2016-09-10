# Caso de uso - Diálogo entre os personagens do jogo
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de dialogar. Essa funcionalidade é composta por identificação do personagem e texto, de acordo com a leitura do arquivo XML contendo o dialogo.

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador do jogo deve estar dentro do campo de colisão de dialogo, ter executado ação do clique space/espaço.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| F1. O caso de uso inicia quando o jogador aciona o caso de uso [Dialogar](UC-Dialogar). |  |
| | F2. O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Bloqueio dos movimentos do jogador;</li><li>Leitura do diálogo definido no arquivo XML; ([E01][e01])</li><li>Verifica o tipo de diálogo que será apresentado na tela do jogo; ([A01][a01])</li><li>Apresenta os seguintes componentes:<ul><li>Uma caixa de diálogo semitransparente contendo:<ul><li>Ilustração do personagem;</li><li>Nome do personagem;</li><li>Texto do diálogo;</li><li>Um ícone de botão em animação do tipo space/espaço. ([A02][a02])</li></ul></li></ul></li></ul></li></ul> |
| F3. O jogador pressiona a tecla space/espaço, para seguir para próximo diálogo. |  |
| | F4. O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica se existe próximo diálogo; ([A03][a03])</li><li>Apresenta as informações do diálogo definidas na leitura do arquivo XML.</li></ul> |

### Fluxo Alternativo

#### A01 - Multidialogo

Esse fluxo alternativo descreve os passos para simular uma tela de diálogo com opções de resposta. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
|F1. Esse fluxo alternativo inicia quando o usuário aciona o botão *Alterar* em um dos registros da listagem de documentos do fornecedor. | |
| | F2. O sistema, recebendo essa ação, busca, no banco de dados, as informações do documento e apresenta a tela para alteração dos dados com os seguintes componentes do sistema: <ul><li>Um campo no formato oculto com a *Identificação do fornecedor* preenchido com o código do fornecedor;</li><li>Um campo no formato oculto com a *Identificação do tipo de documento* preenchido com o código do tipo de documento;</li><li>Um campo no formato texto, desabilitado, com a legenda *Tipo de documento*, preenchido com o nome do tipo do documento;</li><li>Um campo no formato texto com a legenda *Número do documento* ([E03][e03]);</li><li>Dois botões com as seguintes legendas: **Gravar** e **Voltar** ([A04][a04])</li></ul> |
| F3. O usuário preenche o número do documento e aciona o botão **Gravar**. | |
| | F4. O sistema, recebendo essa ação, atualiza o campo *Updated* da tabela *supplier_documents* com a data de alteração da informação, no formato dd/mm/YYYY H:i:s, grava os dados ([E02][e02]) e retorna para a listagem de documentos do fornecedor |

#### A02 - Voltar

Esse fluxo alternativo inicia quando o jogador aciona o botão *Voltar* no fluxo alternativo ([A01][a01]). O sistema, ao receber essa ação, retorna para o diálogo anterior.

#### A03 - Finalizar diálogo

Esse fluxo alternativo inicia quando o sistema identifica que não existe diálogos disponíveis para continuação do caso de uso. Então, realiza o desbloqueio do controle do jogador, e por fim, remove a tela de diálogo.

### Fluxo de exceção

#### E01 - Sem resultados

O sistema, ao identificar a inexistência de dados no diálogo, realiza o desbloqueio do controle do jogador e encerra automaticamente a tela de diálogo, em seguida, retorna para o jogo.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar leitura do diálogo no jogo, no qual foi cadastrado no sistema para seus respectivos estados de aprovação e disponibiliza suas informações para os casos de uso [Criar fornecedor](uc-fornecedor-criar) e [Alterar fornecedor](uc-fornecedor-alterar).

## Fluxo de status do documento do fornecedor

1. **(P) Pendente**: é o status inicial do cadastro. Ele é definido quando o fornecedor, ou o analista de compras, inicia seu cadastro.
1. **(E) Em avaliação**: é o status definido quando a solicitação de avaliação é atribuída a um analista de compras.
1. **(A) Aprovado**: é o status definido quando o anexo é legível e atende as necessidades de controle do analista de compras.
1. **(R) Reprovado**: é o status definido quando o analista de compras não aprova o documento submetido.

## Regras do Negócio

1. O sistema deve realizar leitura de forma sequencial do id do dialogo, no qual foi definido no arquivo XML;
1. O sistema não deve permitir a exibição do diálogo com informações incompletas em relação a **Ilustração do personagem**, **Nome do personagem** e **Texto do diálogo**.

[a01]: UC-Dialogar#a01-multidialogo
[a02]: UC-Dialogar#a02-voltar
[a03]: UC-Dialogar#a03-finalizar-dialogo

[e01]: uc-documentos-do-fornecedor#e01-sem-resultados