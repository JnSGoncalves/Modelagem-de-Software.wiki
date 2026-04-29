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