## CdU002 – Jogar Partida

### Resumo:
Este caso de uso se refere ao user escolher um modo de jogo ou aguardar no lobby se a partida já estiver em andamento

### Tipo: Concreto

**_Atores:_** User

**_Primário:_** User


## Fluxo Principal de Eventos:

P1. O Sistema exibe a tela inicial

P2. O Usuário seleciona a opção desejada

P3. O Sistema exibe os modos de jogo 

P4. O Usuário escolhe o modo desejado

P5. O sistema leva o usuário para o modo escolhido

P5.1 Escolhendo o modo de jogo competitivo.

P5.1.1 O usuário escolhe "entrar em lobby". [RN001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn001-1)

P5.1.2 O usuário é redirecionado para o Lobby. [MSG001](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg001-1)

P5.1.3 O usuário aceita a partida.

P5.1.4 O usuário é redirecionado para a partida.

P5.2 Escolhendo o modo de jogo deathmatch.

P5.2.1. O usuário entra na partida [MSG002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-msg002-1)

P5.2.2 O usuário é redirecionado pra partida.

## Fluxos Alternativos:

**A1** O usuário seleciona servidor.

A1.1 No P5.2, o usuário escolher a opção "exibir lista de servers"

A1.2 O usuário seleciona o server que deseja entrar. [RN002](https://github.com/guilhermebteixeira/trabalhoaps/wiki/Regras-de-Neg%C3%B3cio-e-Mensagens-do-sistema#-rn002-1)

A1.3 O usuário é redirecionado pra partida.

**A2** O usuário escolhe outro modo de jogo.

A2.1 No P5.1 e P5.2 O sistema exibe a opção de escolher outro modo de jogo.

A2.2 O usuário escolhe a opção de escolher outro modo de jogo.

A2.2 O usuário é redirecionado para P3.


## Fluxos de Exceção:

### E1 Nenhuma partida encontrada.

E1.1 Em P5.2.1 o sistema não redireciona para alguma partida pois não tem nenhuma disponível.

E1.2 O Usuário é redirecionado para P1.


### E2 O sistema não possui servidores ativos.

E2.1 Em A1.1 o usuário não encontra servidores operando.

E2.2 O Usuário acaba sendo redirecionado para P1.