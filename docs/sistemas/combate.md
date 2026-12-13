# Combate

## Estado das decisões

**Aprovado:** batalha por turnos, um personagem por run, intenção inimiga visível, sequência importa, Eco/descarte ativo, Interrupção da intenção, energia máxima + recuperação por personagem e compatibilidade híbrida.

**Proposta:** tamanhos finos de mão, vida, dano, status, recompensa e duração de batalha. Números herdados da documentação anterior e da Fase 0 são ponto de partida para simulação, não cânone final.

## Fluxo de turno

1. **Início do turno do jogador:** efeitos de início de turno resolvem em ordem fixa; energia recupera até o máximo do personagem; cartas são compradas.
2. **Ação do jogador:** jogar cartas pagando energia, na ordem escolhida. A sequência pode ativar Infusão, Intensidade, combo de elemento/estado, Eco e Interrupção.
3. **Fim do turno do jogador:** efeitos de fim de turno resolvem; a mão restante é descartada, salvo efeito explícito de retenção. Eco de descarte resolve nesta janela quando a carta disser isso.
4. **Turno inimigo:** cada inimigo executa a intenção anunciada, salvo morte, Interrupção, atraso ou outro efeito explícito. Depois anuncia a próxima intenção.
5. **Fim da batalha:** ao zerar o HP do último inimigo, a batalha termina e a recompensa da run é gerada. Ao zerar o HP do personagem, a run termina.

A ordem exata de efeitos simultâneos precisa ser determinística e testável: morte, início/fim de turno, carta jogada, reações, compra/descarte e contagem de durações. Animação nunca decide regra; ela mostra a fila de eventos do motor.

## Mão, compra e descarte

**Proposta de partida:** mão de 5 cartas, limite de mão 10, descarte total no fim do turno salvo retenção explícita, reembaralhamento do descarte quando a pilha de compra acabar.

Esses valores vieram da Fase 0 e da documentação anterior. Eles precisam ser revalidados com energia variável por personagem: personagem de recuperação alta pode precisar de cartas mais baratas ou mão menor; personagem explosivo pode precisar de retenção, compra ou preparação para não passar turnos mortos.

Casos-limite obrigatórios:

- Comprar com mão cheia: excedente vai para o descarte de forma visível, nunca some sem mostrar.
- Pilha de compra vazia no meio da compra: embaralhar o descarte e continuar.
- Deck inteiro na mão, exaurido ou descartado sem compra possível: turno segue com o que houver.
- Carta sem energia suficiente não pode ser jogada; custo zero sempre pode, salvo proibição explícita.
- Encerrar turno com energia e cartas na mão é permitido; energia guardada segue a regra de máximo/recuperação.

## Intenção inimiga

**Aprovado:** intenção visível antes do turno do jogador.

A intenção mostra tipo de ação e número relevante: dano por golpe, quantidade de golpes, escudo, buff, debuff, invocação ou ação especial. Se o jogador alterar força, fraqueza ou outro modificador, o número exibido atualiza.

Regra de justiça: dano relevante não chega sem anúncio prévio. O inimigo cumpre a intenção anunciada salvo efeito explícito do jogador ou morte. Esconder a próxima intenção é aceitável; trocar a intenção atual porque o jogador defendeu não é.

## Interrupção

**Aprovado como mecânica central.** Interrupção é mexer na intenção inimiga em vez de apenas defender contra ela.

Formas propostas, a fechar por carta/personagem:

- **Atrasar:** a ação acontece depois, possivelmente mais forte.
- **Desviar:** muda o alvo da ação.
- **Copiar/samplear em sentido mecânico:** o jogador ganha versão menor do efeito anunciado. O nome final não deve carregar tema musical.
- **Quebrar:** cancela buff, invocação ou parte da ação, com custo ou compensação para o inimigo.
- **Roubar o momento:** matar ou incapacitar antes da ação concede recompensa, energia, carta ou estado.

Interrupção forte precisa de custo, condição ou limite por turno/batalha. Cancelar chefe de graça apaga a intenção como sistema. Elite e boss podem reduzir o efeito em vez de ignorar a carta, para nenhuma build ficar inútil.

## Eco

**Aprovado como mecânica central.** Eco é o efeito de uma carta quando ela não é simplesmente jogada: descartada sem jogar, exaurida, reciclada no reembaralhamento ou devolvida à mão por efeito explícito.

Exemplos de proposta:

- Defesa que dá escudo menor ao ser descartada.
- Ataque que volta do descarte com bônus uma única vez.
- Carta fraca que cresce após ser descartada algumas vezes na batalha.
- Carta exaurida que deixa uma cópia temporária ou estado no deck.

Eco precisa ser legível na carta e menor que o efeito jogado, salvo carta desenhada especificamente para descarte. Se descartar for sempre melhor que jogar, a mão vira espera; se Eco for irrelevante, volta a ser descarte morto.

## Afinidade híbrida

**Aprovado:** afinidade forte melhora o efeito principal, normal mantém, fraca enfraquece e proibida não entra no deck. Custo nunca muda por afinidade.

A matriz fina por personagem, cor e família é proposta até os personagens serem fechados. A regra precisa aparecer na carta já ajustada, com valor base visível quando houver diferença.

## Dano e defesa

**Proposta de fórmula de partida:**

```text
dano_bruto = dano_base
           + ajuste_de_afinidade
           + bônus_de_combo_limitado
           + força_do_atacante
           - redução_do_alvo

dano_no_hp = max(0, dano_bruto - bloqueio_do_alvo)
```

Variáveis:

- `dano_base`: número impresso ou gerado pela carta.
- `ajuste_de_afinidade`: positivo, zero ou negativo conforme personagem/cor/família.
- `bônus_de_combo_limitado`: soma de Infusão, Intensidade e elemento/estado, limitada pelo teto anti-empilhamento.
- `força_do_atacante`: buff/debuff permanente ou temporário da batalha.
- `redução_do_alvo`: armadura, resistência ou trava de dano quando existirem.
- `bloqueio_do_alvo`: escudo temporário que absorve antes do HP.

Exemplo conferido: carta de 7 de dano, afinidade +2, combo +3, força 0, redução 0 e bloqueio 5 resulta em dano bruto 12 e dano no HP 7.

Faixas de proposta para simulação inicial: carta comum de 1 energia causa 6–7 de dano em alvo único ou 5–6 de bloqueio; carta de 2 energias fica em 13–16 de impacto; carta de 3 energias fica em 20–24 ou muda a luta. Com energia variável, o orçamento precisa ser medido por energia média por turno de cada personagem, não só pelo custo impresso.

## Status e estados

**Proposta:** manter lista fechada e curta. Status novo só entra se fizer decisão diferente dos existentes.

Candidatos herdados e novos, ainda sem cânone final: Bloqueio, Vulnerável, Fraco, Veneno, Sangramento, Queimadura, Molhado, Congelado, Marcado, Evasão, Atordoado, Trava Vital e estados de elemento usados por combos.

Cada status precisa de regra exata: quando aplica, quando ticka, como empilha, quando expira, o que ignora e como aparece na tela.

## Critérios de aceitação

- Mesma seed e mesmas ações produzem o mesmo resultado em replay.
- Intenção exibida bate com a ação executada, salvo Interrupção/morte/efeito explícito registrado em evento.
- Eco resolve uma vez por gatilho válido e não duplica em reembaralhamento sem texto explícito.
- Interrupção em elite/boss tem efeito reduzido ou custo claro, nunca silêncio total sem explicação na carta.
- Carta com afinidade fraca mostra efeito ajustado e continua podendo ser escolha válida por combo, Eco ou Interrupção.
- Simulação registra dano por turno, vida perdida, turnos por batalha, ativações de Eco, Interrupções e combos por personagem.

## Tuning knobs

| Knob | Se aumentar | Se diminuir |
| --- | --- | --- |
| Compra por turno | Mão mais consistente, menos azar | Mais turno morto, deck fino domina |
| Limite de mão | Retenção e compra extra valem mais | Compra extra desperdiça mais |
| Bônus de combo | Sequência vira o jogo inteiro | Ordem das cartas perde importância |
| Força do Eco | Descartar vira plano principal | Mão ruim volta a ser só azar |
| Força da Interrupção | Inimigo vira boneco | Defender volta a ser a única resposta |
| Dano inimigo anunciado | Defesa e Interrupção ganham valor | Ignorar intenção vira estratégia |
