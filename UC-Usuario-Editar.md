# Caso de uso - Editar usuário
- - - - 
## Descrição

Este caso de uso tem a finalidade de editar os dados de um usuário e garantir que seus dados estejam corretos.

## Diagrama do Caso de Uso (UML)
![galactus.alterar.jogador](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.2_editar_usuario.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario) e ter acesso de alteração.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Editar usuário](UC-Gerenciar-Usuario#a02---editar-usuário) no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados do usuário que será alterado e apresenta a ficha de alteração com os seguintes componentes:<ul><li>Um campo no formato oculto para *Identificação do usuário* preenchido com seu código;</li><li>Um campo no formato texto com a legenda *Nome*, preenchido com seu nome; ([E01][e01])</li><li>Um campo no formato data com a legenda *Data de Nascimento*, preenchido com sua data de nascimento; ([E02][e02])</li><li>Um campo no formato texto com a legenda *E-mail*, preenchido com seu e-mail; ([E03][e03])</li><li>Um campo no formato texto com a legenda *Senha*, preenchido com sua senha; ([E04][e04])</li><li>Um campo no formato seleção com a legenda *Estado*, preenchido com seu estado; ([E05][e05])</li><li>Um campo no formato seleção com a legenda *Cidade*, preenchido com sua cidade; ([E06][e06])</li><li>Dois campos no formato seleção com a legenda *Sexo*, preenchido com seu sexo;([E07][e07])</li><li>Um campo no formato seleção com a legenda *Permissão*, preenchido com sua permissão; ([E08][e08])</li><li>Um campo no formato seleção com a legenda *Status*, preenchido com seu status; ([E09][e09])</li><li>Dois botões com as respectivas legendas:<ul><li>*Atualizar*.</li><li>*Fechar*. ([A01][a01])</li><li>*Alterar Senha*. ([A02][a02])</li></ul></li></ul> |
| **F3.** O usuário altera os dados do campo *Nome*, *Data de Nascimento*, *E-mail*, *Senha*, *Estado*, *Cidade*, *Sexo*, *Permissão*, *Status* e aciona o botão **Atualizar**; | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Grava as informações no banco de dados; ([E10][e10])</li><li>Emite a mensagem: "Dados alterados com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Usuario](UC-Gerenciar-Usuario).</li></ul></li></ul> |

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

#### A02 - Alterar Senha

O fluxo alternativo inicia quando o usuário clica no botão *Alterar Senha*. O sistema, recebendo essa ação, exibe uma janela para redefinição de senha, e após sua redefinição retorna para o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

### Fluxo de exceção

#### E01 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E02 - Data de nascimento em branco

O sistema destaca o campo *Data de Nascimento*, apresenta a mensagem: "O campo *Data de Nascimento* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E03 - E-mail em branco

O sistema destaca o campo *E-mail*, apresenta a mensagem: "O campo *E-mail* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E04 - Senha em branco

O sistema destaca o campo *Senha*, apresenta a mensagem: "O campo *Senha* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E05 - Estado em branco

O sistema destaca o campo *Estado*, apresenta a mensagem: "O campo *Estado* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E06 - Cidade em branco

O sistema destaca o campo *Cidade*, apresenta a mensagem: "O campo *Cidade* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E07 - Sexo em branco

O sistema destaca o campo *Sexo*, apresenta a mensagem: "O campo *Sexo* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E08 - Permissão em branco

O sistema destaca o campo *Permissão*, apresenta a mensagem: "O campo *Permissão* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E09 - Status em branco

O sistema destaca o campo *Status*, apresenta a mensagem: "O campo *Status* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E09 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao editar os dados do usuário!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário editar os dados, e disponibiliza suas informações para seleção no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Data de Nascimento* é no formato dd/mm/YYYY;
1. O campo *E-mail* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Senha* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Estado* aceita letras e está limitado a 2 caracteres;
1. O campo *Cidade* aceita letras e está limitado a 55 caracteres;
1. O campo *Sexo* aceita letras e está limitado a 15 caracteres;
1. O campo *Estado* e *Cidade* do país Brasil deve ser populada exatamente com os dados registrados na tabela de estados/cidades do IBGE;
1. O campo *Permissão* deve considerar duas opções, sendo elas **Aluno**, **Professor** e **Administrador**;
1. O campo *Status* deve considerar duas opções, sendo elas **Bloqueado** e **Desbloqueado**.

[a01]: UC-Usuario-Editar#a01---fechar
[a02]: UC-Usuario-Editar#a02---alterar-senha

[e01]: UC-Usuario-Editar#e01---nome-em-branco
[e02]: UC-Usuario-Editar#e02---data-de-nascimento-em-branco
[e03]: UC-Usuario-Editar#e03---e-mail-em-branco
[e04]: UC-Usuario-Editar#e04---senha-em-branco
[e05]: UC-Usuario-Editar#e05---estado-em-branco
[e06]: UC-Usuario-Editar#e06---cidade-em-branco
[e07]: UC-Usuario-Editar#e07---sexo-em-branco
[e08]: UC-Usuario-Editar#e08---permissão-em-branco
[e08]: UC-Usuario-Editar#e09---status-em-branco
[e09]: UC-Usuario-Editar#e10---falha-ao-gravar