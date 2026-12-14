# Changelog

Todas as mudanças relevantes da documentação do Deck Game são registradas aqui, desde o primeiro commit versionado.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e a versão da documentação segue [SemVer](docs/producao/versionamento.md), separada da versão do jogo.

## [docs v1.0.2] - 2026-12-14

### Alterado

- README reescrito como documentação clássica de projeto, com descrição objetiva, estado atual, funcionalidades, stack/dependências, estrutura do repositório, forma de leitura, versionamento e próximos passos.
- Regra de README atualizada nas orientações do repositório: sem primeira pessoa de experiência individual do desenvolvedor e sem reportagem em terceira pessoa.

### Notas

- Correção de texto e processo, sem mudança de decisão, sistema ou roadmap.

## [docs v1.0.1] - 2026-12-12

### Alterado

- README reescrito em voz de desenvolvedor explicando o próprio projeto, sem reportagem em terceira pessoa e sem cara de relatório interno.
- Regra de voz do README registrada nas orientações do repositório.

### Notas

- Correção de texto e processo, sem mudança de decisão, sistema ou roadmap.

## [docs v1.0.0] - 2026-12-12

### Adicionado

- Estrutura inicial de documentação no molde de organização do Jurtl3: README, contexto, índice, orientações do repositório, visão/pilares, sistemas, personagens, cartas/deck, run/meta/progressão, identidade visual, técnica/fases, roadmap, decisões em aberto, balanceamento e versionamento.
- Registro do conceito-base dado por Isaac: RPG de cartas HD-2D para celular horizontal, personagens e cartas colecionáveis com raridade e pacotes, tipos/afinidades gerando builds, run em mapa ramificado, moedas e upgrades permanentes fora das runs, identidade visual própria sem cara de IA genérica.
- Registro das decisões aprovadas C2–C5: batalha por turnos, um personagem por run, compatibilidade híbrida de tipos e web primeiro.
- Registro do estado real da Fase 0: protótipo de batalha jogável em HTML único/ZIP, 30/30 testes e build verificados na entrega, tela não verificada em navegador real pela equipe de construção; Isaac jogou, achou divertido e com boa proposta.
- Regra de trabalho registrada: decidir junto antes de implementar; só implementar depois do ok explícito do Isaac na rodada.
- Três mecânicas centrais aprovadas: sequência importa (Ressonância/Infusão), Eco/descarte ativo e Interrupção da intenção inimiga.
- Sistema de quatro cores aprovado: Vermelho/Fúria, Azul/Mana, Verde/Adaptação e Amarelo/Luz.
- Separação aprovada entre cor (natureza do poder), tipo (execução) e família (arma/classe).
- Combos em camadas: cor, elemento/estado e pares nomeados raros, incluindo combinações da mesma cor e sem gerar carta nova necessariamente.
- Modelo de energia aprovado: energia máxima e recuperação por turno diferentes por personagem, com cartas custando energia e guardar/gastar como decisão.
- Passivas aprovadas em estrutura: dois slots por personagem, uma passiva forte e uma menor; personagens e passivas começam bloqueados e desbloqueiam jogando, uma passiva de cada vez.

### Alterado

- A hipótese anterior de mecânicas com tema musical foi substituída por identidade de RPG clássico de cartas. Breakcore fica apenas como referência antiga de apresentação/áudio do conceito, sem virar tema das mecânicas nem fato aprovado novo.
- Nomes de personagens, tema visual detalhado, catálogo de cartas, economia, telas e números finos da documentação anterior foram rebaixados explicitamente para proposta ou decisão em aberto quando não houve aprovação do Isaac.

### Notas

- Este é o primeiro commit versionado da documentação. O repositório já tinha um commit inicial do GitHub com README mínimo; este commit substitui esse README pelo documento principal do projeto e adiciona o restante da documentação.
- Código do protótipo não entra neste commit: o pedido desta rodada é documentação.
