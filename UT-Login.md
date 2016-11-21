# Caso de teste - Login de autenticação
- - - - 
## Descrição

Este caso de teste tem a finalidade de validar autenticação no sistema, no qual é identificado o usuário da aplicação para liberar o seu devido acesso.

### Fluxo da Tarefa

| **[ator]**        | **[sistema]**       |
| :---------------- |:------------------- |
| **F1.** Realiza preenchimento de e-mail e senha que não existe no sistema; | **F2.** Após realizar a busca pelo acesso do e-mail e senha solicitado, o sistema não encontrado está identificação, lança uma mensagem de erro na tela: "E-mail ou senha incorreto!"; |
| **F3.** Realiza preechimento do e-mail que existente no sistema, porém, com uma senha incorreta; | **F4.** Lança uma busca pelo e-mail, em seguida, verifica se senha criptografada em SHA-256 é compativel com cadastrada no sistema, então lança uma mensagem de erro na tela: "E-mail ou senha incorreto!";  |
| **F5.** Realiza preenchimento do e-mail incorreto, porém com uma senha existente no sistema;  | **F6.** |
| **F7.**  | **F8.** |