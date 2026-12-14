# Versionamento

Versão atual da documentação: **docs v1.0.2** (2026-12-14)
Versão atual do jogo: **Fase 0 — protótipo de batalha jogável, sem release**

## Duas versões separadas

- **Documentação — `docs vX.Y.Z`:** o que está decidido, proposto e registrado nos markdowns.
- **Jogo — `jogo vX.Y.Z-estágio`:** o que já existe como build jogável, com estágio `alpha`, `beta` ou `release` quando houver release.

Decisão no papel não sobe versão do jogo. Protótipo jogável não transforma proposta em cânone.

## Documentação — SemVer

Formato `docs vMAJOR.MINOR.PATCH`:

- **MAJOR:** muda conceito, ciclo principal ou regra que quebra decisões anteriores.
- **MINOR:** decisão ou marco fechado, sistema novo, personagem aprovado ou seção relevante.
- **PATCH:** correção, clarificação ou ajuste de texto sem mudar decisão.

Exemplos: `docs v1.0.0` → `docs v1.1.0` → `docs v1.1.1` → `docs v2.0.0`.

## Jogo — estágios

- **Fase 0:** protótipo de batalha isolada, feio de propósito, para provar turno e decisão.
- **Alpha:** sistemas principais jogáveis em recorte fechado, ainda sem conteúdo completo.
- **Beta:** jogo jogável de ponta a ponta em teste, com balanceamento e leitura em ajuste.
- **Release:** primeira versão pública aprovada por Isaac.

A versão do jogo só avança com build verificada. HTML/ZIP, teste, simulação e limitação conhecida entram no relatório da entrega.

## Commit versionado

Mensagem começa com a versão da documentação e traz resumo caprichado:

```text
docs v1.0.0: fundação da documentação do Deck Game

- Estrutura no molde do Jurtl3...
- Decisões aprovadas...
- Propostas e decisões em aberto separadas...
```

Toda versão de docs atualiza README, CHANGELOG e este arquivo na mesma rodada. Roadmap só muda com critério fechado ou parcial justificado.

## Histórico

| Versão da documentação | Data | O que fechou |
| --- | --- | --- |
| docs v1.0.2 | 2026-12-14 | README reescrito como documentação clássica de projeto e regra de README atualizada nas orientações do repositório. Correção de texto/processo, sem mudança de decisão ou roadmap. |
| docs v1.0.1 | 2026-12-12 | README reescrito em voz de desenvolvedor e regra de voz registrada nas orientações do repositório. Correção de texto/processo, sem mudança de decisão ou roadmap. |
| docs v1.0.0 | 2026-12-12 | Primeira documentação versionada no repositório `d3ck-g4me`, substituindo o README mínimo inicial do GitHub. Estrutura no molde do Jurtl3 com README, contexto, índice, orientações, visão/pilares, combate, cores/combos, energia/passivas, personagens, cartas/deck, run/meta/progressão, identidade visual, técnica/fases, roadmap honesto, decisões em aberto, balanceamento, versionamento e changelog. Consolida conceito original, C2–C5, estado real da Fase 0, regra de decidir antes de implementar, três mecânicas centrais, quatro cores, cor/tipo/família, combos em camadas, energia máxima/recuperação e duas passivas desbloqueáveis uma de cada vez. Tema musical nas mecânicas rejeitado; nomes, tema visual detalhado, catálogo, economia e números finos seguem proposta ou em aberto. Roadmap documental inicial em 66% (19/29), sem confundir com jogo pronto. |
