# Visão e pilares

## Pitch

**Aprovado como conceito-base:** um RPG de cartas colecionáveis para celular na horizontal, com apresentação HD-2D, personagens desbloqueáveis, decks por afinidade e runs em mapa ramificado. O jogador escolhe um personagem, monta combinações pela ordem e pela cor das cartas, lê a intenção inimiga e tenta chegar o mais longe possível. Fora da run, moedas compram upgrades permanentes e a coleção abre novas builds.

## Fantasia do jogador

O jogador não é só alguém clicando na carta de maior dano. Ele é o estrategista que enxerga uma sequência antes dela acontecer: guarda energia, prepara um estado no inimigo, descarta uma carta pelo Eco, infunde a próxima jogada e interrompe o golpe que mataria o personagem.

A sensação alvo é: **“eu montei isso”**. A mão sorteada cria a situação; a decisão do jogador cria o combo.

## Pilares

### 1. Sequência é estratégia — Aprovado

A ordem das cartas importa por cor, elemento/estado e pares específicos. Jogar a carta mais forte primeiro nem sempre é a melhor jogada.

Teste do pilar: se trocar a ordem de duas cartas nunca mudar a decisão, o sistema falhou.

### 2. Personagem é ritmo — Aprovado

Energia máxima, recuperação, vida, afinidades e passivas fazem cada personagem jogar em outro compasso. Cavaleiro constante, Mago explosivo e Ladrão de muitas decisões pequenas não podem ser o mesmo deck com skin diferente.

Teste do pilar: trocar de personagem precisa mudar custo ideal, tamanho de combo, risco e cartas desejadas.

### 3. Descarte e intenção são jogáveis — Aprovado

Eco transforma descarte em recurso. Interrupção transforma a intenção inimiga em alvo de decisão, não só em aviso para defender.

Teste do pilar: uma mão sem ataque direto ainda precisa ter jogada interessante em parte relevante dos turnos.

### 4. Colecionar abre builds — Aprovado como conceito

Personagens, cartas, raridade e pacotes servem para variar estratégias. Coleção não pode virar apenas número maior nem obrigação de grind para o personagem básico funcionar.

Teste do pilar: uma carta nova boa precisa abrir uma build ou mudar uma escolha, não só substituir a carta anterior em todo deck.

### 5. Run é aposta legível — Aprovado como conceito

Mapa ramificado, batalha, baú, evento, sala secreta e mini-boss criam escolha de rota e risco. O jogador precisa entender o que está arriscando antes de entrar no nó.

Teste do pilar: morte e derrota precisam ter causa legível; recompensa grande precisa vir com risco visível.

### 6. Bonito, simples e com cara própria — Aprovado como direção

HD-2D, celular horizontal, animações fluidas e identidade visual própria sem cara de IA genérica. A direção detalhada anterior é proposta até Isaac aprovar uma fatia visual.

Teste do pilar: silhueta, cor da carta, intenção inimiga e custo precisam ser legíveis em tela pequena antes de qualquer detalhe bonito.

## Anti-pilares

- **Aleatoriedade burra:** sorteio sem informação, sem manipulação e sem decisão não é imprevisibilidade boa.
- **Combo decorado demais:** se o jogador precisa memorizar dezenas de receitas específicas para jogar, o sistema virou prova.
- **Personagem como skin:** energia, passiva e afinidade precisam mudar o plano.
- **Raridade como poder obrigatório:** carta rara pode mudar regra e abrir build; não pode apagar carta comum em toda situação.
- **Tema musical nas mecânicas:** rejeitado por Isaac. A identidade das mecânicas é RPG clássico de cartas. Breakcore só pode aparecer como referência antiga de apresentação/áudio, sem virar regra nem fato aprovado novo.
- **Implementação antes de decisão:** código e arte só depois do ok explícito na rodada.

## Loops

### Turno — Aprovado em estrutura

Comprar cartas, ler intenções, decidir sequência e energia, jogar cartas, resolver Eco/Interrupção quando aplicável, descartar o restante e enfrentar o turno inimigo.

### Batalha — Aprovado em estrutura

Vencer sem gastar vida e recursos demais, porque vida e deck atravessam a run. Duração alvo e números finos são proposta de balanceamento.

### Run — Aprovado como conceito

Escolher rota no mapa ramificado, adaptar o deck com recompensas, decidir risco em evento/baú/sala secreta e enfrentar mini-boss perto do fim do trecho.

### Meta — Aprovado como conceito

Desbloquear personagens e passivas jogando, colecionar cartas, abrir pacotes, gastar moedas em upgrades permanentes e voltar para runs com builds novas.

## Escopo

**Aprovado:** conceito, C2–C5, três mecânicas centrais, quatro cores, taxonomia da carta, combos em camadas, energia máxima/recuperação e estrutura de passivas.

**Proposta:** recortes de MVP, quantidade de personagens/cartas/atos/inimigos/eventos/telas, economia detalhada, nomes, tema visual e números finos herdados da documentação anterior.

**Em aberto:** nome final, tema/mundo, identidade dos personagens, ordem fina de desbloqueio, monetização, arte produzida por quem/como e dificuldade/modos. Ver [Decisões em aberto](../producao/decisoes-em-aberto.md).

## Critérios de aceitação do conceito

- Em playtest, o jogador consegue explicar por que jogou uma carta antes da outra em pelo menos parte dos turnos decisivos.
- Dois personagens com o mesmo conjunto inicial de cartas geram planos diferentes por energia/passiva/afinidade.
- Eco e Interrupção aparecem como decisão real, não como enfeite raro demais ou obrigatório demais.
- Uma derrota pode ser explicada pela intenção anunciada, pela rota escolhida ou pela sequência errada, sem depender de sorteio escondido.
- A tela de batalha continua legível em celular horizontal pequeno: custo, cor, tipo, intenção e vida sem zoom.
