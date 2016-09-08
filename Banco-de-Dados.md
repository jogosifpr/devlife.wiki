# Modelo Entidade Relacionamento - DevLife

![MER-DevLife](https://github.com/jogosifpr/devlife/blob/master/documentation/MER-DevLife.png)

## Dicionário de Dados

# Modelo Entidade Relacionamento - Galactus

![MER-Galactus](https://github.com/jogosifpr/devlife/blob/master/documentation/MER-Galactus.png)

## Dicionário de Dados

### Permissão - Tabela que define os dados armazenados as permissões dos jogadores
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da permissão  | SERIAL  |      | Não     |       |       | PK    | Sim
nome      | Nome da permissão    | VARCHAR | 15   | Não     |       |       |       | Não

### Turma - Tabela que define os dados armazenados de uma turma.
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da turma      | SERIAL  |      | Não     |       |       | PK    | Sim
nome      | Nome da turma        | VARCHAR | 55   | Não     |       |       |       | Não
ano       | Ano da turma         | INT     |      | Não     |       |       |       | Não
serial    | Serial de inscrição  | VARCHAR | 255  | Não     |       |       | Não   |

### Jogador - Tabela que define os dados armazenados de uma pessoa
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id             | Código do jogador   | SERIAL  |     | Não | |                             | PK | Sim
nome           | Nome do jogador     | VARCHAR | 255 | Não | |                             |    | Não
email          | E-mail (login)      | VARCHAR | 255 | Não | |                             |    | Não
senha          | Senha do jogador    | VARCHAR | 255 | Não | |                             |    | Não
dataNascimento | data de nascimento  | DATE    |     | Não | |                             |    | Não
cidade         | Cidade do jogador   | VARCHAR | 255 | Não | |                             |    | Não
estado         | Estado do jogador   | VARCHAR | 255 | Não | |                             |    | Não
id_permissao   | Código da permissão | SERIAL  |     | Não | | Referência tabela permissão |    | Não
id_gravacao    | Código da gravação  | SERIAL  |     | Sim | | Referência tabela gravação  |    | Não
id_turma       | Código da turma     | SERIAL  |     | Sim | | Referência tabela turma     |    | Não

### Gravação - Tabela que define os dados armazenados em relação histórico do jogo
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id        | Código da gravação        | SERIAL  | | Não     |       |       | PK    | Sim
concluido | Situação se foi concluido | BOOLEAN | | Não     | FALSE |       |       | Não
dataFim   | Data de conclusão         | DATE    | | Não     |       |       |       | Não

### Projeto - Tabela que define os dados armazenados de um projeto
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id         | Código do projeto                | SERIAL  |     | Não |                          |   | PK | Sim
nome       | Nome do projeto                  | VARCHAR | 255 | Não |                          |   |    | Não
area       | Area da sociedade do projeto     | VARCHAR | 55  | Não |                          |   |    | Não
influencia | Nível de influencia na sociedade | INT     |     | Não | Não pode ser maior que 5 | 0 |    | Não

### Comportamento - Tabela que define os dados armazenados em relação ao comportamento do jogador
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id               | Código da gravação                  | SERIAL    | | Não |   | | PK | Sim
cliqueGeral      | Quantidade de cliques no jogo       | INT       | | Não | 0 | |    | Não
cliqueEmail      | Quantidade de cliques no e-mail     | INT       | | Não | 0 | |    | Não
cliqueNavegador  | Quantidade de cliques no navegador  | INT       | | Não | 0 | |    | Não
cliqueProjeto    | Quantidade de cliques nos projetos  | INT       | | Não | 0 | |    | Não
cliqueTrabalho   | Quantidade de cliques no trabalho   | INT       | | Não | 0 | |    | Não
cliqueComputador | Quantidade de cliques no computador | INT       | | Não | 0 | |    | Não
dinheiro         | Quantidade de dinheiro do jogador   | INT       | | Não | 0 | |    | Não
despesa          | Quantidade de dívida do jogador     | INT       | | Não | 0 | |    | Não
socializacao     | Nível de socialização(de 0 a 3)     | INT       | | Não |   | |    | Não
dia              | Dia do jogo                         | INT       | | Não |   | |    | Não 
tempoDia         | Tempo para passar o dia em segundos | INT       | | Não |   | |    | Não
tempoJogo        | Tempo que foi levado para terminar  | TIME      | | Sim |   | |    | Não
data             | Data e hora interação (tempo real)  | TIMESTAMP | | Não |   | |    | Não

### Desempenho - Tabela que define os dados armazenados dos desempenhos dos jogadores nos projetos
Campo     | Descrição   | Tipo   | Tamanho | Nulo | Default | Regra | Chave | Unique
:--------:|:-----------:|:------:|:-------:|:----:|:-------:|:-----:|:-----:|:------: 
id          | Código da gravação  | SERIAL  | | Não |       |                            | PK | Sim
situacao    | Aceito ou recusado  | BOOLEAN | | Não | FALSE |                            |    | Não
progresso   | Sucesso obtido      | INT     | | Não |   0   |                            |    | Não
dia         | Dia do jogo         | INT     | | Não |       |                            |    | Não
id_gravacao | Código da gravação  | SERIAL  | | Sim |       | Referência tabela gravação |    | Não
id_projeto  | Código do projeto   | SERIAL  | | Sim |       | Referência tabela projeto  |    | Não

