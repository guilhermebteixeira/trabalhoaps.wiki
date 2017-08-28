### CdU001 - Especificação do Caso de Uso
# **Resumo:** 
**Tipo:** Concreto 

**Atores:** User 
 * _Primário:_ User 
 * _Secundário:_ 

## Fluxo Principal de Eventos: 
P1. O Sistema exibe a tela inicial 

P2. O usuário seleciona a opção de efetuar assinatura 

P3. O sistema apresenta os beneficios da assinatura 

P4. O sistema apresenta as opções de pagamento 

P5. O Usuário solicita a compra da assinatura 

P6. O Sistema aprova a compra 

P7. O Usuário realiza o pagamento  

P8. O sistema confirma a compra  

P9. O sistema altera a assinatura de 'grátis' para 'premium' 


## Fluxos Alternativos:  
A1 O usuário retorna ao menu principal  


A2. O usuário escolhe como método de pagamento débito online 

A2.1. Com isso, o usuário é redirecionado para outro site 

A2.2. Após efetuar a compra os sistemas se comunicam e a compra é confirmada 

A2.3 Após isso o usuário é redirecionado para o site 


## Fluxos de Exceção: 

**E1. Cancelamento de compra**

E1.1. Após P6 ou A2.1 

E1.2. O usuário decide desistir da compra e cancelar a mesma [msg001] 

E1.3. Retorna ao fluxo principal em P1 



**E2. Troca de método de pagamento**

E2.1 Após P5 ou A2.1 o usuário decide trocar o método de pagamento 

E2.2 Com isso o usuário é redirecionado para P4 [msg002]  


