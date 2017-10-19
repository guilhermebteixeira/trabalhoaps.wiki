## CdU003 - Gerenciar Jogadores.

**Resumo**: Esse caso de uso é acessado pelo administrador e o possibilita gerenciar as informações de um jogador como por exemplo: analisar seus banimentos, banir e modificar assinatura. 

Tipo: Concreto.

Atores: Administrador.

**_Primário:_** Administrador.

**_Secundário:_**

## Fluxo Principal de Eventos:

P1. O administrador solicita gerenciar jogador.

P2. O sistema apresenta as novas denúncias recebidas. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001))

P3. O administrador escolhe e analisa as denúncias. (A1,E1)

P4. O sistema notifica sobre as novas denúncias feitas pelos usuários. ([MSG002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg002), [RNG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn003))

P5. O administrador solicita as denúncias recebidas.

P6. O sistema apresenta as denúncias. ([MSG005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg005))

P7. O administrador seleciona uma denúncia. ([RN004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn004))

P8. O sistema apresenta a denúncia selecionada.

P9. O administrador analisa a denúncia e solicita a modificação do estado da denúncia.

P10. O sistema modifica o estado da denúncia e notifica o delator.

## Fluxos Alternativos:

**A1** O administrador cancela assinatura.

A1.1. O administrador solicita a lista de usuários que realizaram o pagamento. (E2)

A1.2. O sistema apresenta a lista com os usuários que realizaram o pagamento. ([MSG004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg004))

A1.3. O administrador seleciona um determinado usuário e suas informações. (A2)

A1.4. O sistema apresenta as informações do usuário.

A1.5. O administrador verifica o pagamento do usuário. ([RN001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn001))

A1.6. O administrador seleciona o tipo de assinatura. ([RN005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn005))

A1.7. O sistema atualiza o tipo de assinatura. ([MSG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg003))



**A2** O administrador escolhe banir permanentemente.

A2.1. O administrador solicita as ferramentas de gerenciamento.

A2.2. O sistema apresenta as ferramentas. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001))

A2.3. O administrador escolhe uma determinada ferramenta.

A2.4. O sistema apresenta determinada ferramenta.

A2.5. O administrador solicita a alteração de estado do jogador

## Fluxos de Exceção:

**E1. O sistema não informa nenhuma nova denúncia.**

E1.1. O administrador solicita a exibição de novas denúncias.

E1.2. O sistema não encontra nenhuma denúncia feita. ([MSG006](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg006))

E1.3. O administrador é redirecionado para P2.



**E2. Não possui novos pagamentos.**

E2.1. O administrador solicita os novos pagamentos. 

E2.2. O sistema não encontra nenhum novo pagamento. ([MSG007](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg007))

E2.3. O administrador é redirecionado para P2.


