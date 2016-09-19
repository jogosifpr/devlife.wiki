# Caso de uso - Criar permissão
- - - - 
## Descrição

Este caso de uso tem a finalidade de cadastrar uma permissão e garantir que seus dados estejam corretos.

## Atores Relacionados

1. Administrador: ator responsável por executar o caso de uso.

## Pré-condição

Para acessar esse caso de uso o usuário do sistema deve estar autenticado e identificado no sistema, ter executado o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao) e ter acesso de incluir permissão.

## Fluxo de Eventos

### Fluxo Básico

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** O caso de uso inicia quando o usuário aciona o fluxo alternativo [Criar permissão](UC-Gerenciar-Permissao#a01---criar-permissão) no caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao). | |
| | **F2.** O sistema, recebendo essa ação, apresenta a ficha de cadastro da permissão com os seguintes componentes: <ul><li>Um campo no formato texto com a legenda *Nome*; ([E01][e01])</li><li>Dois botões com as respectivas legendas:<ul><li>*Gravar*.</li><li>*Fechar*. ([A01][a01])</li></ul></li></ul> |
| **F3.** O usuário preenche o campo *Nome*, e aciona o botão **Gravar**; | |
| | **F4.** O sistema, recebendo essa ação, executa os seguintes passos:<ul><li>Gera o código da permissão;</li><li>Grava as informações no banco de dados; ([E02][e02])</li><li>Emite a mensagem: "Dados gravados com sucesso!";</li><li>Retorna ao caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).</li></ul>|

### Fluxo Alternativo

#### A01 - Fechar

O fluxo alternativo inicia quando o usuário clica no botão *Fechar*. O sistema, recebendo essa ação, retorna para o caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissao).

### Fluxo de exceção

#### E01 - Nome em branco

O sistema destaca o campo *Nome*, apresenta a mensagem: "O campo *Nome* não foi preenchido!" e coloca o foco no campo para que o usuário possa preenchê-lo.

#### E02 - Falha ao gravar

O sistema apresenta a mensagem: "Falha ao gravar os dados da permissão!".

## Pós-Condição

A conclusão deste caso de uso permite ao usuário cadastrar uma nova permissão e disponibiliza suas informações para seleção no caso de uso [Gerenciar Permissão](UC-Gerenciar-Permissão).

## Regras do Negócio

1. O campo *Nome* aceita somente letras (exceto apóstrofe, hífen e *underline*), maiúsculas ou minúsculas, e está limitado a 15 caracteres;

[a01]: UC-Permissao-Criar#a01---fechar

[e01]: UC-Permissao-Criar#e01---nome-em-branco
[e02]: UC-Permissao-Criar#e02---falha-ao-gravar