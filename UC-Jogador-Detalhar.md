# Caso de uso - Detalhar jogador
- - - - 
## Descrição

Este caso de uso tem a finalidade de detalhar os dados de um jogador.

## Diagrama do Caso de Uso (UML)
![galactus.detalhar.jogador](https://github.com/jogosifpr/devlife/blob/master/documentation/UC-Galactus-Details-Detalhar-Jogador.png)

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.
1. Professor: ator secundários responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Jogador](UC-Gerenciar-Jogador) e ter acesso de detalhar jogador.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário executa o fluxo alternativo [Detalhar jogador](UC-Gerenciar-Detalhar#a03---detalhar-jogador) no caso de uso [Gerenciar Jogador](UC-Gerenciar-Jogador). | |
| | **F2.** O sistema, recebendo essa ação, busca, no banco de dados, os dados do jogador que será detalhado e apresenta a ficha de visualização do jogador com os seguintes componentes: ([E01][e01])<ul><li>Um campo no formato oculto para *Identificação do jogador* preenchido com seu código;</li><li>Um campo no formato texto com a legenda *Nome*, desabilitado, preenchido com seu nome;</li><li>Um campo no formato data com a legenda *Data de Nascimento*, desabilitado, preenchido com sua data de nascimento;</li><li>Um campo no formato texto com a legenda *E-mail*, desabilitado, preenchido com seu e-mail;</li><li>Um campo no formato texto com a legenda *Senha*, desabilitado, preenchido com sua senha;</li><li>Um campo no formato seleção com a legenda *Estado*, desabilitado, preenchido com seu estado;</li><li>Um campo no formato seleção com a legenda *Cidade*, desabilitado, preenchido com sua cidade;</li><li>Dois campos no formato seleção com a legenda *Sexo*, desabilitado, preenchido com seu sexo;</li><li>Um campo no formato seleção com a legenda *Permissão*, desabilitado, preenchido com sua permissão;</li><li>Um botão com a respectiva legenda:<ul><li>*Fechar*.</li></ul></li></ul> |
| **F3.** O usuário visualiza os dados do campo *Nome*, *Data de Nascimento*, *E-mail*, *Senha*, *Estado*, *Cidade*, *Sexo*, *Permissão* e aciona o botão **Fechar**; | |
| | **F4.** O sistema, recebendo essa ação, retorna ao caso de uso [Gerenciar Jogador](UC-Gerenciar-Jogador).|

### Fluxo Alternativo

Este caso de uso não contém nenhum fluxo alternativo.

### Fluxo de exceção

#### E01 - Falha ao detalhar

O sistema apresenta a mensagem: "Falha ao detalhar os dados do jogador!", em seguida, retorna ao caso de uso [Gerenciar Jogador](UC-Gerenciar-Jogador).

## Pós-Condição

A conclusão deste caso de uso permite ao usuário detalhar os dados de um jogador.

## Regras do Negócio

Este caso de uso não contém nenhuma regra de negócio.

[e01]: UC-Jogador-Detalhar#e01---falha-ao-detalhar