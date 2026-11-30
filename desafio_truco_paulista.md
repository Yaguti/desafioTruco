Anna Lísia de Almeida Yaguti RA145093
Verônica Manami Kitamura RA145096

# Análise de Sistemas de Software - Desafio

O objetivo dessa atividade é:
1. Criar os Casos de Uso de um sistema de truco paulista, que consiste em 1 usuário e 3 bots simples (dois adversários e um parceiro), e escrever a descrição de cada caso de uso.
2. Implementar esse sistema funcionalmente com interface gráfica.

---

## Casos de Uso

* **UC01 – Iniciar nova partida / Reiniciar partida:** Permite ao usuário iniciar uma nova partida a partir da tela inicial, do menu superior ou da tela de fim de jogo, configurando a mesa com 4 jogadores (usuário e parceiro frente a frente, adversários nas laterais), zerando o placar e iniciando a primeira mão (descartando a partida atual, se houver).
* **UC02 – Escolher perfil do bot parceiro:** Permite ao usuário selecionar o estilo de comportamento do seu bot parceiro (*Cauteloso*, *Equilibrado* ou *Blefador*) antes de iniciar a partida, definindo suas probabilidades de blefe, frequência de pedido de truco, estratégia de abertura e honestidade nos sinais.
* **UC03 – Consultar ajuda e regras:** Permite ao usuário abrir a janela de ajuda a partir de diferentes pontos da interface (direcionando para a aba contextual correspondente), pausando automaticamente a partida em andamento enquanto o usuário navega pelos tópicos e retomando o jogo ao fechar.
* **UC04 – Preparar mão:** Processo automático do sistema que embaralha o baralho de 40 cartas, distribui 3 cartas para cada jogador, define a "vira" e a manilha da mão, alterna o jogador "mão" em sentido anti-horário e verifica condições especiais de início (Mão de Onze ou Mão de Ferro).
* **UC05 – Jogar carta:** Permite ao usuário selecionar e lançar uma carta da sua mão na sua vez de jogar (aberta, ou coberta/virada para baixo a partir da 2ª rodada), validando o turno e acionando o próximo jogador ou a avaliação da rodada.
* **UC06 – Executar jogada do bot:** Controla a ação dos bots (parceiro e adversários) na sua vez de jogar, simulando um tempo de pensamento e escolhendo qual carta lançar (aberta ou coberta) com base em suas próprias cartas, nas informações públicas da mesa, no seu perfil e nos sinais trocados.
* **UC07 – Pedir / aumentar a aposta (Truco):** Permite ao usuário ou a um bot solicitar o aumento do valor da mão (Truco, Seis, Nove ou Doze) antes de lançar sua carta, pausando o turno e transferindo a decisão de resposta para a dupla adversária.
* **UC08 – Responder à aposta:** Permite ao usuário responder a um pedido de aumento feito pelos adversários, escolhendo entre aceitar o novo valor da mão, correr (entregando os pontos anteriores ao pedido) ou aumentar a aposta para o próximo nível.
* **UC09 – Processar decisão de aposta do bot:** Determina como os bots decidem pedir truco (incluindo blefes conforme o perfil) ou responder a uma aposta feita pela dupla do usuário (aceitando, correndo ou aumentando com base na força da mão e nos sinais da rodada).
* **UC10 – Comunicar via sinais:** Permite a troca de sinais visuais entre o usuário e o bot parceiro (enviando sinais específicos, perguntando ao parceiro ou recebendo sinais espontâneos), influenciando a estratégia da dupla e aplicando a chance de 18% de os adversários interceptarem o sinal e ajustarem seu jogo.
* **UC11 – Decidir mão de onze:** Gerencia a regra especial quando uma dupla atinge exatos 11 pontos, permitindo que os parceiros vejam as cartas um do outro para decidir se jogam a mão valendo 3 pontos ou se correm concedendo 1 ponto aos adversários.
* **UC12 – Avaliar rodada e mão:** Processo interno do sistema que compara as cartas abertas na mesa ao fim de cada rodada, aplica as regras de vitória e empate (cangado), define quem inicia a rodada seguinte e, ao fim da mão, soma os pontos ao placar.
* **UC13 – Consultar histórico da partida:** Permite ao usuário acompanhar e rolar o painel lateral (ou inferior) sempre visível que registra cronologicamente todos os eventos da partida atual, como manilhas, jogadas, pedidos de truco, sinais e pontuação.
* **UC14 – Encerrar partida e exibir resultado:** Finaliza o jogo assim que uma das duplas atinge 12 pontos ou mais, bloqueando novas jogadas, exibindo a mensagem de vitória ou derrota com o placar final e oferecendo a opção de iniciar uma nova partida.

---

## Requisitos Funcionais (RF)

* **RF01 – Gerenciamento de Partida:** O sistema deve permitir iniciar uma nova partida ou reiniciar uma partida em andamento a qualquer momento, posicionando 4 jogadores na mesa (usuário e parceiro frente a frente; adversários nas laterais), zerando o placar ($0 \times 0$) e limpando o histórico.
* **RF02 – Seleção de Perfil do Bot Parceiro:** O sistema deve permitir ao usuário escolher o perfil de comportamento do seu parceiro (*Cauteloso*, *Equilibrado* ou *Blefador*) antes de iniciar a partida, mantendo o último perfil selecionado pré-marcado.
* **RF03 – Distribuição e Definição de Manilha:** O sistema deve embaralhar as 40 cartas, distribuir 3 cartas para cada jogador e virar a 13ª carta no centro da mesa ("vira") para definir automaticamente a manilha da mão.
* **RF04 – Controle de Turnos e Jogada de Cartas:** O sistema deve gerenciar a ordem das jogadas em sentido anti-horário, permitindo ao usuário selecionar e lançar uma carta na sua vez e bloqueando ações fora do turno.
* **RF05 – Jogada de Carta Coberta:** O sistema deve habilitar a opção "Jogar coberta" a partir da 2ª rodada da mão, permitindo ao usuário (e aos bots) lançar uma carta virada para baixo.
* **RF06 – Sistema de Apostas (Truco):** O sistema deve permitir solicitar e responder a aumentos de aposta (Truco, Seis, Nove, Doze), oferecendo ao usuário as opções *Aceitar*, *Correr* ou *Aumentar* (quando aplicável) e encerrando a mão imediatamente caso uma dupla corra.
* **RF07 – Inteligência Artificial dos Bots:** O sistema deve controlar as ações dos 3 bots (jogadas abertas/cobertas, pedidos de truco, blefes e respostas), respeitando os parâmetros de seus perfis (Adversário 1 blefador, Adversário 2 cauteloso e Parceiro configurável).
* **RF08 – Sistema de Sinais entre Parceiros:** O sistema deve disponibilizar um menu de sinais na vez do usuário (permitindo enviar 5 tipos de sinais ou perguntar ao parceiro), além de permitir sinais espontâneos do bot parceiro e processar a reação de ambos.
* **RF09 – Gestão de Mãos Especiais:** O sistema deve detectar automaticamente as condições de *Mão de Onze* (revelando as cartas do parceiro e solicitando decisão entre jogar por 3 pontos ou correr) e *Mão de Ferro* (ocultando as cartas do usuário e bloqueando truco e sinais).
* **RF10 – Avaliação de Rodadas, Placar e Fim de Jogo:** O sistema deve comparar as cartas da mesa ao fim de cada rodada, contabilizar vitórias e empates nos indicadores visuais, somar os pontos da mão ao placar geral e encerrar a partida quando uma dupla atingir 12 pontos ou mais.
* **RF11 – Painel de Histórico em Tempo Real:** O sistema deve registrar e exibir cronologicamente em um painel lateral/inferior todos os eventos da partida (início de mão, vira/manilha, jogadas, trucos, sinais e pontuação), rolando automaticamente para a última entrada.
* **RF12 – Central de Ajuda Contextual:** O sistema deve exibir uma janela modal de ajuda dividida em 5 abas (*Regras*, *Sinais*, *Carta coberta*, *Truco e pontos* e *Perfis dos bots*), abrindo diretamente na aba correspondente ao botão acionado.

---

## Requisitos Não Funcionais (RNF)

* **RNF01 – Usabilidade e Feedback Visual:** A interface deve destacar visualmente o jogador da vez, a manilha (brilho dourado), as cartas cobertas (borda tracejada), os balões de fala temporários ("TRUCO!", "Aceito!", emojis de sinais) e os indicadores circulares de resultado das 3 rodadas.
* **RNF02 – Animações e Fluidez:** O sistema deve apresentar animações suaves (via Web Animations API) para a distribuição das cartas a partir do baralho, lançamento das cartas para o centro e recolhimento das cartas em direção à dupla vencedora.
* **RNF03 – Naturalidade da IA (Temporização):** Os bots devem simular tempo de pensamento através de pausas assíncronas antes de jogar (1,8s a 3,6s) e antes de responder a pedidos de truco (2,0s a 4,0s).
* **RNF04 – Controle de Estado e Pausa:** Ao abrir a janela de ajuda durante uma partida, o sistema deve suspender imediatamente a execução dos temporizadores e turnos dos bots, retomando exatamente do ponto onde parou ao fechar a janela (por botão, clique externo ou tecla `Esc`).
* **RNF05 – Responsividade e Suporte a Temas:** A interface deve ser responsiva (adaptando o grid da mesa e reposicionando o histórico abaixo da mesa em telas menores que 760px), respeitar áreas seguras de dispositivos móveis (`safe-area-inset`) e suportar automaticamente os modos claro e escuro (`prefers-color-scheme`).
* **RNF06 – Isolamento de Informação (Fair Play):** A lógica de decisão dos bots deve acessar exclusivamente suas próprias cartas, as cartas abertas na mesa e os sinais explicitamente trocados ou interceptados, sem leitura direta das mãos ocultas.
* **RNF07 – Arquitetura Autocontida (Portabilidade):** O sistema deve ser executado integralmente no navegador (client-side) em arquivo único HTML5/CSS3/JavaScript puro, sem necessidade de servidor backend ou dependências externas.

---

## Regras de Negócio (RN)

* **RN01 – Formação da Mesa e Perfis Fixos:** O jogo é disputado em duplas fixas: *Nós* (Usuário na posição inferior e Parceiro no topo) contra *Eles* (Adversário 1 à direita, perfil Blefador; Adversário 2 à esquerda, perfil Cauteloso).
* **RN02 – Baralho Limpo e Hierarquia de Cartas:** Utiliza-se o baralho de 40 cartas (excluindo 8, 9, 10 e curingas). A ordem crescente de força é:
  $$4 < 5 < 6 < 7 < Q < J < K < A < 2 < 3$$
  A manilha é sempre a carta de valor imediatamente seguinte à "vira" (com retorno cíclico do `3` para o `4`), respeitando a hierarquia de naipes:
  $$\diamondsuit \text{ (Ouros)} < \spadesuit \text{ (Espadas)} < \heartsuit \text{ (Copas)} < \clubsuit \text{ (Paus / Zap)}$$
* **RN03 – Critérios de Vitória e Empate na Mão (Cangado):** Vence a mão a dupla que ganhar 2 das 3 rodadas. Em caso de empate (cartas mais fortes da rodada pertencentes a duplas opostas):
  * **Empate na 1ª rodada:** vence a mão quem ganhar a 2ª rodada.
  * **Empate na 2ª ou 3ª rodada** (após uma dupla já ter vencido a 1ª): vence a mão quem ganhou a 1ª rodada.
  * **Empate nas 3 rodadas:** vence a dupla do jogador que iniciou a mão ("mão").
  * Quem vence uma rodada inicia a próxima; em caso de empate, inicia novamente quem abriu a rodada empatada.
* **RN04 – Regras da Carta Coberta:** Só pode ser jogada a partir da 2ª rodada. Possui valor nulo (`-1`), perdendo para qualquer carta aberta. Se todas as cartas da rodada forem cobertas, a rodada empata. Os bots jogam carta coberta com 70% de probabilidade (a partir da 2ª rodada) quando não conseguem superar a maior carta da mesa ou quando seu parceiro já está vencendo.
* **RN05 – Escada de Apostas e Bloqueio de Aumento Consecutivo:** A mão inicia valendo 1 ponto e segue a progressão:
  $$1 \rightarrow 3 \text{ (Truco)} \rightarrow 6 \text{ (Seis)} \rightarrow 9 \text{ (Nove)} \rightarrow 12 \text{ (Doze)}$$
  A dupla que pediu o último aumento não pode pedir o próximo nível consecutivamente. Se uma dupla correr, a dupla solicitante ganha os pontos referentes ao patamar imediatamente anterior ao pedido.
* **RN06 – Regras da Mão de Onze e Mão de Ferro:**
  * **Mão de Onze:** Quando apenas uma dupla tem 11 pontos, a mão passa a valer 3 pontos e pedidos de truco são bloqueados. Se a dupla com 11 correr, a dupla adversária ganha 1 ponto. Os bots adversários correm automaticamente se a força média combinada de suas mãos for inferior a $0,38$.
  * **Mão de Ferro:** Quando ambas as duplas atingem 11 pontos ($11 \times 11$), a mão vale 1 ponto, o usuário joga "às cegas" (cartas viradas) e truco e sinais ficam desabilitados.
* **RN07 – Dinâmica, Limites e Interceptação de Sinais:**
  * O usuário pode enviar no máximo **1 sinal por rodada** (não consome o turno) e o bot parceiro pode enviar no máximo **1 sinal espontâneo por mão**.
  * Todo sinal (do usuário ou do parceiro) possui **18% de probabilidade** de ser percebido pelos adversários, fazendo com que ajustem sua agressividade na mão atual.
  * O bot parceiro pode emitir sinais falsos (blefe) de acordo com seu perfil: *Cauteloso* (0%), *Equilibrado* (5%) e *Blefador* (30%). O usuário também pode blefar nos sinais, e o parceiro sempre confiará na informação recebida.

---

**Simulador do projeto:**  
[Acessar no Google Drive](https://drive.google.com/file/d/1c-cO8zjey-Zhhwx-j8F2WnT9gVhulOxY/view?usp=sharing)