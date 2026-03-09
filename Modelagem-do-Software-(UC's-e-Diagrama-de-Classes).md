---

![Diagrama_casos_de_uso](https://github.com/JnSGoncalves/Modelagem-de-Software/blob/main/diagramas/user_cases_4.png)

## Caso de Uso 1: Cadastrar Clientes
- **Ator Principal:** Cliente
- **Descrição:** O cliente realiza o cadastro no sistema, preenchendo seus dados pessoais e confirmando seu email.
- **Pré-condição:** O cliente não possui cadastro no sistema, todas as informações sobre filmes são consultadas presencialmente, e compras de ingressos simples (se disponíveis) são realizadas somente no balcão.
- **Pós-condição:** Cliente cadastrado no sistema.
- **Fluxo Principal:**
  1. O cliente insere seu email.
  2. O sistema envia um email com um código único de confirmação.
  3. O cliente confirma o código.
  4. O cliente preenche o restante dos dados pessoais necessários.
  5. O sistema verifica se os dados são válidos e únicos.
  6. O sistema armazena os dados no banco de dados e finaliza o cadastro.
- **Fluxo de Erro:**
  - Caso os dados sejam inválidos ou não estejam no formato especificado, o sistema exibe uma mensagem de erro e retorna ao passo 1 do fluxo principal.
  - Caso os dados únicos (email e cpf) já existam na base de dados o sistema informa que já existe uma conta vinculada ao email e/ou cpf e retorna ao passo 1 do fluxo principal.


---

## Caso de Uso 2: Cadastrar no Programa de Fidelidade
- **Ator Principal:** Cliente
- **Descrição:** O cliente realiza o cadastro no programa de fidelidade, inserindo informações de cartão para faturamento das mensalidades.
- **Pré-condição:** O cliente não é cadastro no programa de fidelidade.
- **Pós-condição:** Cliente cadastrado no programa, tendo acesso aos benefícios.
- **Fluxo Principal:**
  1. O cliente entra na área do programa de fidelidade.
  2. O cliente clica no botão "aderir".
  3. O cliente preenche as informações do cartão de crédito.
  4. O sistema envia os dados para o sistema de pagamento.
  5. O sistema de pagamento valida a ativação da assinatura.
  6. O sistema envia um email com os detalhes da contratação.
- **Fluxo de Erro:**
  - Caso os dados sejam inválidos, o sistema exibe uma mensagem de erro e retorna ao passo 3 do fluxo principal.
  - Caso o cartão não possua limite disponível, o sistema exibe uma mensagem informando que a cobrança não pode ser efetuada e retorna ao passo 3 do fluxo principal.


---

## Caso de Uso 3: Reservar Ingresso
- **Ator Principal:** Cliente, Sistema de Pagamento e Validador de Documentos
- **Descrição:** O cliente pode comprar ingressos escolhendo a sessão e o assento.
- **Pré-condição:** Cliente cadastrado e logado no sistema.
- **Pós-condição:** Cliente possui um ou mais ingressos para sessões de filmes.
- **Fluxo Principal:**
  1. O cliente escolhe o cinema na página incial 
  2. O cliente escolhe um filme em cartaz.
  3. O cliente escolhe uma sessão.
  4. O cliente escolhe um ou mais assentos disponíveis.
  5. O cliente vincula um cpf único à cada um dos assentos escolhidos.
  6. O cliente escolhe a modalidade de ingresso 'inteira' ou 'meia-entrada' na tela de pagamento.
  7. O cliente efetua o pagamento inserindo os dados de cartão.
  8. O sistema de pagamento processa a operação.
  9. O sistema disponibiliza o(s) ingresso(s) na aba 'meus ingressos'.
- **Fluxo Alternativo:**
  - Caso o cliente participe do programa de fidelidade, o sistema disponibiliza a escolha preferencial dos melhores assentos para sessões no mínimo D+2 (2 dias após a data atual).
  - Caso o cliente escolha a modalidade 'meia-entrada', o sistema solicita documentos comprobatórios das condições necessárias.
  - O sistema encaminha os documentos ao validador de documentos.
  - O sistema mantém os ingressos reservados aguardando a validação dos documentos.
  - Caso o validador não aprove os documentos os ingressos reservados ficam novamente à disposição.
  - Caso o pagamento não seja aprovado, o sistema pede que o usuario tente outra forma de pagamento.
- **Fluxo de Erro:**
  - Caso os dados de pagamento sejam inválidos, o sistema exibe uma mensagem de erro e retorna ao passo 6 do fluxo principal.


---

## Caso de Uso 4: Gerenciar transação.
- **Ator Principal:** Sistema de Pagamento
- **Descrição:** O Sistema de Pagamento recebe os dados de cartão para verificar se é possível realizar uma transação.
- **Pré-condição:** Transação necessitando de validação.
- **Pós-condição:** Transação aprovada.
- **Fluxo Principal:**
  1. O sistema de pagamento verifica se os dados recebidos são de um cartão válido.
  2. O sistema de pagamento efetua a cobrança do valor.
  3. O sistema de pagamento confirma o deferimento da transação.
- **Fluxo Alternativo:**
  - Caso não haja saldo/limite para efetuar a cobrança o sistema de pagamento não aprova a transação.

---

## Caso de Uso 5: Visualizar Ingressos Reservados
- **Ator Principal:** Cliente
- **Descrição:** O Cliente visualiza ou exporta os ingressos adquiridos.
- **Pré-condição:** Transação necessitando de validação.
- **Pós-condição:** Transação aprovada.
- **Fluxo Principal:**
  1. O sistema lista todos os ingressos reservados pelo cliente.
  2. O sistema lista quais ingressos estão com pagamento pendente.
  3. O cliente seleciona o ingresso que deseja realizar a nova tentativa de pagamento.
  4. O cliente atualiza os dados de pagamento no sistema de pagamento.
  5. O sistema de pagamento efetua a cobrança do valor.
  6. O sistema de pagamento confirma o deferimento da transação.
- **Fluxo Alternativo:**
  - Caso o Cliente queira imprimir ou compartilhar um ingresso: 1. O cliente seleciona um ingresso pago; 2. O sistema exporta o ingresso em um arquivo.
  - Caso não haja saldo/limite para efetuar a cobrança o sistema de pagamento não aprova a transação.


---

## Caso de Uso 6: Cadastrar Administrador
- **Ator Principal:** Administrador
- **Descrição:** Permitir o cadastro de novos administradores no sistema por meio do aplicativo administrativo.
- **Pré-condição:** Administrador sem acesso ao sistema.
- **Pós-condição:** Novo administrador cadastrado.
- **Fluxo Principal:**
  1. O administrador acessa o app administrativo.
  2. O administrador seleciona a opção **Cadastrar Administrador**.
  3. O sistema exibe o formulário de cadastro.
  4. O administrador preenche os dados solicitados.
  5. O administrador confirma o cadastro.
  6. O sistema valida os dados.
  7. O sistema salva o novo administrador.
- **Fluxo de Erro:**
  - Caso o CPF já esteja cadastrado ou seja inválido, o sistema notifica o erro e retorna ao passo 2 do fluxo principal.


---

## Caso de Uso 7: Cadastrar Cinema
- **Ator Principal:** Administrador
- **Descrição:** Permitir o cadastro de unidades de cinema no sistema.
- **Pré-condição:** O cinema não estar cadastrado no sistema.
- **Pós-condição:** Cinema cadastrado.
- **Fluxo Principal:**
  1. O administrador acessa o app administrativo.
  2. O administrador seleciona a opção **Cadastrar Cinema**.
  3. O sistema exibe o formulário de cadastro do cinema.
  4. O administrador preenche os dados solicitados.
  5. O administrador confirma o cadastro.
  6. O sistema valida as informações.
  7. O sistema salva os dados do cinema.
- **Fluxo de Erro:**
  - Caso os dados sejam inválidos ou o cinema já esteja cadastrado, o sistema notifica o erro e retorna ao passo 2 do fluxo principal.


---

## Caso de Uso 8: Gerenciar Filme
- **Ator Principal:** Administrador
- **Descrição:** Permitir o cadastro, edição ou remoção de filmes no sistema.
- **Pré-condição:** O administrador estar logado no sistema.
- **Pós-condição:** Filme cadastrado, atualizado ou removido com sucesso.
- **Fluxo Principal:**
  1. O administrador acessa o aplicativo administrativo.
  2. O administrador seleciona a opção **Gerenciar Filme**.
  3. O sistema exibe a lista de filmes cadastrados.
  4. O administrador escolhe uma das ações: Cadastrar, Editar ou Remover filme.
  5. O sistema solicita os dados do filme conforme a ação escolhida.
  6. O administrador informa ou confirma os dados do filme.
  7. O sistema valida as informações fornecidas.
  8. O sistema realiza a operação solicitada.
  9. O sistema exibe uma mensagem de confirmação.
- **Fluxos de Erro:**
  - Caso existam dados inválidos ou incompletos, o sistema exibe uma mensagem de erro e retorna ao passo 6.
  - Caso o filme não exista ao tentar editar ou remover, o sistema exibe erro e retorna ao passo 3.


---

## Caso de Uso 9: Gerenciar Sessão
- **Ator Principal:** Administrador
- **Descrição:** Permitir a criação, edição ou remoção de sessões de filmes.
- **Pré-condição:** Filme cadastrado.
- **Pós-condição:** Sessão registrada.
- **Fluxo Principal:**
  1. O administrador acessa o aplicativo administrativo.
  2. O administrador seleciona a opção **Gerenciar Sessão**.
  3. O sistema exibe a lista de sessões cadastradas.
  4. O administrador seleciona a ação desejada.
  5. O sistema exibe o formulário ou os dados da sessão.
  6. O administrador informa ou altera os dados da sessão.
  7. O administrador confirma a operação.
  8. O sistema valida as informações.
  9. O sistema salva as alterações.
- **Fluxo de Erro:**
  - Caso existam dados inválidos ou conflito de horário, o sistema notifica o erro e retorna ao passo 3.


---

## Caso de Uso 10: Gerenciar Melhores Assentos
- **Ator Principal:** Administrador
- **Descrição:** Permitir a definição, atualização ou remoção da configuração dos melhores assentos de uma sessão.
- **Pré-condição:** Sessão cadastrada.
- **Pós-condição:** Assentos configurados.
- **Fluxo Principal:**
  1. O administrador acessa o aplicativo administrativo.
  2. O administrador seleciona a opção **Gerenciar Melhores Assentos**.
  3. O sistema exibe o mapa de assentos da sessão.
  4. O administrador escolhe a ação desejada.
  5. O administrador seleciona ou ajusta os assentos.
  6. O sistema valida a disponibilidade.
  7. O sistema salva a configuração.
  8. O sistema exibe confirmação.
- **Fluxos de Erro:**
  - Caso os assentos sejam inválidos ou indisponíveis, o sistema exibe erro e retorna ao passo 5.
  - Caso não exista sessão válida selecionada, o sistema exibe erro e retorna ao passo 3.


---

## Caso de Uso 11: Emitir Relatório Consolidado
- **Ator Principal:** Administrador
- **Descrição:** Permitir a geração de relatórios consolidados com dados do sistema.
- **Pré-condição:** Existirem dados disponíveis.
- **Pós-condição:** Relatório gerado.
- **Fluxo Principal:**
  1. O administrador acessa o app administrativo.
  2. O administrador seleciona a opção **Emitir Relatório Consolidado**.
  3. O sistema reúne os dados.
  4. O sistema gera o relatório.
  5. O sistema exibe o relatório.
- **Fluxo de Erro:**
  - Caso existam dados obrigatórios insuficientes, o sistema notifica o erro e retorna ao passo 2.


---

## Caso de Uso 12: Listar Filmes
- **Ator Principal:** Ancine
- **Descrição:** Permitir que a Ancine visualize a lista de filmes cadastrados no sistema.
- **Pré-condição:** Existirem filmes cadastrados.
- **Pós-condição:** Lista de filmes exibida.
- **Fluxo Principal:**
  1. O sistema solicita a lista de filmes para a Ancine.
  2. A Ancine envia a lista de filmes para o sistema.
  3. O sistema exibe a lista de filmes.
- **Fluxo de Erro:**
  - Caso não existam filmes disponíveis, o sistema informa a situação e encerra o fluxo.


---

## Caso de Uso 13: Receber Relatórios
- **Ator Principal:** Ancine
- **Descrição:** Permitir que a Ancine receba relatórios do sistema.
- **Pré-condição:** Existirem dados de reservas de ingresso na base de dados.
- **Pós-condição:** Relatório recebido pela Ancine.
- **Fluxo Principal:**
  1. O sistema gera o relatório.
  1. O sistema acessa a base de dados da Ancine.
  2. O sistema envia o relatório para a Ancine.
  3. A Ancine confirma o recebimento.
- **Fluxo de Erro:**
  - Caso o relatório não possa ser gerado, o sistema informa o erro.


---
# Diagrama de Classe

<img width="1076" height="2048" alt="image" src="https://github.com/user-attachments/assets/612b935e-5a13-4750-87e1-3f2fd282e1c0" />



---
# Diagrama de sequência

##UC-01
sequenceDiagram
    actor Cliente
    participant Sistema
    participant EmailService as "Serviço de Email"

    Cliente->>Sistema: inserirEmail()

    Sistema->>EmailService: enviarCodigoConfirmacao(email)
    EmailService-->>Cliente: receberCodigo()

    Cliente->>Sistema: confirmarCodigo(codigo)

    alt Código válido
        Sistema-->>Cliente: solicitarDadosPessoais()

        Cliente->>Sistema: enviarDados(nome, cpf, etc)

        Sistema->>Sistema: verificarDadosValidos()

        alt Dados válidos e únicos
            Sistema-->>Cliente: cadastroConfirmado()
        else Email ou CPF já existente
            Sistema-->>Cliente: informarContaExistente()
        end

    else Código inválido
        Sistema-->>Cliente: erroCodigo()
    end


##UC-02

sequenceDiagram
    actor Cliente
    participant Sistema
    actor SistemaPagamento as "Sistema de Pagamento"
    participant EmailService as "Serviço de Email"

    Cliente->>Sistema: acessarAreaFidelidade()
    Cliente->>Sistema: clicarAderir()

    Cliente->>Sistema: inserirDadosCartao()

    Sistema->>SistemaPagamento: enviarDadosCartao()

    alt Cartão válido e com limite
        SistemaPagamento-->>Sistema: assinaturaAprovada()

        Sistema->>EmailService: enviarEmailConfirmacao()
        EmailService-->>Cliente: detalhesContratacao()

        Sistema-->>Cliente: confirmarCadastroFidelidade()

    else Dados inválidos
        SistemaPagamento-->>Sistema: erroDadosCartao()
        Sistema-->>Cliente: informarErroDados()

    else Sem limite disponível
        SistemaPagamento-->>Sistema: limiteInsuficiente()
        Sistema-->>Cliente: informarLimiteInsuficiente()
    end

##UC-03

sequenceDiagram
    actor Cliente
    participant Sistema
    actor SistemaPagamento as "Sistema de Pagamento"
    actor Validador as "Validador de Documentos"

    Cliente->>Sistema: realizarLogin()

    Sistema->>Sistema: verificarClienteFidelidade()

    alt Cliente fidelidade
        Sistema-->>Cliente: liberarMelhoresAssentos()
    else Cliente comum
        Sistema-->>Cliente: mostrarAssentosDisponiveis()
    end

    Cliente->>Sistema: escolherCinema()
    Cliente->>Sistema: escolherFilme()
    Cliente->>Sistema: escolherSessao()
    Cliente->>Sistema: escolherAssentos()

    Cliente->>Sistema: informarCPF()

    Cliente->>Sistema: escolherTipoIngresso()

    alt Meia entrada
        Sistema-->>Cliente: solicitarDocumento()
        Cliente->>Sistema: enviarDocumento()
        Sistema->>Validador: validarDocumento()
        Validador-->>Sistema: resultadoValidacao()

        alt Documento aprovado
            Sistema-->>Cliente: continuarReserva()
        else Documento rejeitado
            Sistema-->>Cliente: cancelarReserva()
        end
    end

    Cliente->>Sistema: inserirDadosCartao()

    Sistema->>SistemaPagamento: enviarDadosCartao()

    alt Pagamento aprovado
        SistemaPagamento-->>Sistema: confirmarPagamento()
        Sistema-->>Cliente: disponibilizarIngressos()
    else Pagamento recusado
        SistemaPagamento-->>Sistema: pagamentoRecusado()
        Sistema-->>Cliente: solicitarOutroPagamento()
    end
##UC-01

sequenceDiagram
    actor Cliente
    participant Sistema
    participant EmailService as "Serviço de Email"

    Cliente->>Sistema: inserirEmail()

    Sistema->>EmailService: enviarCodigoConfirmacao(email)
    EmailService-->>Cliente: receberCodigo()

    Cliente->>Sistema: confirmarCodigo(codigo)

    alt Código válido
        Sistema-->>Cliente: solicitarDadosPessoais()

        Cliente->>Sistema: enviarDados(nome, cpf, etc)

        Sistema->>Sistema: verificarDadosValidos()

        alt Dados válidos e únicos
            Sistema-->>Cliente: cadastroConfirmado()
        else Email ou CPF já existente
            Sistema-->>Cliente: informarContaExistente()
        end

    else Código inválido
        Sistema-->>Cliente: erroCodigo()
    end
##UC-04
sequenceDiagram
    participant Sistema
    actor SistemaPagamento

    Sistema->>SistemaPagamento: enviarDadosCartao(dadosCartao)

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


##UC-05

sequenceDiagram
    actor Cliente
    participant Sistema
    participant Ingresso
    actor SistemaPagamento as "Sistema de Pagamento"

    Cliente->>Sistema: acessarMeusIngressos()

    Sistema->>Ingresso: buscarIngressosCliente()
    Ingresso-->>Sistema: listaIngressos()

    Sistema-->>Cliente: mostrarIngressos()

    alt Cliente deseja pagar ingresso pendente
        Cliente->>Sistema: selecionarIngressoPendente()

        Sistema->>SistemaPagamento: enviarDadosPagamento()

        alt Pagamento aprovado
            SistemaPagamento-->>Sistema: confirmarTransacao()
            Sistema->>Ingresso: atualizarStatusPagamento()
            Sistema-->>Cliente: ingressoConfirmado()
        else Sem saldo ou limite
            SistemaPagamento-->>Sistema: pagamentoNaoAprovado()
            Sistema-->>Cliente: informarFalhaPagamento()
        end
    end

    alt Cliente deseja exportar ingresso
        Cliente->>Sistema: selecionarIngressoPago()
        Sistema->>Ingresso: gerarArquivoIngresso()
        Sistema-->>Cliente: exportarIngresso()
    end

##UC-13

sequenceDiagram
    participant Sistema
    participant Relatorio
    participant AncineAPI
    actor Ancine

    Sistema->>Relatorio: gerarRelatorio()

    alt Relatório gerado com sucesso
        Sistema->>AncineAPI: enviarRelatorio(relatorio)
        AncineAPI->>Ancine: enviarRelatorio(relatorio)
        Ancine-->>AncineAPI: confirmarRecebimento()
        AncineAPI-->>Sistema: confirmação
    else Erro ao gerar relatório
        Relatorio-->>Sistema: erro
    end





