# Caso de uso - Detalhar usuário
- - - - 
## Descrição

Este caso de uso tem a finalidade de detalhar os dados de um usuário.

## Diagrama do Caso de Uso (UML)
![galactus.detalhar.jogador](https://github.com/jogosifpr/devlife/blob/master/Documentation/Galactus/UserCase/Detail/4.6_detalhar_usuario.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.
1. Professor: ator secundário por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario) e ter acesso de detalhar.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Detalhar usuário](UC-Gerenciar-Detalhar#a03---detalhar-usuário) no caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados do usuário que será detalhado e apresenta a ficha de visualização com os seguintes componentes: ([E01][e01])<ul><li>Um campo no formato oculto para *Identificação do usuário* preenchido com seu código;</li><li>Um campo no formato texto com a legenda *Nome*, desabilitado, preenchido com seu nome;</li><li>Um campo no formato data com a legenda *Data de Nascimento*, desabilitado, preenchido com sua data de nascimento;</li><li>Um campo no formato texto com a legenda *E-mail*, desabilitado, preenchido com seu e-mail;</li><li>Um campo no formato texto com a legenda *Senha*, desabilitado, preenchido com sua senha;</li><li>Um campo no formato seleção com a legenda *Estado*, desabilitado, preenchido com seu estado;</li><li>Um campo no formato seleção com a legenda *Cidade*, desabilitado, preenchido com sua cidade;</li><li>Dois campos no formato seleção com a legenda *Sexo*, desabilitado, preenchido com seu sexo;</li><li>Um campo no formato seleção com a legenda *Permissão*, desabilitado, preenchido com sua permissão;</li><li>Um campo no formato texto com a legenda *Turma(s)*, desabilitado, preenchido com as turmas;</li><li>Um botão com a respectiva legenda:<ul><li>*Fechar*.</li></ul></li></ul> |
| **F3.** O usuário visualiza os dados do campo *Nome*, *Data de Nascimento*, *E-mail*, *Senha*, *Estado*, *Cidade*, *Sexo*, *Permissão* e *Turma(s)* aciona o botão **Fechar**; | |
| | **F4.** O sistema, recebendo essa ação, retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).|

### Fluxo Alternativo

Este caso de uso não contém nenhum fluxo alternativo.

### Fluxo de exceção

#### E01 - Falha ao detalhar

O sistema apresenta a mensagem: "Falha ao detalhar os dados do usuário!", em seguida, retorna ao caso de uso [Gerenciar Usuário](UC-Gerenciar-Usuario).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário detalhar a fixa de cadastro.

## Regras do Negócio

Este caso de uso não contém nenhuma regra de negócio.

[e01]: UC-Usuario-Detalhar#e01---falha-ao-detalhar