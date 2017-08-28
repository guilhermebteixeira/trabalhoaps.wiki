## CdU001 – Fazer assinatura premium

**Resumo**: Efetuar a compra da assinatura premium dá diversos benefícios para jogar nos servidores da gamersclub.

Tipo: Concreto

Atores: User

**_Primário:_** User

**_Secundário:_**

## Fluxo Principal de Eventos:

P1. O Sistema exibe a tela inicial

P2. O usuário seleciona a opção de efetuar assinatura

P3. O sistema apresenta os beneficios da assinatura

P4. O sistema apresenta as opções de pagamento

P5. O usuário solicita a compra da assinatura. ([RN001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn001))

P6. O sistema redireciona para a página de inserção dos dados da forma de pagamento. 

P7. O usuário preenche os campos com os dados. 

P8. O Usuário confirma a compra. 

P9. O sistema aprova a solicitação da compra. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001), [RN002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn002))

P10. O sistema altera a assinatura de 'grátis' para 'premium'


## Fluxos Alternativos:

**A1** O usuário retorna ao menu principal

A1.1 Entre P2 e P4, e em P9. O sistema apresenta uma opção de voltar para menu inicial.

A1.2 O usuário clica na opção e é redirecionado para o menu inicial.


**A2** O usuário escolhe como alterar o método de pagamento

A2.1 Com isso, o usuário é redirecionado para outro site

A2.2 Após efetuar a compra os sistemas se comunicam e a compra é confirmada

A2.3 Após isso o usuário é redirecionado para o site

## Fluxos de Exceção:

**E1. Cancelamento de compra**

E1.1. Após P6 ou A2.1

E1.2. O usuário decide desistir da compra e cancela a mesma.

E1.3. Retorna ao fluxo principal em P1. [MS002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg002)


** E2. Troca de método de pagamento**

E2.1 Após P5 ou A2.1 o usuário decide trocar o método de pagamento

E2.2 Com isso o usuário é redirecionado para P4 [MS003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg003)


