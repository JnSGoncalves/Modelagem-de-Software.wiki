---

![Diagrama_casos_de_uso](https://github.com/JnSGoncalves/Modelagem-de-Software/blob/2d4d70f3b6e358ace2a7560d598b6b5d661f17a9/diagramas/user_cases_2.drawio.png)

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
  - Caso os dados sejam inválidos ou não estejam no formato especificado, o sistema exibe uma mensagem de erro.
  - Caso os dados únicos (email e cpf) já existam na base de dados o sistema informa que já existe uma conta vinculada ao email e/ou cpf


---

## Caso de Uso 3: Reservar Ingresso
- **Ator Principal:** Cliente, Sistema de Pagamento e Validador de Documentos
- **Descrição:** O cliente pode comprar ingressos escolhendo a sessão e o assento
- **Pré-condição:** Cliente cadastrado e logado no sistema.
- **Pós-condição:** Cliente possui um ou mais ingressos para sessões de filmes.
- **Fluxo Principal:**
  1. O cliente escolhe um filme em cartaz na página inicial
  2. O cliente escolhe uma sessão
  3. O cliente escolhe um ou mais assentos disponíveis
  4. O cliente vincula um cpf único à cada um dos assentos escolhidos
  5. O cliente escolhe a modalidade de ingresso 'inteira' ou 'meia-entrada' na tela de pagamento
  6. O cliente efetua o pagamento
  7. O sistema de pagamento processa a operação
  8. O sistema disponibiliza o(s) ingresso(s) na aba 'meus ingressos'
- **Fluxo Alternativo:**
  - Caso o cliente participe do programa de fidelidade, o sistema disponibiliza a escolha preferencial dos melhores assentos para sessões no mínimo D+2 (2 dias após a data atual)
  - Caso o cliente escolha a modalidade 'meia-entrada', o sistema solicita documentos comprobatórios das condições necessárias.
  - O sistema encaminha os documentos ao validador de documentos.
  - O sistema mantém os ingressos reservados aguardando a validação dos documentos.
  - Caso o validador não aprove os documentos os ingressos reservados ficam novamente à disposição.
  - Caso o pagamento não seja aprovado, o sistema pede que o usuario tente outra forma de pagamento.
- **Fluxo de Erro:**
  - Caso os dados de pagamento sejam inválidos, o sistema exibe uma mensagem de erro.


---

## Caso de Uso 4: Gerenciar transação
- **Ator Principal:** Sistema de Pagamento
- **Descrição:** O Sistema de Pagamento recebe os dados de cartão para verificar se é possível realizar uma transação
- **Pré-condição:** Transação necessitando de validação 
- **Pós-condição:** Transação aprovada
- **Fluxo Principal:**
  1. O sistema de pagamento verifica se os dados recebidos são de um cartão válido
  2. O sistema de pagamento efetua a cobrança do valor
  3. O sistema de pagamento confirma o deferimento da transação
- **Fluxo Alternativo:**
  - Caso não haja saldo/limite para efetuar a cobrança o sistema de pagamento não aprova a transação

---

## Caso de Uso 4: Visualizar Ingressos Reservados
- **Ator Principal:** Cliente
- **Descrição:** O Cliente verifica
- **Pré-condição:** Transação necessitando de validação 
- **Pós-condição:** Transação aprovada
- **Fluxo Principal:**
  1. O sistema de pagamento verifica se os dados recebidos são de um cartão válido
  2. O sistema de pagamento efetua a cobrança do valor
  3. O sistema de pagamento confirma o deferimento da transação
- **Fluxo Alternativo:**
  - Caso o Cliente queira imprimir ou compartilhar um ingresso, o sistema exporta o ingresso em um arquivo
  - Caso não haja saldo/limite para efetuar a cobrança o sistema de pagamento não aprova a transação


---