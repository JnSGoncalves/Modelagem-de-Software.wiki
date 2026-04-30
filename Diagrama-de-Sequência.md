## UC-01 Cadastrar Clientes

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant EmailService as "Serviço de Email"

    Cliente->>+Sistema: inserirEmail()

    Sistema->>+EmailService: enviarCodigoConfirmacao(email)
    EmailService-->>-Cliente: receberCodigo()
    deactivate Sistema

    Cliente->>+Sistema: confirmarCodigo(codigo)

    alt Código válido
        Sistema-->>Cliente: solicitarDadosPessoais()

        Cliente->>Sistema: enviarDados(nome, cpf, etc)
        activate Sistema
        Sistema->>Sistema: verificarDadosValidos()

        alt Dados válidos e únicos
            Sistema-->>Cliente: cadastroConfirmado()
        else Email ou CPF já existente
            Sistema-->>Cliente: informarContaExistente()
        end
        deactivate Sistema

    else Código inválido
        Sistema-->>Cliente: erroCodigo()
    end
    deactivate Sistema
```

## UC-02 Cadastrar no Programa de Fidelidade

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    actor SistemaPagamento as "Sistema de Pagamento"
    participant EmailService as "Serviço de Email"

    Cliente->>+Sistema: acessarAreaFidelidade()
    deactivate Sistema
    Cliente->>+Sistema: clicarAderir()
    deactivate Sistema

    Cliente->>+Sistema: inserirDadosCartao()
    Sistema->>+SistemaPagamento: enviarDadosCartao()

    alt Cartão válido e com limite
        SistemaPagamento-->>Sistema: assinaturaAprovada()
        Sistema->>+EmailService: enviarEmailConfirmacao()
        EmailService-->>-Cliente: detalhesContratacao()
        Sistema-->>Cliente: confirmarCadastroFidelidade()
    else Dados inválidos
        SistemaPagamento-->>Sistema: erroDadosCartao()
        Sistema-->>Cliente: informarErroDados()
    else Sem limite disponível
        SistemaPagamento-->>Sistema: limiteInsuficiente()
        Sistema-->>Cliente: informarLimiteInsuficiente()
    end
    deactivate SistemaPagamento
    deactivate Sistema
```

## UC-03 Reservar Ingresso

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    actor SistemaPagamento as "Sistema de Pagamento"
    actor Validador as "Validador de Documentos"

    Cliente->>+Sistema: realizarLogin()
    Sistema->>Sistema: verificarClienteFidelidade()
    alt Cliente fidelidade
        Sistema-->>Cliente: liberarMelhoresAssentos()
    else Cliente comum
        Sistema-->>Cliente: mostrarAssentosDisponiveis()
    end
    deactivate Sistema

    Cliente->>+Sistema: escolherCinema()
    Cliente->>Sistema: escolherFilme()
    Cliente->>Sistema: escolherSessao()
    Cliente->>Sistema: escolherAssentos()
    Cliente->>Sistema: informarCPF()
    Cliente->>Sistema: escolherTipoIngresso()

    alt Meia entrada
        Sistema-->>Cliente: solicitarDocumento()
        Cliente->>Sistema: enviarDocumento()
        Sistema->>+Validador: validarDocumento()
        Validador-->>-Sistema: resultadoValidacao()
        alt Documento aprovado
            Sistema-->>Cliente: continuarReserva()
        else Documento rejeitado
            Sistema-->>Cliente: cancelarReserva()
        end
    end

    Cliente->>Sistema: inserirDadosCartao()
    Sistema->>+SistemaPagamento: enviarDadosCartao()

    alt Pagamento aprovado
        SistemaPagamento-->>Sistema: confirmarPagamento()
        Sistema-->>Cliente: disponibilizarIngressos()
    else Pagamento recusado
        SistemaPagamento-->>Sistema: pagamentoRecusado()
        Sistema-->>Cliente: solicitarOutroPagamento()
    end
    deactivate SistemaPagamento
    deactivate Sistema
```

## UC-04 Gerenciar transação.

```mermaid
sequenceDiagram
    participant Sistema
    actor SistemaPagamento

    Sistema->>+SistemaPagamento: enviarDadosCartao(dadosCartao)

    activate SistemaPagamento
    SistemaPagamento->>SistemaPagamento: validarCartao(dadosCartao)

    alt Cartão válido
        SistemaPagamento->>SistemaPagamento: processarPagamento(valor)

        alt Saldo/limite suficiente
            SistemaPagamento-->>Sistema: confirmarTransacao()
        else Sem saldo/limite
            SistemaPagamento-->>Sistema: transacaoNaoAprovada()
        end

    else Cartão inválido
        SistemaPagamento-->>Sistema: erroCartaoInvalido()
    end
    deactivate SistemaPagamento
    deactivate SistemaPagamento
```

## UC-05 Visualizar Ingressos Reservados

```mermaid
sequenceDiagram
    actor Cliente
    participant Sistema
    participant Ingresso
    actor SistemaPagamento as "Sistema de Pagamento"

    Cliente->>+Sistema: acessarMeusIngressos()
    Sistema->>+Ingresso: buscarIngressosCliente()
    Ingresso-->>-Sistema: listaIngressos()
    Sistema-->>Cliente: mostrarIngressos()
    deactivate Sistema

    alt Cliente deseja pagar ingresso pendente
        Cliente->>+Sistema: selecionarIngressoPendente()
        Sistema->>+SistemaPagamento: enviarDadosPagamento()
        
        alt Pagamento aprovado
            SistemaPagamento-->>Sistema: confirmarTransacao()
            Sistema->>+Ingresso: atualizarStatusPagamento()
            deactivate Ingresso
            Sistema-->>Cliente: ingressoConfirmado()
        else Sem saldo ou limite
            SistemaPagamento-->>Sistema: pagamentoNaoAprovado()
            Sistema-->>Cliente: informarFalhaPagamento()
        end
        deactivate SistemaPagamento
        deactivate Sistema
    end

    alt Cliente deseja exportar ingresso
        Cliente->>+Sistema: selecionarIngressoPago()
        Sistema->>+Ingresso: gerarArquivoIngresso()
        Ingresso-->>-Sistema: arquivo
        Sistema-->>Cliente: exportarIngresso()
        deactivate Sistema
    end
```

## UC-06 Cadastrar Administrador

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema
    participant DB as Banco de Dados

    Admin->>App: Acessa "Cadastrar Administrador"
    activate App
    App->>Sistema: Solicita formulário de cadastro
    activate Sistema
    Sistema-->>App: Retorna formulário
    deactivate Sistema

    Admin->>App: Preenche dados e confirma
    App->>Sistema: Envia dados para validação
    activate Sistema
    
    alt Dados Válidos
        Sistema->>DB: Salva novo Administrador
        activate DB
        DB-->>Sistema: Confirma gravação
        deactivate DB
        Sistema-->>App: Exibe mensagem de sucesso
    else CPF inválido ou duplicado
        Sistema-->>App: Notifica erro
    end

    deactivate Sistema
    App-->>Admin: Exibe resultado
    deactivate App
```

## UC-07 Cadastrar Cinema

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema

    Admin->>App: Seleciona "Cadastrar Cinema"
    activate App
    App->>Sistema: Solicita formulário
    activate Sistema
    Sistema-->>App: Retorna formulário
    deactivate Sistema

    Admin->>App: Preenche dados e confirma
    App->>Sistema: Envia dados
    activate Sistema
    Sistema->>Sistema: Valida e armazena dados
    Sistema-->>Admin: Confirmação de cadastro
    deactivate Sistema
    deactivate App
```

## UC-08 Gerenciar Filme

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema
    participant Ancine as AncineAPI

    Admin->>App: Seleciona "Gerenciar Filme"
    activate App
    App->>Sistema: Solicita lista
    activate Sistema
    Sistema->>Ancine: Consulta filmes
    activate Ancine
    Ancine-->>Sistema: Retorna títulos
    deactivate Ancine
    Sistema-->>App: Exibe lista
    deactivate Sistema

    Admin->>App: Escolhe ação
    App->>Sistema: Envia dados
    activate Sistema
    Sistema->>Sistema: Executa CRUD
    Sistema-->>Admin: Confirma sucesso
    deactivate Sistema
    deactivate App
```

## UC-09 Gerenciar Sessão

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema

    Admin->>App: Seleciona "Gerenciar Sessão"
    activate App
    App->>Sistema: Solicita sessões
    activate Sistema
    Sistema-->>App: Lista sessões
    deactivate Sistema

    Admin->>App: Informa dados
    App->>Sistema: Envia para validação
    activate Sistema
    
    critical Validação de Conflito
        Sistema->>Sistema: Verifica disponibilidade
    end

    alt Sem conflitos
        Sistema->>Sistema: Salva sessão
        Sistema-->>Admin: Sucesso
    else Com conflito
        Sistema-->>App: Notifica erro
        App-->>Admin: Exibe erro
    end

    deactivate Sistema
    deactivate App
```

## UC-10 Gerenciar Melhores Assentos

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema
    participant Sala as Sala / Sessão

    Admin->>App: Seleciona opção
    activate App
    App->>Sistema: Solicita mapa
    activate Sistema
    Sistema->>Sala: Consulta assentos
    activate Sala
    Sala-->>App: Retorna mapa
    deactivate Sala

    Admin->>App: Ajusta assentos
    App->>Sistema: Solicita gravação
    Sistema->>Sistema: Valida disponibilidade
    Sistema-->>Admin: Confirma salvamento

    deactivate Sistema
    deactivate App
```

## UC-11 Emitir Relatório Consolidado

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant App as Interface Admin.
    participant Sistema as Sistema
    participant Relatorio as Relatorio

    Admin->>App: Solicita relatório
    activate App
    App->>Sistema: Envia parâmetros
    activate Sistema
    Sistema->>Sistema: Consolida dados
    Sistema->>Relatorio: Gera relatório
    activate Relatorio
    Relatorio-->>Sistema: Retorna dados
    deactivate Relatorio
    Sistema-->>App: Exibe relatório
    deactivate Sistema

    App-->>Admin: Apresenta resultado
    deactivate App
```

## UC-12 Listar Filmes

```mermaid
sequenceDiagram
    participant Sistema as Sistema
    participant Ancine as AncineAPI

    Sistema->>Ancine: Solicita filmes
    activate Sistema
    activate Ancine
    
    alt Filmes disponíveis
        Ancine-->>Sistema: Retorna lista
        Sistema->>Sistema: Exibe filmes
    else Sem filmes
        Ancine-->>Sistema: Lista vazia
        Sistema->>Sistema: Informa ausência
    end

    deactivate Ancine
    deactivate Sistema
```

## UC-13 Receber Relatórios

```mermaid
sequenceDiagram
    participant Sistema
    participant Relatorio
    participant AncineAPI
    actor Ancine

    Sistema->>+Relatorio: gerarRelatorio()

    alt Relatório gerado com sucesso
        Relatorio-->>-Sistema: sucesso
        activate Sistema
        Sistema->>+AncineAPI: enviarRelatorio(relatorio)
        AncineAPI->>+Ancine: enviarRelatorio(relatorio)
        Ancine-->>-AncineAPI: confirmarRecebimento()
        AncineAPI-->>-Sistema: confirmação
        deactivate Sistema
    else Erro ao gerar relatório
        Relatorio-->>Sistema: erro
    end
```