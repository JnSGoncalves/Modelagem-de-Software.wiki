# Diagramas de Atividades

## Caso de Uso 1 e 2 - Cadastrar Cliente e Aderir ao Programa de Fidelidade

```plantuml
@startuml
title Caso de Uso 1 e 2 - Cadastrar Cliente e Aderir ao Programa de Fidelidade

|Cliente|
start
:Informar email;

|Cadastro|
:Enviar codigo de confirmacao;
:codigo: Codigo [enviado];

|Cliente|
:Informar codigo;

|Cadastro|
if (Codigo confirmado?) then (sim)
  :Exibir formulario de cadastro;

  |Cliente|
  :Preencher dados pessoais;

  |Cadastro|
  :Validar formato dos dados;
  :Verificar unicidade de email e cpf;

  if (Dados validos e unicos?) then (sim)
    :Armazenar cadastro;
    :cliente: Cliente [cadastrado];

    |Cliente|
    if (Deseja aderir ao programa de fidelidade?) then (sim)
      :Selecionar adesao;
      :Informar dados do cartao;

      |PagamentoAPI|
      :Validar ativacao da assinatura;

      if (Assinatura aprovada?) then (sim)
        |Fidelidade|
        :Registrar adesao;
        :programa: Fidelidade [ativa];

        |Cadastro|
        :Enviar email com detalhes da contratacao;
      else (nao)
        |Cadastro|
        :Exibir erro de ativacao;
      endif

    else (nao)
    endif

  else (nao)
    :Exibir erro de validacao ou duplicidade;
  endif

else (nao)
  :Exibir erro de confirmacao;
endif

stop
@enduml
```

## Caso de Uso 3 - Reservar Ingresso

```plantuml
@startuml
title Caso de Uso 3 - Reservar Ingresso

|Cliente|
start
:Escolher cinema;
:Escolher filme em cartaz;
:Escolher sessao;

|Sessao|
:Consultar disponibilidade;

|Cliente|
if (Cliente participa da fidelidade?) then (sim)
  |Sessao|
  :Verificar elegibilidade
  para melhores assentos;
else (nao)
endif

|Assento|
:Exibir assentos disponiveis;

|Cliente|
:Escolher um ou mais assentos;
:Vincular um cpf para cada assento;

|Assento|
:Reservar assentos;
:assento: Assento [reservado];

|Cliente|
:Escolher tipo de ingresso;

if (Tipo meia-entrada?) then (sim)
  :Enviar documentos;

  |Validador_de_Documentos|
  :Validar comprovacao;

  if (Documento aprovado?) then (sim)
    |Ingresso|
    :Aplicar valor de meia-entrada;
  else (nao)
    |Assento|
    :Liberar assentos reservados;
    :assento: Assento [disponivel];

    |Reserva|
    :Informar reprovacao documental;
  endif

else (nao)
  |Ingresso|
  :Aplicar valor integral;
endif

|Ingresso|
:Calcular valor final;

|Cliente|
:Informar dados do cartao;

|PagamentoAPI|
:Validar cartao;

if (Dados de pagamento validos?) then (sim)
  :Processar operacao;

  if (Pagamento aprovado?) then (sim)
    |Ingresso|
    :Emitir ingresso;
    :ingresso: Ingresso [pago];

    |Reserva|
    :Disponibilizar ingresso
    em Meus Ingressos;
  else (nao)
    |Reserva|
    :Solicitar nova forma de pagamento;
  endif

else (nao)
  |Reserva|
  :Exibir erro de pagamento;
endif

stop
@enduml
```

## Caso de Uso 4 - Gerenciar Transacao

```plantuml
@startuml
title Caso de Uso 4 - Gerenciar Transacao

|Cliente|
start
:Informar dados do cartao;

|PagamentoAPI|
:transacao: Pagamento [pendente];
:Verificar validade do cartao;

if (Cartao valido?) then (sim)
  :Efetuar cobranca;
  :transacao: Pagamento [em processamento];

  if (Saldo ou limite disponivel?) then (sim)
    :Confirmar deferimento;
    :transacao: Pagamento [aprovado];
  else (nao)
    :Nao aprovar transacao;
    :transacao: Pagamento [recusado];
  endif

else (nao)
  :Recusar transacao;
  :transacao: Pagamento [recusado];
endif

stop
@enduml
```