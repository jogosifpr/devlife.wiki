### **Serviço de integração Dev Life X Galactus**

Listagem da especificação técnica para a criação do serviço de integração entre o Dev Life e o sistema Galactus.

### **Especificações:**

1. [**WWWForm** - Serviço de envio de dados para Galactus.](webservice-devlife)
1. [**REST/Jersey** - Serviço de recebimento de dados do Dev Life.](webservice-galactus)

### **Regras gerais para criação do serviço**

  - O serviço deve utilizar envio de dados com método POST;
  - A comunicação do serviço não deve conter um retorno, para não prejudicar no desempenho do gameplay;
  - Todas as exceções, incluído falhas como falta de parâmetros obrigatórios devem ser tratadas através do sistema Galactus, para que seja detectado no processo de execução e tomar as medidas necessárias dentro da aplicação;
  - As regras de negócio necessárias para o jogo deve satisfazer a execução do serviço, ou seja, todas as regras devem ser tratadas fora da execução do serviço, o jogo apenas enviara os dados ficando assim na responsabilidade do sistema Galactus tratar eventuais inconsistências relacionadas as regras internas do jogo;