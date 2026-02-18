---

![Diagrama_casos_de_uso](https://github.com/JnSGoncalves/Modelagem-de-Software/blob/c771644bbec0722d33f3c39df11abf2b56fc31e6/diagramas/Cliente_Validador_Pgto.drawio.png)

![Diagrama_2](https://github.com/JnSGoncalves/Modelagem-de-Software/blob/5beaa2d41550bb86a374700236b29e28047b313b/diagramas/user_cases_1.drawio.png)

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