# Caso de uso - Login de autenticação
- - - - 
## Descrição

Este caso de uso tem a finalidade de realizar login de autenticação no sistema, no qual é identificado o usuário no sistema para liberar o seu devido acesso.

## Diagrama do Caso de Uso (UML)
![galactus.login](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/1_login.png)

## Atores Relacionados

1. Usuário: ator responsável por executar o caso de uso;

## Pré-condição

Para acessar esse caso de uso o usuário deve acessar a página do sistema.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário acessa a pagina do sistema pela primeira vez. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a tela de login contendo:<ul><li>Um campo no formato texto, com a legenda E-mail; </li><li>Um campo no formato texto, com a legenda Senha;</li><li>Dois botões com a seguinte legenda:<ul><li>Entrar; ([E01][e01])</li><li>Criar conta. ([A01][a01])</li><li>Recuperar Senha. ([A03][a03])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo e-mail e senha, em seguida, aciona o botão **Entrar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Verifica se o e-mail e senha existe na base de dados;</li><li>Verifica o status do usuário;</li><li>Verifica o tipo de acesso ao sistema;</li><li>Libera acesso para tela inicial do usuário autenticado.</li></ul> Em seguida finaliza este caso de uso. |

### Fluxo Alternativo

#### A01 - Criar conta

Esse fluxo alternativo descreve os passos para simular a tela de inscrição do usuário. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo **Inscrição** no caso de uso [Login](UC-Login). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de inscrição do usuário com os seguintes componentes: <ul><li>Um campo no formato texto com a legenda *Nome*; ([E02][e02])</li><li>Um campo no formato data com a legenda *Data de Nascimento*; ([E03][e03])</li><li>Um campo no formato texto com a legenda *E-mail*; ([E04][e04])</li><li>Um campo no formato texto com a legenda *Senha*; ([E05][e05])</li><li>Um campo no formato texto com a legenda *Confirmar Senha*; ([E06][e06])</li><li>Um campo no formato seleção com a legenda *Estado*; ([E07][e07])</li><li>Um campo no formato seleção com a legenda *Cidade*; ([E08][e08])</li><li>Dois campos no formato seleção com a legenda *Sexo*; ([E09][e09])</li><li>Dois botões com as respectivas legendas:<ul><li>*Cadastrar*.</li><li>*Cancelar*. ([A02][a02])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome*, *Data de Nascimento*, *E-mail*, *Senha*, *Estado*, *Cidade*, *Sexo* e aciona o botão **Cadastrar**; | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Gera o código do usuário;</li><li>Grava as informações no banco de dados; ([E10][e10])</li><li>Emite a mensagem: "Dados gravados com sucesso!";</li><li>Retorna ao caso de uso [Login](UC-Login).</li></ul>|

#### A02 - Cancelar

O fluxo alternativo inicia quando o usuário clica no botão *Cancelar*. O sistema, recebendo essa ação, retorna para o caso de uso [Login](UC-Login).

#### A03 - Recuperar Senha

Esse fluxo alternativo descreve os passos para simular a recuperação de senha. Em seguida finaliza este caso de uso.

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O fluxo alternativo inicia após o usuário executar o caso de uso [Login](UC-Login) e acionar o botão **Recuperar Senha**. | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de recuperação de senha com os seguintes componentes: <ul><li>Um campo no formato texto, com a legenda *E-mail*;</li><li>Dois botões com as respectivas legendas:<ul><li>*Enviar*;</li><li>*Cancelar*. ([A02][a02])</li></ul></li></ul> |
| **F3.** O usuário preenche com seu e-mail de cadastro do sistema e aciona o botão **Enviar**. | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Busca na base de dados o e-mail informado;</li><li>Gera uma nova senha aleatória;</li><li>Realiza o envio da senha para o e-mail informado.</li><li>Retorna ao caso de uso [Login](UC-Login).</li></ul>  |

### Fluxo de exceção

#### E01 - Falha de acesso

O sistema, ao identificar a falha na realização de acesso no sistema, é realizado o bloqueio e apresenta a mensagem: "Falha ao realizar acesso!", e retorna para o fluxo alternativo.

#### E02 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E03 - Data de nascimento em branco

O sistema destaca o campo *Data de Nascimento*, apresenta a mensagem: "O campo *Data de Nascimento* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E04 - E-mail em branco

O sistema destaca o campo *E-mail*, apresenta a mensagem: "O campo *E-mail* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E05 - Senha em branco

O sistema destaca o campo *Senha*, apresenta a mensagem: "O campo *Senha* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E06 - Confirmar Senha não corresponde

O sistema destaca o campo *Confirmar Senha*, apresenta a mensagem: "O campo *Confirmar Senha* não corresponde com a senha!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E07 - Estado em branco

O sistema destaca o campo *Estado*, apresenta a mensagem: "O campo *Estado* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E08 - Cidade em branco

O sistema destaca o campo *Cidade*, apresenta a mensagem: "O campo *Cidade* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E09 - Sexo em branco

O sistema destaca o campo *Sexo*, apresenta a mensagem: "O campo *Sexo* não foi preenchido!" e coloca o foco no campo para que o usuário possa seleciona-lo.

#### E10 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao gravar os dados do usuário!", e retorna ao caso de uso [Login](UC-Login).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário iniciar seu acesso ao sistema e disponibiliza suas informações para os casos de uso [Jogar](UC-Jogar), [Visualizar Estatística](UC-Visualizar-Estatistica), [Gerenciar Turma](UC-Gerenciar-Turma), [Gerenciar Usuário](UC-Gerenciar-Usuário) e [Atualizar Perfil](UC-Atualizar-Perfil).

## Regras do Negócio

1. O sistema deve controle o acesso dos usuáririos para visualização, criação, exclusão e alteração.
1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Data de Nascimento* é no formato dd/mm/YYYY;
1. O campo *E-mail* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo *Senha* aceita números, letras, maiúsculas ou minúsculas, e está limitado a 255 caracteres;
1. O campo Confirmar Senha aceita somente o mesmo valor que foi preenchido no campo Senha;
1. O campo *Estado* aceita letras e está limitado a 2 caracteres;
1. O campo *Cidade* aceita letras e está limitado a 55 caracteres;
1. O campo *Sexo* aceita letras e está limitado a 15 caracteres;
1. O campo *Estado* e *Cidade* do país Brasil deve ser populada exatamente com os dados registrados na tabela de estados/cidades do IBGE;
1. A permissão padrão no cadastro pelo login será **Aluno**.
1. A recuperação de senha será aceita somente para os e-mails cadastrado no sistema.

[a01]: UC-Login#a01---criar-conta
[a02]: UC-Login#a02---cancelar
[a03]: UC-Login#a03---recuperar-senha

[e01]: UC-Login#e01---falha-de-acesso
[e02]: UC-Login#e02---nome-em-branco
[e03]: UC-Login#e03---data-de-nascimento-em-branco
[e04]: UC-Login#e04---e-mail-em-branco
[e05]: UC-Login#e05---senha-em-branco
[e06]: UC-Login#e06---confirmar-senha-em-branco
[e07]: UC-Login#e07---estado-em-branco
[e08]: UC-Login#e08---cidade-em-branco
[e09]: UC-Login#e09---sexo-em-branco
[e10]: UC-Login#e10---falha-ao-gravar