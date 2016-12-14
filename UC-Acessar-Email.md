# Caso de uso - Acessar e-mail
- - - - 
## Descrição

Este caso de uso tem a finalidade de apresentar a funcionalidade de acessar e-mail. Essa funcionalidade é composta por controle de e-mails do jogo.

## Diagrama do Caso de Uso (UML)
![devlife.acessar.email](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Detail/5.3_acessar_email.png)

## Atores Relacionados

1. Jogador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o jogador deve estar na cena do computador, e ter executado o caso de uso [Acessar Computador](UC-Acessar-Computador).

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o ícone de e-mail no caso de uso [Acessar Computador](UC-Acessar-Computador). |  |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de e-mail contendo uma lista de e-mails com os seguintes componentes: ([E01][e01])<ul><li>Caixa de e-mail, com os seguintes elementos: ([A01][a01])<ul><li>Remetente;</li><li>Título;</li><li>Dia que foi enviado;</li></li></ul><li>Barra de rolagem para auxiliar na visualização dos e-mails;</li><li>Botão com a legenda **Entrada**; ([A05][a05])</li><li>Botão com ícone de fechar; ([A06][a06])</li><li>Botão com ícone de desligar. ([A07][a07])</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Selecionar e-mail

Esse fluxo alternativo descreve os passos para simular uma tela de resposta do e-mail com opções de resposta. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** Esse fluxo alternativo inicia quando o jogador aciona o caso de uso [Acessar E-mail](UC-Acessar-Email), e realiza o clique na caixa de e-mail.| |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera o status do e-mail para visualizado;</li><li>Apresenta a tela de resposta do e-mail, com os seguintes elementos:<ul><li>Título;</li><li>Remetente;</li><li>Foto;</li><li>Endereço;</li><li>Perfil;</li><li>Mensagem;</li><li>Botão com a legenda **Aceitar**; ([A02][a02])</li><li>Botão com a legenda **Recusar**; ([A03][a03])</li><li>Botão com a legenda **Lixeira**; ([A04][a04])</li><li>Botão com a legenda **Entrada**; ([A05][a05])</li><li>Botão com ícone de fechar; ([A06][a06])</li><li>Botão com ícone de desligar. ([A07][a07])</li></ul></li></ul> Em seguida finaliza este caso de uso. |

#### A02 - Aceitar e-mail

Esse fluxo alternativo descreve os passos para simular a escolha de aceitar uma proposta do e-mail. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o botão com a legenda **Aceitar**, no caso de uso [Acessar E-mail](UC-Acessar-Email). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera o status do e-mail para aceito;</li><li>Cria um novo projeto na estação de trabalho;</li><li>Remove os botões de resposta;</li><li>Exibe a seguinte mensagem: "Projeto criado na estação de trabalho!".</li></ul> Em seguida finaliza este caso de uso. |

#### A03 - Recusar e-mail

Esse fluxo alternativo descreve os passos para simular a escolha de recusar uma proposta do e-mail. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o jogador aciona o botão com a legenda **Recusar**, no caso de uso [Acessar E-mail](UC-Acessar-Email). |  |
| | **F2.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Altera o status do e-mail para recusado;</li><li>Verifica se projeto possui uma notícia, caso tenha é adicionado na lista de notícias;</li><li>Remove os botões de resposta;</li><li>Exibe a seguinte mensagem: "Projeto foi recusado!".</li></ul> Em seguida finaliza este caso de uso. |

#### A04 - Remover e-mail

Esse fluxo alternativo inicia quando o jogador aciona o botão com a legenda **Lixeira**. Então, o sistema exclui o e-mail que estava selecionado, em seguida, e retorna para o caso de uso [Acessar E-mail](UC-Acessar-Email).

#### A05 - Caixa de Entrada

Esse fluxo alternativo inicia quando o jogador aciona o botão com a legenda **Entrada**. Então, o sistema retorna para o caso de uso [Acessar E-mail](UC-Acessar-Email).

#### A06 - Fechar

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de fechar. Então, o sistema remove a tela de acesso aos e-mails, em seguida, encerra este caso de uso e retorna para o caso de uso [Acessar Computador](UC-Acessar-Computador).

#### A07 - Desligar computador

Esse fluxo alternativo inicia quando o jogador aciona o botão com ícone de desligar. Então, o sistema realiza a troca da cena do computador para casa, desbloqueio do personagem e a restauração dos objetos que fazem parte da casa, em seguida, finaliza este caso de uso.

### Fluxo de exceção

#### E01 - Nenhum conteúdo disponível

O sistema, ao identificar a inexistência de e-mails, apresenta a tela com a lista de e-mails em branco.

## Pós-Condição

A conclusão deste caso de uso permite ao jogador realizar acesso aos e-mails para leitura, e escolher proposta de e-mail ao longo do jogo.

## Fluxo de status do e-mail

![uc.status.movimentar](https://github.com/jogosifpr/devlife/blob/master/Documentation/DevLife/UserCase/Status/email.png)

1. **Novo**: É o status inicial do e-mail. Ele é definido quando está sem interação.
1. **Visualizado**: É o status definido quando foi solicitado visualização do e-mail.
1. **Aceito**: É o status definido quando o jogador escolhe aceitar proposta do e-mail.
1. **Recusado**: É o status definido quando o jogador escolhe recusar proposta do e-mail.

## Regras do Negócio

1. O sistema deve gerar os e-mails uma vez por dia.
1. O sistema deve gerar os e-mails de forma aleatória.
1. O sistema deve permitir escolher apenas uma resposta por e-mail.
1. O sistema não deve permitir informações incompletas na tela de acesso ao e-mail.
1. Após o e-mail ser recusado, o sistema deve gerar uma notícia no próximo dia.
1. Após o e-mail ser respondido, o sistema não deve permitir interações com e-mail.

[a01]: UC-Acessar-Email#a01---selecionar-e-mail
[a02]: UC-Acessar-Email#a02---aceitar-e-mail
[a03]: UC-Acessar-Email#a03---recusar-e-mail
[a04]: UC-Acessar-Email#a04---remover-e-mail
[a05]: UC-Acessar-Email#a05---caixa-de-entrada
[a06]: UC-Acessar-Email#a06---fechar
[a07]: UC-Acessar-Email#a07---desligar-computador

[e01]: UC-Acessar-Email#e01---nenhum-conteúdo-disponível