# Análise e Especificação de Requisitos

Especificação técnica para a criação do serviço de integração entre o Dev Life e o sistema Galactus, para isto, foi utilizado o consumo do webservice do Unity - Game Engine para uma aplicação Java, no qual é demostrado abaixo.

### **Especificações:**

1. [**Dev Life** - Desenvolvimento do jogo para WEB.](requisitos-dev-life)
1. [**Galactus** - Desenvolvimento da aplicação WEB.](requisitos-galactus)

### **Definições**

  - Requisitos funcionais: Eles vão estabelecer como o sistema vai agir, e o que deve fazer;
  - Requisitos não funcionais (tecnológica): Definem as propriedades do sistema e suas restrições;
  - Regras de negócios: Define a forma de fazer o negócio, regras, e normas do sistema.

## Requisitos funcionais - Dev Life

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RF01**  | O jogo deve coletar dados do jogador durante seu gameplay. |

## Requisitos funcionais - Galactus

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RF01**  | O sistema deve cadastrar, alterar, remover e visualizar Turma; |
| **RF02**  | O sistema deve cadastrar, alterar, remover e visualizar Aluno; |
| **RF03**  | O sistema deve cadastrar, alterar, remover e visualizar Professor; |
| **RF04**  | O sistema deve considerar os tipos de acesso Professor, Aluno e Admin; |
| **RF05**  | O sistema deve captar dados do jogo via Web Service; |
| **RF06**  | O sistema deve elaborar de gráficos e estatísticas; |
| **RF07**  | O sistema deve realizar controle de permissão de acesso; |
| **RF08**  | O sistema deve realizar controle de autenticação; |
| **RF09**  | O sistema deve acompanhar os dados levantados pelo jogador; |
| **RF10**  | O sistema deve exibir o feedback dos dados para os jogadores; |
| **RF11**  | O sistema deve exibir comparação entre turmas; |
| **RF12**  | O sistema deve exibir comparação entre o perfil dos jogadores de maneira facetada; |
| **RF13**  | O sistema deve exibir os trabalhos aceitos/realizados pelo jogador; |
| **RF14**  | O sistema deve exibir áreas afetadas pela tecnologia na sociedade; |
| **RF15**  | O sistema deve exibir padrão de comportamento dos jogadores; |
| **RF16**  | O sistema deve exibir informações dos jogadores que completaram o jogo; |
| **RF17**  | Os jogadores somente deverão conter um tipo de acesso; |
| **RF18**  | O sistema deve possibilitar acesso ao jogo pelo navegador. |

## Regras de Negócios - Dev Life

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RN01** | Se não possuir conexão via internet não será possível jogar. |
| **RN02** | É necessário estar autenticado para poder jogar. |

## Regras de Negócios - Galactus

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RN01** | Para se cadastrar no sistema o usuário deverá aceitar os termos de uso do sistema; |
| **RN02** | Os dados os usuários devem ser anônimos no sistema; |
| **RN03** | Um usuário do tipo Aluno só pode ver os seus próprios dados. |
| **RN04** | Um Aluno não precisa fazer parte de uma Turma para poder utilizar o sistema. |

## Requisitos não funcionais (tecnológica) - Dev Life

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RNF01** | O jogo foi desenvolvido através da Unity Game Engine; |
| **RNF02** | O jogo foi desenvolvido utilizando tecnologia C#(C-Sharp); |
| **RNF03** | O jogo foi inserido na plataforma web utilizando tecnologia HTML5; |
| **RNF04** | O jogo deve possuir comunicação com outras aplicações via WebService.  |

## Requisitos não funcionais (tecnológica) - Galactus

| **[Código]**      | **[Descrição]**     |
| :---------------- |:------------------- |
| **RNF01** | O sistema deve ser desenvolvido com base na tecnologia JavaServer Faces(JSF); |
| **RNF02** | O sistema deve possuir complemento no desenvolvimento utilizando tecnologia PrimeFaces; |
| **RNF03** | O sistema deve possuir complemento no front-end utilizando o framework Bootstrap; |
| **RNF04** | O sistema deve possuir banco de dados para armazenamento das informações utilizando PostgreSQL; |
| **RNF05** | O sistema utiliza framework para o mapeamento objeto-relacional da linguagem Java utilizando Hibernate; |
| **RNF06** | O sistema deve possuir gráficos estatísticos utilizando plugins da biblioteca jQuery; |
| **RNF07** | O sistema deve manter o funcionamento da aplicação na web utilizando o servidor Apache Tomcat; |
| **RNF08** | A interface do projeto será com base em uma Dashboard; |
| **RNF09** | O Layout deve possuir elementos de User Interface baseado em Jogos; |
| **RNF10** | O sistema deve gerenciar as dependências utilizando Maven. |