### **Serviço de Comunicação**

- **Função:** Serviço para receber e validar os dados do Dev Life, a fim de atender as necessidades de armazenamento no banco de dados.
- **Parâmetros:**	
      1. *[obrigatório]* Dia do jogo;
      1. *[obrigatório]* Data do envio;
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

#### **Método de Inserir**

- **Nome:** Jogo.java
- **Função:** Receber os dados enviados pelo Dev Life e armazenar no banco de dados.

```java
import java.util.ArrayList;
import java.util.Calendar;

import javax.ws.rs.Consumes;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.MultivaluedMap;

import modelo.Comportamento;
import modelo.Desempenho;
import conexao.DaoEntity;

@Path("/jogo")
public class Jogo {

	// Declarando os comportamentos do jogo.
	private String dia, tempoDia, dinheiro, despesa, socializacao;
	
	//Declarando os itens da lista de desempenho dos jogadores.
	private ArrayList<String> situacao = new ArrayList<String>();
	private ArrayList<String> projeto = new ArrayList<String>();
	private ArrayList<String> progresso = new ArrayList<String>();
	
	// Declarando as entidades que vão inserir as informações no banco de dados.
	private DaoEntity<Integer, Comportamento> daoComportamento = new DaoEntity<Integer, Comportamento>(Comportamento.class);
	private DaoEntity<Integer, Desempenho> daoDesempenho = new DaoEntity<Integer, Desempenho>(Desempenho.class);
	
	@POST
	@Consumes(MediaType.APPLICATION_FORM_URLENCODED)
	@Path("/webservice")
	public void inserir(MultivaluedMap<String, String> parametros){
		
		// Comportamento
		dia = parametros.getFirst("dia");
		dinheiro = parametros.getFirst("dinheiro");
		despesa = parametros.getFirst("despesa");
		tempoDia = parametros.getFirst("tempoDia");
		socializacao = parametros.getFirst("socializacao");
		
		if(isValidoComportameto()){
			Comportamento comportamento = new Comportamento();
			comportamento.setData(Calendar.getInstance());
			comportamento.setDia(Integer.parseInt(dia));
			comportamento.setDinheiro(Integer.parseInt(dinheiro));
			comportamento.setDespesa(Integer.parseInt(despesa));
			comportamento.setTempoDia(Integer.parseInt(tempoDia));
			comportamento.setSocializacao(Integer.parseInt(socializacao));
			comportamento.setCliqueGeral(Integer.parseInt(parametros.getFirst("cliqueGeral")));
			comportamento.setCliqueEmail(Integer.parseInt(parametros.getFirst("cliqueEmail")));
			comportamento.setCliqueProjeto(Integer.parseInt(parametros.getFirst("cliqueProjeto")));
			comportamento.setCliqueTrabalho(Integer.parseInt(parametros.getFirst("cliqueTrabalho")));
			comportamento.setCliqueNavegador(Integer.parseInt(parametros.getFirst("cliqueNavegador")));
			comportamento.setCliqueComputador(Integer.parseInt(parametros.getFirst("cliqueComputador")));
			daoComportamento.salvar(comportamento);
		}

		// Desempenho
		situacao.addAll(parametros.get("desempenho_status[]"));
		projeto.addAll(parametros.get("desempenho_projeto[]"));
		progresso.addAll(parametros.get("desempenho_progresso[]"));
		
		for(int i = 0; i<projeto.size(); i++){
			if(isValidoDesempenho(situacao.get(i), projeto.get(i), progresso.get(i))){
				Desempenho desempenho = new Desempenho();
				desempenho.setDia(Integer.parseInt(dia));
				desempenho.setAceito(Boolean.valueOf(situacao.get(i)));
				desempenho.setProgresso(Integer.parseInt(progresso.get(i)));
				daoDesempenho.salvar(desempenho);
			}
		}
	}
	
	// Verificando inconsistência no comportamento do jogador, os cliques por padrão serão 0.
	private boolean isValidoComportameto(){
		return dia!=null && tempoDia!=null && dinheiro!=null && despesa!=null && socializacao!=null;
	}
	
	// Verificando inconsistência no desempenho do jogador.	
	private boolean isValidoDesempenho(String aceito, String projeto, String progresso){
		return aceito!=null && projeto!=null && progresso!=null;
	}
}
```