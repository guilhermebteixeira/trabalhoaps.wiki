## CdU003 - Gerenciar Jogadores.

**Resumo**: Esse caso de uso é acessado pelo administrador e o possibilita gerenciar as informações de um jogador como por exemplo: analisar seus banimentos, banir e modificar assinatura. 

Tipo: Concreto.

Atores: Administrador.

**_Primário:_** Administrador.

**_Secundário:_**

## Fluxo Principal de Eventos:

P1. O administrador solicita gerenciar jogador. 

P2. O sistema notifica sobre a presença de novas denúncias. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001))
([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P2.png))

P3. O administrador solicita ver as denúncias. (E1)

P4. O sistema apresenta uma lista com as denúncias. ([MSG002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg002), [RNG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn003)) ([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P4.png))

P5. O administrador seleciona uma denúncia a ser analisada.

P6. O sistema apresenta as opções para analisar a denúncia. ([MSG005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg005))
([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P6.png))

P7. O administrador assiste a partida.

P8. O administrador solicita o histórico do jogador denunciado.,

P9. O administrador informa o novo estado da denúncia. ([RN004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn004), E1)
([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P9.png))

P10. O sistema apresenta as opções para o administrador gerenciar o jogador.

P11. O administrador escolhe banir temporariamente. (A1,A2)
([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P11.png))

P12. O sistema apresenta um campo de texto para o administrador descrever o motivo da punição. ([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P12.png))

P13. O administrador preenche o campo de texto.

P14. O sistema modifica o estado do jogador. ([RN002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn002-2))
([PROTÓTIPO](https://github.com/guilhermebteixeira/trabalhoaps/blob/master/P13.png))

## Fluxos Alternativos:

**A1. O administrador escolhe banir permanentemente o jogador denunciado.**

A1.1. O sistema apresenta um campo de texto para o administrador descrever o motivo do banimento.

A1.2. O administrador preenche o campo de texto.

A1.3. O sistema altera o estado do jogador. . ([MSG004](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg004))

A1.4. O sistema apresenta para o jogador a mensagem do administrador.

 ([RN001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn001-2))

A1.6. O administrador seleciona o tipo de assinatura. ([RN005](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn005))

A1.7. O sistema atualiza o tipo de assinatura. ([MSG003](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg003)) 



**A2. O administrador escolhe cancelar assinatura.**

A2.1. O administrador solicita as ferramentas de gerenciamento.

A2.2. O sistema apresenta as ferramentas. ([MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001))

A2.3. O administrador escolhe uma determinada ferramenta.

A2.4. O sistema apresenta determinada ferramenta.

A2.5. O administrador solicita a alteração de estado do jogador

## Fluxos de Exceção:

**E1. O administrador verificou que a denúncia não procede.**

E1.1. O administrador solicita a exibição de novas denúncias.

E1.2. O sistema notifica os envolvidos. ([MSG006](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg006))

E1.3. O administrador é redirecionado para P4.



([MSG007](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg007))



