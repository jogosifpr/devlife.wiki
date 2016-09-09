# Modelo Entidade Relacionamento - DevLife

![MER-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/MER-DevLife.png)

## Dicionário de Dados

<details>
<summary>Tutorial - Define as instruções que serão exibidas para os jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-DevLife-Tutorial.png)     
</details>

<details>
<summary>Notícia - Define as notícias que serão exibidas para os jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-DevLife-Noticia.png)     
</details>

<details>
<summary>Diálogo - Define os diálogos que serão exibidas para os jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-DevLife-Dialogo.png)     
</details>

<details>
<summary>Projeto - Define os projetos que serão exibidos para os jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-DevLife-Projeto.png)     
</details>

<details>
<summary>E-mail - Define os e-mail que serão exibidos para os jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-DevLife-Email.png)     
</details>

<!--
### Tutorial - Define as instruções que serão exibidas para os jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código do tutorial | SERIAL  |     | Não | | | PK | Sim
texto     | Texto do tutorial  | VARCHAR | 55  | Não | | |    | Não

### Notícia - Define as notícias que serão exibidas para os jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da notícia | SERIAL  |     | Não | | | PK | Sim
titulo    | Título da notícia | VARCHAR | 15  | Não | | |    | Não
texto     | Texto da notícia  | VARCHAR | 255 | Não | | |    | Não

### Diálogo - Define os diálogos que serão exibidas para os jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id         | Código do diálogo  | SERIAL  |     | Não | | | PK | Sim
personagem | Nome do personagem | VARCHAR | 15  | Não | | |    | Não
texto      | Texto do diálogo   | VARCHAR | 255 | Não | | |    | Não
foto       | Foto do personagem | BYTEA   |     | Não | | |    | Não

### Projeto - Define os projetos que serão exibidos para os jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id          | Código do projeto    | SERIAL  |    | Não |       |                           | PK | Sim
titulo      | Título do projeto    | VARCHAR | 15 | Não |       |                           |    | Não
descricao   | Descrição do projeto | VARCHAR | 25 | Não |       |                           |    | Não
tempo       | Prazo para entregar  | INTEGER |    | Não |       |                           |    | Não
dificuldade | Nível de dificuldade | VARCHAR | 10 | Não |       |                           |    | Não
valor       | Valor do projeto     | INTEGER |    | Não |       |                           |    | Não
influencia  | Positivo ou negativo | BOOLEAN |    | Não | FALSE |                           |    | Não
id_noticia  | Código da notícia    | SERIAL  |    | Não |       | Referência tabela noticia |    | Não
id_dialogo  | Código do diálogo    | SERIAL  |    | Não |       | Referência tabela dialogo |    | Não

### E-mail - Define os e-mail que serão exibidos para os jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id         | Código do e-mail   | SERIAL  |     | Não | |                           | PK | Sim
assunto    | Titulo do e-mail   | VARCHAR | 25  | Não | |                           |    | Não
remetente  | Dono do e-mail     | VARCHAR | 15  | Não | |                           |    | Não
endereco   | Endereço do e-mail | VARCHAR | 25  | Não | |                           |    | Não
perfil     | Dados do remetente | VARCHAR | 25  | Não | |                           |    | Não
corpo      | Corpo do e-mail    | VARCHAR | 255 | Não | |                           |    | Não
data       | Dia do envio       | INTEGER |     | Não | |                           |    | Não
id_projeto | Código do projeto  | SERIAL  |     | Não | | Referência tabela projeto |    | Não
id_noticia | Código da notícia  | SERIAL  |     | Não | | Referência tabela noticia |    | Não
-->
# Modelo Entidade Relacionamento - Galactus

![MER-Galactus](https://github.com/jogosifpr/devlife/blob/master/documentation/MER-Galactus.png)

## Dicionário de Dados

<details>
<summary>Permissão - Define as permissões dos jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Permissao.png)     
</details>

<details>
<summary>### Turma - Define as turmas que os jogadores são inseridos (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Turma.png)     
</details>

<details>
<summary>Jogador - Define os dados dos jogadores (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Jogador.png)     
</details>

<details>
<summary>Gravação - Define o histórico do jogo (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Gravacao.png)     
</details>

<details>
<summary>Projeto - Define os dados de um projeto (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Projeto.png)     
</details>

<details>
<summary>Comportamento - Define os dados em relação ao comportamento do jogador (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Comportamento.png)     
</details>

<details>
<summary>Desempenho - Define os desempenhos dos jogadores nos projetos (Clique)</summary>
![TABLE-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/TABLE-Galactus-Desempenho.png)     
</details>

<!--
### Permissão - Define as permissões dos jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da permissão  | SERIAL  |      | Não     |       |       | PK    | Sim
nome      | Nome da permissão    | VARCHAR | 15   | Não     |       |       |       | Não

### Turma - Define as turmas que os jogadores são inseridos
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da turma      | SERIAL  |      | Não     |       |       | PK    | Sim
nome      | Nome da turma        | VARCHAR | 55   | Não     |       |       |       | Não
ano       | Ano da turma         | INTEGER |      | Não     |       |       |       | Não
serial    | Serial de inscrição  | VARCHAR | 255  | Não     |       |       | Não   |

### Jogador - Define os dados dos jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id             | Código do jogador   | SERIAL  |     | Não | |                             | PK | Sim
nome           | Nome do jogador     | VARCHAR | 255 | Não | |                             |    | Não
email          | E-mail (login)      | VARCHAR | 255 | Não | |                             |    | Não
senha          | Senha do jogador    | VARCHAR | 255 | Não | |                             |    | Não
dataNascimento | Data de nascimento  | DATE    |     | Não | |                             |    | Não
cidade         | Cidade do jogador   | VARCHAR | 255 | Não | |                             |    | Não
estado         | Estado do jogador   | VARCHAR | 255 | Não | |                             |    | Não
id_permissao   | Código da permissão | SERIAL  |     | Não | | Referência tabela permissao |    | Não
id_gravacao    | Código da gravação  | SERIAL  |     | Sim | | Referência tabela gravacao  |    | Não
id_turma       | Código da turma     | SERIAL  |     | Sim | | Referência tabela turma     |    | Não

### Gravação - Define o histórico do jogo
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da gravação        | SERIAL  | | Não     |       |       | PK    | Sim
concluido | Se foi concluído ou não   | BOOLEAN | | Não     | FALSE |       |       | Não
dataFim   | Data de conclusão         | DATE    | | Não     |       |       |       | Não

### Projeto - Define os dados de um projeto
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id         | Código do projeto                | SERIAL  |     | Não |   |                          | PK | Sim
nome       | Nome do projeto                  | VARCHAR | 255 | Não |   |                          |    | Não
area       | Área da sociedade do projeto     | VARCHAR | 55  | Não |   |                          |    | Não
influencia | Nível de influência na sociedade | INTEGER |     | Não | 0 | Não pode ser maior que 5 |    | Não

### Comportamento - Define os dados em relação ao comportamento do jogador
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id               | Código do comportamento                | SERIAL    | | Não |   | | PK | Sim
cliqueGeral      | Quantidade de cliques no jogo          | INTEGER   | | Não | 0 | |    | Não
cliqueEmail      | Quantidade de cliques no e-mail        | INTEGER   | | Não | 0 | |    | Não
cliqueNavegador  | Quantidade de cliques no navegador     | INTEGER   | | Não | 0 | |    | Não
cliqueProjeto    | Quantidade de cliques nos projetos     | INTEGER   | | Não | 0 | |    | Não
cliqueTrabalho   | Quantidade de cliques no trabalho      | INTEGER   | | Não | 0 | |    | Não
cliqueComputador | Quantidade de cliques no computador    | INTEGER   | | Não | 0 | |    | Não
dinheiro         | Quantidade de dinheiro do jogador      | INTEGER   | | Não | 0 | |    | Não
despesa          | Quantidade de dívida do jogador        | INTEGER   | | Não | 0 | |    | Não
socializacao     | Nível de socialização(de 0 a 3)        | INTEGER   | | Não |   | |    | Não
dia              | Dia do jogo                            | INTEGER   | | Não |   | |    | Não 
tempoDia         | Tempo(segundos) para passar o dia      | INTEGER   | | Não |   | |    | Não
tempoJogo        | Tempo que foi levado para terminar     | TIME      | | Sim |   | |    | Não
data             | Data e hora da interação (tempo real)  | TIMESTAMP | | Não |   | |    | Não

### Desempenho - Define os desempenhos dos jogadores nos projetos
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id          | Código do desempenho | SERIAL  | | Não |       |                            | PK | Sim
situacao    | Aceito ou recusado   | BOOLEAN | | Não | FALSE |                            |    | Não
progresso   | Sucesso obtido       | INTEGER | | Não |   0   |                            |    | Não
dia         | Dia do jogo          | INTEGER | | Não |       |                            |    | Não
id_gravacao | Código da gravação   | SERIAL  | | Sim |       | Referência tabela gravacao |    | Não
id_projeto  | Código do projeto    | SERIAL  | | Sim |       | Referência tabela projeto  |    | Não
-->