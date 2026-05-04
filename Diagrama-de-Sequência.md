### UC-01 Cadastrar Clientes

```mermaid
sequenceDiagram
    actor Cliente
    participant Conta as Cliente

    Cliente->>Conta: confirmarEmail(codigo)

    alt Código válido
        Conta->>Conta: atualizarDados(nome, email, cpf, dataNascimento)
        alt Dados válidos e únicos
            Conta-->>Cliente: cadastroConfirmado()
        else Email ou CPF já existente
            Conta-->>Cliente: informarContaExistente()
        end
    else Código inválido
        Conta-->>Cliente: erroCodigo()
    end
```

### UC-02 Cadastrar no Programa de Fidelidade

```mermaid
sequenceDiagram
    actor Cliente
    participant Conta as Cliente
    participant PagamentoAPI

    Cliente->>Conta: solicitarAdesaoFidelidade(dadosCartao)
    Conta->>PagamentoAPI: validarCartao(dadosCartao)

    alt Cartão válido
        PagamentoAPI-->>Conta: cartaoValido()
        Conta->>PagamentoAPI: processarPagamento(valorMensalidade)

        alt Pagamento aprovado
            PagamentoAPI-->>Conta: confirmarTransacao()
            Conta-->>Cliente: adesaoConfirmada()
        else Sem limite
            PagamentoAPI-->>Conta: transacaoNaoAprovada()
            Conta-->>Cliente: informarLimiteInsuficiente()
        end
    else Cartão inválido
        PagamentoAPI-->>Conta: erroCartaoInvalido()
        Conta-->>Cliente: informarErroDados()
    end
```

### UC-03 Reservar Ingresso

```mermaid
sequenceDiagram
    actor Cliente
    participant Cinema
    participant Sessao
    participant Ingresso
    participant Validador as Validador_de_Documentos
    participant PagamentoAPI
    participant Conta as Cliente

    Cliente->>Cinema: listarSalas()
    Cinema-->>Cliente: salasDisponiveis()

    Cliente->>Sessao: verificarDisponibilidadeAssento(numeroAssento)
    alt Cliente fidelidade
        Sessao-->>Cliente: possuiBeneficioFidelidade(dataAtual)
    else Cliente comum
        Sessao-->>Cliente: assentoDisponivel()
    end

    Cliente->>Ingresso: reservar()

    opt Meia-entrada
        Cliente->>Validador: validarDocumentos(documentos)
        alt Documento aprovado
            Validador-->>Ingresso: aprovarDocumento()
            Ingresso->>Ingresso: marcarPendenteValidacao()
        else Documento rejeitado
            Validador-->>Ingresso: rejeitarDocumento()
            Ingresso->>Ingresso: cancelar()
        end
    end

    Cliente->>Conta: informarPagamento(dadosCartao)
    Conta->>PagamentoAPI: validarCartao(dadosCartao)

    alt Cartão válido
        PagamentoAPI-->>Conta: cartaoValido()
        Conta->>PagamentoAPI: processarPagamento(valor)

        alt Pagamento aprovado
            PagamentoAPI-->>Conta: confirmarTransacao()
            Ingresso->>Ingresso: confirmarPagamento()
            Ingresso-->>Cliente: disponibilizarIngresso()
        else Pagamento recusado
            PagamentoAPI-->>Conta: transacaoNaoAprovada()
            Conta-->>Cliente: solicitarOutroPagamento()
        end
    else Dados inválidos
        PagamentoAPI-->>Conta: erroCartaoInvalido()
        Conta-->>Cliente: informarErroDados()
    end
```

### UC-04 Gerenciar Transação

```mermaid
sequenceDiagram
    participant Cliente
    participant PagamentoAPI

    Cliente->>PagamentoAPI: validarCartao(dadosCartao)

    alt Cartão válido
        PagamentoAPI-->>Cliente: cartaoValido()
        Cliente->>PagamentoAPI: processarPagamento(valor)

        alt Saldo/limite suficiente
            PagamentoAPI-->>Cliente: confirmarTransacao()
        else Sem saldo/limite
            PagamentoAPI-->>Cliente: transacaoNaoAprovada()
        end
    else Cartão inválido
        PagamentoAPI-->>Cliente: erroCartaoInvalido()
    end
```

### UC-05 Visualizar Ingressos Reservados

```mermaid
sequenceDiagram
    actor Cliente
    participant Conta as Cliente
    participant Ingresso
    participant PagamentoAPI

    Cliente->>Conta: consultarIngressos()
    Ingresso-->>Cliente: listarIngressos()

    opt Nova tentativa de pagamento
        Conta->>PagamentoAPI: validarCartao(dadosCartao)

        alt Cartão válido
            PagamentoAPI-->>Conta: cartaoValido()
            Conta->>PagamentoAPI: processarPagamento(valor)

            alt Pagamento aprovado
                PagamentoAPI-->>Conta: confirmarTransacao()
                Ingresso->>Ingresso: confirmarPagamento()
                Ingresso-->>Cliente: ingressoConfirmado()
            else Pagamento não aprovado
                PagamentoAPI-->>Conta: transacaoNaoAprovada()
                Conta-->>Cliente: informarFalhaPagamento()
            end
        else Dados inválidos
            PagamentoAPI-->>Conta: erroCartaoInvalido()
            Conta-->>Cliente: informarErroDados()
        end
    end

    opt Exportar ingresso
        Cliente->>Ingresso: gerarArquivo()
        Ingresso-->>Cliente: exportarIngresso()
    end
```

### UC-06 Cadastrar Administrador

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador

    Administrador->>Admin: validarCadastro()

    alt Dados válidos
        Admin-->>Administrador: cadastroConfirmado()
    else CPF inválido ou duplicado
        Admin-->>Administrador: erroCadastro()
    end
```

### UC-07 Cadastrar Cinema

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador
    participant Cinema

    Administrador->>Admin: solicitarCadastroCinema(cinema)
    Admin->>Cinema: adicionarSala(sala)

    alt Dados válidos
        Cinema-->>Administrador: cadastroConfirmado()
    else Dados inválidos ou cinema existente
        Cinema-->>Administrador: erroCadastro()
    end
```

### UC-08 Gerenciar Filme

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador
    participant Filme

    Administrador->>Admin: solicitarCadastroFilme(filme)

    alt Cadastrar
        Admin->>Filme: atualizarDados(titulo, duracao, sinopse, classificacao)
        Filme-->>Administrador: operacaoRealizada()
    else Editar
        Admin->>Filme: atualizarDados(titulo, duracao, sinopse, classificacao)
        Filme-->>Administrador: operacaoRealizada()
    else Remover
        Admin->>Filme: remover()
        Filme-->>Administrador: operacaoRealizada()
    end
```

### UC-09 Gerenciar Sessão

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador
    participant Sala
    participant Sessao

    Administrador->>Admin: solicitarCadastroSessao(sessao)
    Admin->>Sala: validarAssento(assento)
    Sala-->>Admin: assentoValidado()

    Admin->>Sessao: verificarDisponibilidadeAssento(numeroAssento)
    alt Sem conflito
        Sessao-->>Admin: disponibilidadeConfirmada()
        Admin->>Sala: adicionarSessao(sessao)
        Sala-->>Admin: operacaoRealizada()
    else Com conflito
        Sessao-->>Admin: erroConflito()
    end
```

### UC-10 Gerenciar Melhores Assentos

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador
    participant Sala

    Administrador->>Admin: configurarMelhoresAssentos(sessao, assentos)
    Admin->>Sala: definirMelhoresAssentos(listaAssentos)
    Sala->>Sala: verificarDisponibilidade(assento)

    alt Assentos válidos
        Sala-->>Administrador: configuracaoSalva()
    else Assentos inválidos
        Sala-->>Administrador: erroConfiguracao()
    end
```

### UC-11 Emitir Relatório Consolidado

```mermaid
sequenceDiagram
    actor Administrador
    participant Admin as Administrador
    participant Relatorio
    participant Cinema
    participant Sessao
    participant Filme

    Administrador->>Admin: solicitarRelatorioConsolidado(periodo)
    Admin->>Relatorio: gerarConsolidado(periodoInicio, periodoFim)
    Relatorio->>Cinema: gerarDadosRelatorio(periodo)
    Cinema-->>Relatorio: dadosCinema()

    Relatorio->>Sessao: gerarDadosRelatorio()
    Sessao-->>Relatorio: dadosSessao()

    Relatorio->>Filme: atualizarDados()
    Filme-->>Relatorio: dadosFilme()

    alt Dados suficientes
        Relatorio-->>Administrador: exportar()
    else Dados insuficientes
        Relatorio-->>Administrador: erroGeracao()
    end
```

### UC-12 Listar Filmes

```mermaid
sequenceDiagram
    actor Ancine
    participant AncineAPI

    Ancine->>AncineAPI: listarFilmesOficiais()

    alt Filmes disponíveis
        AncineAPI-->>Ancine: listaFilmes()
    else Sem filmes
        AncineAPI-->>Ancine: listaVazia()
    end
```

### UC-13 Receber Relatórios

```mermaid
sequenceDiagram
    actor Ancine
    participant Relatorio
    participant AncineAPI

    Relatorio->>Relatorio: gerarConsolidado(periodoInicio, periodoFim)

    alt Relatório gerado com sucesso
        Relatorio->>AncineAPI: receberRelatorio(relatorio)
        AncineAPI->>Ancine: confirmarRecebimento()
    else Erro ao gerar relatório
        Relatorio-->>Ancine: erroGeracao()
    end
```