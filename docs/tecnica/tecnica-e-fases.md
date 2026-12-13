# Técnica e fases

## Rota aprovada

**Aprovado:** web primeiro, com TypeScript, PixiJS e Vite como rota da Fase 0 e da primeira construção. Empacotar depois é proposta de distribuição, não compromisso fechado de loja ou tecnologia.

**Regra de processo:** nenhuma fase nova de implementação começa sem decisão conjunta e ok explícito do Isaac na rodada.

## Estado da Fase 0

A Fase 0 é um protótipo de batalha isolada, sem arte final, entregue em HTML único/ZIP baixável. Ela prova turnos, energia fixa de protótipo, mão, descarte, reembaralhamento, intenção visível, afinidade híbrida, vitória, derrota e reinício.

Verificação registrada: 30/30 testes e build conferidos na entrega. Tela não verificada em navegador real pela equipe de construção. Isaac jogou em 2026-12-12, achou divertido e com boa proposta.

A Fase 0 não prova ainda: quatro cores, Infusão, Eco, Interrupção, energia variável, passivas desbloqueáveis, mapa da run, coleção, pacotes, economia, save ou arte HD-2D.

## Arquitetura de proposta

Manter a fronteira que funcionou na Fase 0:

```text
dados/         catálogo de personagens, cartas, inimigos e recompensas
nucleo/        motor puro, determinístico, RNG com seed e simulação
apresentacao/  tela, toque, animação e áudio a partir de eventos do núcleo
tests/         comportamento, replay, invariantes e fronteira arquitetural
scripts/       simulação headless e relatórios de balanceamento
```

Regras:

- Núcleo não importa biblioteca visual, DOM ou áudio.
- Mesma seed e mesmas ações produzem o mesmo resultado.
- Apresentação anima eventos; regra nunca espera animação.
- Dado de carta/personagem/inimigo é validado por esquema antes de entrar no motor.
- Save guarda versão e migra explicitamente; save antigo não quebra silenciosamente.

## Fases de proposta

### Fase 0 — Batalha isolada

Estado: jogável e aprovada como proposta divertida. Serve como base de motor e teste de turno.

### Fase 0.5 — Mecânicas novas em batalha isolada

Proposta: prototipar quatro cores, Infusão/Intensidade, Eco, Interrupção, energia máxima/recuperação e passivas em batalha controlada, antes de mapa e coleção. Só começa após decisão de escopo com Isaac.

### Fase 1 — Run curta

Proposta: mapa ramificado curto, recompensa de carta, descanso/evento/baú, mini-boss e fim de run. Poucos personagens e cartas, mas ciclo completo.

### Fase 2 — Meta e coleção

Proposta: desbloqueio de personagem/passiva, coleção, pacotes, moedas e upgrades permanentes com economia simulada.

### Fase 3 — Fatia visual e áudio

Proposta: uma batalha com cara aprovada, animação, som por verbo e leitura em celular pequeno antes de produzir conteúdo em massa.

### Fase 4 em diante — Conteúdo e distribuição

Proposta: mais atos, personagens, cartas, inimigos, eventos, modos e empacotamento. Escopo final depende de playtest, custo de arte e decisão de monetização.

## Testes e balanceamento

- Testes de motor para turno, energia, compra/descarte, Eco, Interrupção, combo e passiva.
- Replay determinístico por seed.
- Simulação com bots: aleatório, ganancioso, defensivo, combo e econômico.
- Métricas por personagem: vitória, turnos, vida perdida, energia média, pico de turno, combos, Ecos, Interrupções e passivas ativadas.
- Playtest humano para leitura, toque, diversão e compreensão de combo.

## Riscos

- Escopo de arte crescer antes da fatia visual aprovada.
- Combo virar tabela decorada.
- Economia de pacote virar caça-níquel sem caminho determinístico.
- Energia variável quebrar orçamento de carta herdado da Fase 0.
- Documentação antiga ser copiada como fato sem passar pelas decisões novas.

## Critérios de aceitação técnica

- Build e testes rodam do zero com comandos documentados quando código entrar no repositório.
- HTML jogável ou build equivalente é verificado antes de declarar entrega.
- Simulação roda sem tela e produz relatório comparável entre versões.
- Nenhum segredo, token ou caminho local sensível entra no repositório.
