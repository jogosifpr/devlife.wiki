### **Serviço de Comunicação**

- **Função:** Serviço para enviar os dados do Dev Life a cada dia que foi passado durante o jogo, a fim de atender as necessidades de integração com o Galactus.
- **Entradas:**	
- **Desempenho**
      1. *[obrigatório]* Dia do jogo;
      1. *[obrigatório - Desempenho]* Id do projeto;
      1. *[obrigatório - Desempenho]* Situação do projeto;
      1. *[obrigatório - Desempenho]* Progresso do projeto;      
      1. *[obrigatório - Comportamento]* Dinheiro obtido pelo jogador;
      1. *[obrigatório - Comportamento]* Nível de socialização do jogador;
      1. *[obrigatório - Comportamento]* Quantidade de despesas do jogador;
      1. *[obrigatório - Comportamento]* Tempo em segundos do dia do jogo;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados em geral;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados no e-mail;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados no projeto;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados no trabalho;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados no navegador;
      1. *[obrigatório - Comportamento - Default 0]* Cliques realizados no computador;

#### **Método de Comportamento**

- **Nome:** Comportamento.cs
- **Função:** Levantar os dados relacionados ao comportamento dos jogadores durante o gameplay.

```csharp
    // Declarando os contadores de tempo e cliques.
    public static int tempoDia;
    public static int cliqueGeral;
    public static int cliqueEmail;
    public static int cliqueTrabalho;
    public static int cliqueProjeto;
    public static int cliqueNavegador;
    public static int cliqueComputador;

    // Declarando os tipos de clique.
    public enum Clique { GERAL, EMAIL, TRABALHO, PROJETO, NAVEGADOR, COMPUTADOR }

    // Método padrão de inicialização.
    void Start() {
        //Chamando método a cada segundo do jogo.
        InvokeRepeating("Tempo", 1f, 1f);
    }

    // Método para contar os segungos passado pelo dia durante o jogo.
    void Tempo() { tempoDia++; }

    // Método para obter clique geral.
    void OnMouseDown() { Obter(Clique.GERAL); }

    // Método para obter o tipo de clique.
    public static void Obter(Clique acao) {

        switch (acao) {
            case Clique.GERAL:
                cliqueGeral++;
                break;
            case Clique.EMAIL:
                cliqueEmail++;
                break;
            case Clique.PROJETO:
                cliqueProjeto++;
                break;
            case Clique.TRABALHO:
                cliqueTrabalho++;
                break;
            case Clique.NAVEGADOR:
                cliqueNavegador++;
                break;
            case Clique.COMPUTADOR:
                cliqueComputador++;
                break;
        }
    }

    // Método para reiniciar os contadores.
    public static void Reiniciar(){
        tempoDia = 0;
        cliqueGeral = 0;
        cliqueEmail = 0;
        cliqueProjeto = 0;
        cliqueTrabalho = 0;
        cliqueNavegador = 0;
        cliqueComputador = 0;
    }

    // Métodos para obter os dados do comportamento.
    public static int ObterTempo() { return tempoDia; }
    public static int ObterGeral() { return cliqueGeral; }
    public static int ObterEmail() { return cliqueEmail; }
    public static int ObterProjeto() { return cliqueProjeto; }
    public static int ObterTrabalho() { return cliqueTrabalho; }
    public static int ObterNavegador() { return cliqueNavegador; }
    public static int ObterComputador() { return cliqueComputador; }
```

#### **Método de Desempenho**

- **Nome:** Desempenho.cs
- **Função:** Levantar os dados relacionados ao desempenho referentes aos projetos executados pelos jogadores durante o gameplay.

```csharp
    // Declarando lista que vai armazenar os projetos.
    private static ArrayList listaProjetos = new ArrayList();

    // Declarando classe projeto.
    public class Projeto{

        // Declarando situacao(aceito/recusado), id e progresso do projeto.
        public bool situacao;
        public int idProjeto;
        public int progresso;

        // Método construtor.
        public Projeto(bool _situacao, int _idProjeto, int _progresso){
            this.situacao = _situacao;
            this.idProjeto = _idProjeto;
            this.progresso = _progresso;
        }
    }

    // Método para adicionar projeto na lista.
    public static void AddProjeto(bool _aceito, int _idProjeto, int _progresso){
        listaProjetos.Add(new Projeto(_aceito, _idProjeto, _progresso));
    }

    // Método para reiniciar a lista.
    public static void Reiniciar(){
        listaProjetos.Clear();
    }

    // Método para retornar os projetos da lista.
    public static ArrayList Lista(){
        return listaProjetos;
    }
```

#### **Método de Envio**

- **Nome:** WebService.cs
- **Função:** Enviar os dados para aplicação Galactus.

```csharp
    // Declarando o url que irá realizar comunicação via websercice.
    private static string url = "http://galactus.sytes.net:8080/Galactus/rest/jogo/webservice";

    // Método para enviar os dados.
    public static void Enviar(){
        
        WWWForm form = new WWWForm();

        // Comportamento
        form.AddField("dia", Data.ObterData());
        form.AddField("dinheiro", Dinheiro.ObterValor());
        form.AddField("despesa", Financeiro.ObterDespesa());
        form.AddField("tempoDia", Comportamento.ObterTempo());
        form.AddField("socializacao", Sentimento.ObterSocializacao());
        form.AddField("cliqueGeral", Comportamento.ObterGeral());
        form.AddField("cliqueEmail", Comportamento.ObterEmail());
        form.AddField("cliqueProjeto", Comportamento.ObterProjeto());
        form.AddField("cliqueTrabalho", Comportamento.ObterTrabalho());
        form.AddField("cliqueNavegador", Comportamento.ObterNavegador());
        form.AddField("cliqueComputador", Comportamento.ObterComputador());
        Comportamento.Reiniciar();

        // Desempenho
        foreach (Desempenho.Projeto objeto in Desempenho.Lista()){
            form.AddField("desempenho_situacao[]", objeto.situacao.ToString());
            form.AddField("desempenho_projeto[]", objeto.idProjeto);
            form.AddField("desempenho_progresso[]", objeto.progresso);
        }
        Desempenho.Reiniciar();

        // Enviando os dados do form através do método post.
        WWW envio = new WWW(url, form.data, form.headers);
```