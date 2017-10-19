## CdU003 - Gerenciar Jogadores.

**Resumo**: Esse caso de uso é acessado pelo administrador e o possibilita gerenciar as informações de um jogador como por exemplo: analisar seus banimentos, banir e modificar assinatura. 

Tipo: Concreto.

Atores: Administrador.

**_Primário:_** Administrador.

**_Secundário:_**

## Fluxo Principal de Eventos:

P1. O administrador solicita gerenciar jogador.

P2. O sistema notifica sobre a presença de novas denúncias. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001))

P3. O administrador solicita ver as denúncias. (E1)

P4. O sistema apresenta uma lista com as denúncias. ([MSG002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg002), [RNG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn003))

P5. O administrador seleciona uma denúncia a ser analisada.

P6. O sistema apresenta as opções para analisar a denúncia. ([MSG005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg005))
P6.1 O administrador assiste a partida.
P6.2 O administrador solicita o histórico do jogador denunciado.,

P7. O administrador informa o novo estado da denúncia. ([RN004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn004))

P8. O sistema apresenta as opções para o administrador gerenciar o jogador.

P9. O administrador escolhe banir temporariamente. (A1,A2)

P10. O sistema modifica o estado do jogador. ([RN002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn002-2))

## Fluxos Alternativos:

**A1** O administrador escolhe banir permanentemente o jogador denunciado.

A1.1. O administrador avalia a gravidade da denúncia.

A1.2. O sistema apresenta . ([MSG004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg004))

A1.3. O administrador seleciona um determinado usuário e suas informações. (A2)

A1.4. O sistema apresenta as informações do usuário.

A1.5. O administrador verifica o pagamento do usuário. ([RN001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn001))

A1.6. O administrador seleciona o tipo de assinatura. ([RN005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn005))

A1.7. O sistema atualiza o tipo de assinatura. ([MSG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg003))



**A2** O administrador escolhe cancelar assinatura.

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


