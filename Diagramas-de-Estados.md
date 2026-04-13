---

## Diagrama de estados da Classe "Administrador"
```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoCriado : cadastrar(ID, login, senha)
    
    SendoCriado --> Registrado : [dados válidos] / salvar()
    SendoCriado --> [*] : [dados inválidos]

    state Registrado {
        [*] --> Deslogado
        
        Deslogado --> Autenticando : login(login, senha)
        
        state Autenticando {
            [*] --> Validando
            Validando --> Conectado : [sucesso]
            Validando --> Deslogado : [falha]
        }
        
        state Conectado {
            [*] --> AguardandoAcao
            
            AguardandoAcao --> GerenciandoCinema : cadastrarCinema()
            GerenciandoCinema --> AguardandoAcao
            
            AguardandoAcao --> GerenciandoSala : gerenciarSala()
            GerenciandoSala --> AguardandoAcao
            
            AguardandoAcao --> GerenciandoFilme : gerenciarFilme()
            GerenciandoFilme --> AguardandoAcao
            
            AguardandoAcao --> GerenciandoSessao : gerenciarSessao()
            GerenciandoSessao --> AguardandoAcao
            
            AguardandoAcao --> GerandoRelatorio : gerarRelatorio()
            GerandoRelatorio --> AguardandoAcao
        }
        
        Conectado --> Deslogado : logout()
    }

    Registrado --> [*] : excluirConta()
```


---
## Diagrama de estados da Classe "Cinema"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> EmCadastro: Administrador inicia "Cadastrar Cinema"
    
    state EmCadastro {
        [*] --> PreenchendoDados: Exibir formulário
        PreenchendoDados --> Validando: confirmarCadastro()
        Validando --> PreenchendoDados: [dados inválidos ou duplicados] / Notificar erro
    }

    EmCadastro --> Ativo: [dados válidos] / salvarDados()
    
    state Ativo {
        [*] --> SemSalas
        SemSalas --> ComSalas: cadastrarSala()
        ComSalas --> ComSalas: gerenciarSalas()
        ComSalas --> SemSalas: [todas salas removidas]
    }

    Ativo --> GerandoRelatorio: gerarRelatorio()
    GerandoRelatorio --> Ativo: [concluído]

    Ativo --> [*]: Remover Cinema
```

---
## Diagrama de estados da Classe "Sala"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoCriada: Administrador seleciona "Cadastrar Sala"
    
    state SendoCriada {
        [*] --> DefinindoCapacidade: Informar número de assentos
        DefinindoCapacidade --> ValidandoEstrutura: Salvar configurações
        ValidandoEstrutura --> DefinindoCapacidade: [capacidade inválida]
    }

    SendoCriada --> Disponivel: [dados validados] / salvarSala()

    state Disponivel {
        [*] --> Ociosa: Sem sessões agendadas
        Ociosa --> EmUso: criarSessao() 
        EmUso --> Ociosa: [sessão encerrada]
    }

    Disponivel --> ConfigurandoAssentos: gerenciarMelhoresAssentos()
    ConfigurandoAssentos --> Disponivel: salvarConfiguracao()

    %% Múltiplos caminhos para o fim do fluxo
    Disponivel --> [*]: Remover Sala do Cinema
    SendoCriada --> [*]: Cancelar Cadastro

```

---
## Diagrama de estados da Classe "Sessao"

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Criada: Administrador solicita criação
    
    state Criada {
        [*] --> Validando: validarDisponibilidade()
        Validando --> Agendada: [Horário livre na Sala]
    }

    Agendada --> Publicada: publicarSessao()
    
    state Publicada {
        [*] --> Disponivel
        Disponivel --> Disponivel: reservarIngresso()
        Disponivel --> Lotada: [Capacidade atingida]
        Lotada --> Disponivel: cancelarReserva()
    }

    Publicada --> EmExibicao: iniciarSessao() / AncineAPI.informarDados()
    
    EmExibicao --> Finalizada: encerrarSessao()
    
    Finalizada --> Registrada: comporRelatorio()
    
    Registrada --> [*]
```

---
## Diagrama de estados da Classe "Filme"
```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoCadastrado: Administrador inicia "Cadastrar Filme"
    
    state SendoCadastrado {
        [*] --> PreenchendoDados: informarDados()
        PreenchendoDados --> Validando: [confirmar]
        Validando --> PreenchendoDados: [dados incompletos]
    }

    SendoCadastrado --> Disponivel: salvarFilme()
    
    state Disponivel {
        [*] --> EmCartaz: Vincular a uma Sessão Ativa
        EmCartaz --> ForaDeCartaz: [Nenhuma sessão ativa pendente]
        ForaDeCartaz --> EmCartaz: criarSessao()
    }

    Disponivel --> [*]: removerFilme()
```

---
## Diagrama de estados da Classe "Relatorio"
```mermaid
stateDiagram-v2
    direction TB

    [*] --> SendoGerado: Administrador solicita consolidado (CU11)
    
    state SendoGerado {
        [*] --> ColetandoDados: acessarDadosSessoes()
        ColetandoDados --> CalculandoFinanceiro: processarVendasIngressos()
        CalculandoFinanceiro --> Formatando: estruturarLayout()
    }

    SendoGerado --> Pronto: concluirGeracao()
    
    state Pronto {
        [*] --> VisualizacaoDisponivel
        VisualizacaoDisponivel --> Exportado: exportarPDF() / imprimir()
    }

    Pronto --> [*]: Fechar Relatório
```
