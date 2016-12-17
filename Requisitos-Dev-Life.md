# Dev Life - Programação Consciente 

Este documento especifica os requisitos do jogo Dev Life - Programação Consciente, fornecendo aos envolvidos as informações necessárias para o projeto e implementação, assim como para a realização das funcionalidades, regras internas, e tecnologias do jogo.

## Requisitos funcionais - Dev Life

| **[código]**      | **[descrição]**     |
| :---------------- |:------------------- |
| **RF01**  | O jogo possui sistema de controle de cenas; |
| **RF02**  | O jogo possui sistema de interação do personagem com objetos; |
| **RF03**  | O jogo possui sistema de dialogo entre os personagens da cena; |
| **RF04**  | O jogo possui sistema de estado emocional para esposa (Camila); |
| **RF05**  | O jogo possui sistema de energia para limitar as ações do personagem; |
| **RF06**  | O jogo possui sistema de período de tempo; |
| **RF07**  | O jogo possui sistema de controle dos dias; |
| **RF08**  | O jogo possui sistema de controle dinheiro; |
| **RF09**  | O jogo possui sistema de dívidas; |
| **RF10**  | O jogo possui sistema de e-mail; |
| **RF11**  | O jogo possui sistema de estação de trabalh; |
| **RF12**  | O jogo possui sistema de notícias; |

## Regras de Negócios - Dev Life

| **[código]**      | **[descrição]**     |
| :---------------- |:------------------- |
| **RN01** | Após um ciclo do período do relógio, o dia será incrementado em 1; |
| **RN02** | O jogo irá armazenar apenas um jogo salvo; |
| **RN03** | O período do dia, sendo **manhã**, **tarde**, **noite** e **madrugada**; |
| **RN04** | O jogo controla 4 cenas, sendo **Abertura**, **Empresa**, **Casa**, **Computador** e **Fim**; |
| **RN05** | Se o jogador possuir 0 de energia, não será liberado ação de trabalhar; |

## Requisitos não funcionais (tecnológica) - Dev Life

| **[código]**      | **[descrição]**     |
| :---------------- |:------------------- |
| **RNF01** | O jogo foi desenvolvido para plataforma WEB; |
| **RNF02** | O jogo foi desenvolvido utilizando tecnologia C#(CSharp); |
| **RNF03** | O jogo foi desenvolvido utilizando tecnologia HTML5; |
| **RNF04** | O jogo foi desenvolvido utilizando Unity - Game Engine; |
| **RNF05** | O jogo utiliza recurso de responsividade de tela. |