### **Planejamento de Riscos**

Este documento específica os riscos relacionados ao desenvolvimento do projeto, no qual seu objetivo é elaborar a listagem de possíveis problemas e dificuldades que poderia afetar o projeto integrador durante sua fase de crianção, de tal forma que através deste planejamento, seja capaz de prevenir tais comportamentos que ocorreram ao longo do tempo.


![Risk-Management](https://github.com/jogosifpr/devlife/blob/master/documentation/Risk-Management.png)

### **Especificações:**

#### **Game Engine**

A game engine pode se tornar um risco positivo ou negativo dependendo dos tipos de atualizações que sairem durante a fase de criação do projeto, pois ela pode trazer melhorias em relação ao jogo que foi desenvolvido ou manutenção do mesmo, devido alguns trechos de códigos entrarem em deprecated. 

O resultado desse risco irá possuir impacto no prazo de entrega, pois ocorre retrabalho de funcionalidades que já estão implementadas, porém, é possível diminuir a probabilidade de ocorrer se optar em utilizar apenas uma versão homologada para o desenvolvimento do projeto até sua fase final.

#### **Webservice**

O webserivce é uma parte muito importamente do projeto, pois depende dela para realizar a integração entre uma aplicação java com um jogo desenvolvido em unity, este serviço deve funcionar independente da quantidade de acessos ao jogo, pois deve ser registrado os dados do comportamento, desempenho e influência que os jogadores realizaram durante o gameplay. 

A probabilidade desse risco é possível medir através do tipo de servidor que será hospedado aplicação, desta forma, o impacto de perca de dados do jogadores seja o minimo possível para elaboração da análise dos mesmos.

#### **Performace**

A performace é indispensavel para o jogo, pois ela vai estar sendo o medidor de qualidade do produto para os jogadores, este risco é considerado negativo, pois deve ser elaborado código limpo e eficaz para diminuir o tempo de processamento do jogo. 

É possível manipular a performace com auxilio da game engine, sendo assim diminuir a probabilidade desse risco, no qual irá impactar em lentidões, erros e mal funcionamento dos eventos do jogo.

#### **Navegador**

O navegador é responsavel por exibir aplicação web, no qual o projeto deverá realziar o homologação de desenvolvimento em um determinado navegador e versão do mesmo, o risco é negativo, pois pode ocorrer erros e desorganização do layout.

#### **Bibliotecas**

As bibliotecas do projeto são responsaveis por demostrarem os dados através de gráficos, sendo assim possível transformar dados em informação, com objetivo de adquirir conhecimento através da análise dos jogadores. 

É importante não depender de uma bibliotecas que utilizam licensa ou links para manter seu funcionamento, mesmo que seja de forma gratuita, existe grande possibilidade do serviço sair fora do ar, o que impacta na demostração dos dados que estão no banco.

#### **Servidor**

O servior é uma importante decisão do projeto, pois a escolha de um hospedeiro que não possui configurações necessárias para suprimir as condições do jogo para aplicação java, irá impactar em instabilidades, erros de conexão, prejudicando tanto o para o jogador, como também para o webservice, que não será coletado os dados dos jogadores corretamente.

