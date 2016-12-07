### **Serviço de Comunicação**

- **Função:** Serviço para receber e validar os dados do Dev Life, a fim de atender as necessidades de armazenamento no banco de dados.
- **Parâmetros:**	
      1. *[obrigatório]* Data do envio;
      1. *[obrigatório - Default 1]* Dia do jogo;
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
      1. *[não obrigatório ]* Conclusão do jogo;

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
	private String geral, email, projeto, trabalho, navegador, computador;
	
	//Declarando os itens da lista de desempenho dos jogadores.
	private ArrayList<String> situacoes = new ArrayList<String>();
	private ArrayList<String> projetos = new ArrayList<String>();
	private ArrayList<String> progressos = new ArrayList<String>();
	
	// Declarando as entidades que vão inserir as informações no banco de dados.
	private DaoEntity<Integer, Comportamento> daoComportamento;
	private DaoEntity<Integer, Desempenho> daoDesempenho;
	
	@POST
	@Consumes(MediaType.APPLICATION_FORM_URLENCODED)
	@Path("/webservice")
	public void inserir(MultivaluedMap<String, String> parametros){
		
		daoUsuario = new DaoEntity<Integer, Usuario>(Usuario.class);
		daoProjeto = new DaoEntity<Integer, Projeto>(Projeto.class);
		daoGravacao = new DaoEntity<Integer, Gravacao>(Gravacao.class);
		daoComportamento = new DaoEntity<Integer, Comportamento>(Comportamento.class);
		daoDesempenho = new DaoEntity<Integer, Desempenho>(Desempenho.class);
		
		idUsuario = parametros.getFirst("id");
		
		if(idUsuario!=null){
			
			// Comportamento
			dia = parametros.getFirst("dia");
			dinheiro = parametros.getFirst("dinheiro");
			despesa = parametros.getFirst("despesa");
			tempoDia = parametros.getFirst("tempoDia");
			socializacao = parametros.getFirst("socializacao");
			geral = parametros.getFirst("cliqueGeral");
			email = parametros.getFirst("cliqueEmail"); 
			projeto = parametros.getFirst("cliqueProjeto");
			trabalho = parametros.getFirst("cliqueTrabalho");
			navegador = parametros.getFirst("cliqueNavegador");
			computador = parametros.getFirst("cliqueComputador");
			
			// Usuário
			Usuario usuario = daoUsuario.getById(Integer.parseInt(idUsuario));
			usuario = this.iniciar(usuario);
			
			if(isValidoComportameto()){
				Comportamento comportamento = new Comportamento();
				comportamento.setData(Calendar.getInstance());
				comportamento.setDia(Integer.parseInt(dia));
				comportamento.setDinheiro(Integer.parseInt(dinheiro));
				comportamento.setDespesa(Integer.parseInt(despesa));
				comportamento.setTempoDia(Integer.parseInt(tempoDia));
				comportamento.setSocializacao(Integer.parseInt(socializacao));
				comportamento.setCliqueGeral(Integer.parseInt(geral));
				comportamento.setCliqueEmail(Integer.parseInt(email));
				comportamento.setCliqueProjeto(Integer.parseInt(projeto));
				comportamento.setCliqueTrabalho(Integer.parseInt(trabalho));
				comportamento.setCliqueNavegador(Integer.parseInt(navegador));
				comportamento.setCliqueComputador(Integer.parseInt(computador));
				comportamento.setGravacao(usuario.getGravacao());
				daoComportamento.salvar(comportamento);
			}
	
			// Desempenho
			situacoes.addAll(parametros.get("desempenho_situacao[]"));
			projetos.addAll(parametros.get("desempenho_projeto[]"));
			progressos.addAll(parametros.get("desempenho_progresso[]"));
			
			for(int i = 0; i<projetos.size(); i++){
				if(isValidoDesempenho(situacoes.get(i), projetos.get(i), progressos.get(i))){
					Desempenho desempenho = new Desempenho();
					desempenho.setDia(Integer.parseInt(dia));
					desempenho.setProjeto(daoProjeto.getById(Integer.parseInt(projetos.get(i))));
					desempenho.setSituacao(Boolean.valueOf(situacoes.get(i)));
					if(progressos.get(i).equals("0")) desempenho.setProgresso(1); 
					else desempenho.setProgresso(Integer.parseInt(progressos.get(i)));
					desempenho.setGravacao(usuario.getGravacao());
					daoDesempenho.salvar(desempenho);
				}
			}
			
			if(parametros.getFirst("conclusao")!=null){
                                this.fim(usuario, parametros.getFirst("conclusao"));
                        }
		}
	}
	
	// Verificando inconsistência no comportamento do jogador.
	private boolean isValidoComportameto(){
		return tempoDia!=null && dinheiro!=null && despesa!=null && socializacao!=null;
	}
	
	// Verificando inconsistência no desempenho do jogador.	
	private boolean isValidoDesempenho(String aceito, String projeto, String progresso){
		return aceito!=null && projeto!=null && progresso!=null;
	}
	
	private Usuario iniciar(Usuario usuario){
		
		if(dia!=null){
			if(dia.equals("1")){
				if(usuario.getGravacao() != null) daoGravacao.reset(usuario);
				Gravacao gravacao = new Gravacao();
				daoGravacao.salvar(gravacao);
				usuario.setGravacao(gravacao);
				daoUsuario.atualizar(usuario);
			}
		}
		
		return usuario;
	}
	
	private void fim(Usuario usuario, String cenario){

		Conclusao conclusao = Conclusao.valueOf(cenario);
		
		switch(conclusao){
			case CONCLUIDO : usuario.getGravacao().setStatus(Conclusao.CONCLUIDO);
				break;
			case FINANCEIRO : usuario.getGravacao().setStatus(Conclusao.FINANCEIRO);
				break;
			case SOCIAL : usuario.getGravacao().setStatus(Conclusao.SOCIAL);
				break;
			default : usuario.getGravacao().setStatus(Conclusao.CONCLUIDO);
		}

		usuario.getGravacao().setDataFim(new Date());
		
		daoUsuario.atualizar(usuario);
	}
}
```