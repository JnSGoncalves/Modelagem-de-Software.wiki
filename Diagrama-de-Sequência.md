## UC-01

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

## UC-02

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

## UC-03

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

## UC-04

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

## UC-05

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

## UC-13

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