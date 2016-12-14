# Caso de uso - Cadastrar usuário
- - - - 
## Descrição

Este caso de uso tem a finalidade de cadastrar um usuário e garantir que seus dados estejam corretos.

## Diagrama do Caso de Uso (UML)
![galactus.criar.jogador](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.1_cadastrar_usuario.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso;
1. Usuário: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario) e ter acesso de inclusão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Cadastrar usuário](UC-Gerenciar-Usuario#a01---cadastrar-usuário) no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de cadastro com os seguintes componentes: <ul><li>Um campo no formato texto com a legenda *Nome*; ([E01][e01])</li><li>Um campo no formato data com a legenda *Data de Nascimento*; ([E02][e02])</li><li>Um campo no formato texto com a legenda *E-mail*; ([E03][e03])</li><li>Um campo no formato texto com a legenda *Senha*; ([E04][e04])</li><li>Um campo no formato texto com a legenda *Confirmar Senha*; ([E05][e05])</li><li>Um campo no formato seleção com a legenda *Estado*; ([E06][e06])</li><li>Um campo no formato seleção com a legenda *Cidade*; ([E07][e07])</li><li>Dois campos no formato seleção com a legenda *Sexo*; ([E08][e08])</li><li>Um campo no formato seleção com a legenda *Permissão*; ([E09][e09])</li><li>Dois botões com as respectivas legendas:<ul><li>*Cadastrar*.</li><li>*Cancelar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome*, *Data de Nascimento*, *E-mail*, *Senha*, *Confirmar Senha*, *Estado*, *Cidade*, *Sexo*, *Permissão* e aciona o botão **Cadastrar**; | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Gera o código do usuário;</li><li>Grava as informações no banco de dados; ([E10][e10])</li><li>Emite a mensagem: "Usuário cadastrado com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).</li></ul>|

### Fluxo Alternativo

#### A01 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

### Fluxo de exceção

#### E01 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E02 - Data de nascimento em branco

O sistema destaca o campo *Data de Nascimento*, apresenta a mensagem: "O campo *Data de Nascimento* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E03 - E-mail em branco

O sistema destaca o campo *E-mail*, apresenta a mensagem: "O campo *E-mail* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E04 - Senha em branco

O sistema destaca o campo *Senha*, apresenta a mensagem: "O campo *Senha* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E05 - Confirmar Senha não corresponde

O sistema destaca o campo *Confirmar Senha*, apresenta a mensagem: "O campo *Confirmar Senha* não corresponde com a senha!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E06 - Estado em branco

O sistema destaca o campo *Estado*, apresenta a mensagem: "O campo *Estado* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E07 - Cidade em branco

O sistema destaca o campo *Cidade*, apresenta a mensagem: "O campo *Cidade* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E08 - Sexo em branco

O sistema destaca o campo *Sexo*, apresenta a mensagem: "O campo *Sexo* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E09 - Permissão em branco

O sistema destaca o campo *Permissão*, apresenta a mensagem: "O campo *Permissão* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E10 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao gravar os dados do usuário!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário cadastrar e disponibiliza suas informações para seleção no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Data de Nascimento* é no formato dd/mm/YYYY;
1. O campo *Data de Nascimento* deve considerar apenas pessoas com idade superior a 15 anos;
1. O campo *E-mail* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Senha* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Confirmar Senha* aceita somente o mesmo valor que foi preenchido no campo *Senha*;
1. O campo *Estado* aceita letras e está limitado a 2 caracteres;
1. O campo *Cidade* aceita letras e está limitado a 55 caracteres;
1. O campo *Sexo* aceita letras e está limitado a 15 caracteres;
1. O campo *Estado* e *Cidade* do país Brasil deve ser populada exatamente com os dados registrados na tabela de estados/cidades do IBGE;
1. O campo Permissão deve considerar duas opções, sendo elas **Aluno**, **Professor** e **Administrador**;

[a01]: UC-Usuario-Cadastrar#a01---cancelar

[e01]: UC-Usuario-Cadastrar#e01---nome-em-branco
[e02]: UC-Usuario-Cadastrar#e02---data-de-nascimento-em-branco
[e03]: UC-Usuario-Cadastrar#e03---e-mail-em-branco
[e04]: UC-Usuario-Cadastrar#e04---senha-em-branco
[e05]: UC-Usuario-Cadastrar#e05---confirmar-senha-não-corresponde
[e06]: UC-Usuario-Cadastrar#e06---estado-em-branco
[e07]: UC-Usuario-Cadastrar#e07---cidade-em-branco
[e08]: UC-Usuario-Cadastrar#e08---sexo-em-branco
[e09]: UC-Usuario-Cadastrar#e09---permissão-em-branco
[e10]: UC-Usuario-Cadastrar#e10---falha-ao-gravar