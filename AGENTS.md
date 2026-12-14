# Orientações do repositório

Estas orientações valem para qualquer pessoa ou agente trabalhando neste repositório.

## Processo

- Decidir junto antes de implementar. Proposta, explicação de ganho/custo/risco e recomendação vêm antes de código, arte ou mudança de regra.
- Só implementar depois do ok explícito do Isaac naquela rodada. Aprovação antiga não autoriza escopo novo.
- Pesquisa e brainstorm podem avançar sem implementação, desde que o resultado volte como proposta para decisão.
- Antes de declarar pronto: verificar de verdade. Teste rodado, número conferido, link interno conferido, remoto lido de volta e print olhado quando houver tela. Se algo não foi verificado, declarar a limitação.
- Sistema novo ou ajustado sai balanceado e provado em varredura/simulação quando o sistema permitir, sem esperar cobrança.

## Documentação

- README é documentação clássica sobre o projeto: descrição objetiva do que o projeto é, estado atual, funcionalidades, stack/dependências, estrutura, forma de leitura ou execução e próximos passos. Sem primeira pessoa de experiência individual do desenvolvedor e sem reportagem em terceira pessoa sobre o Isaac.
- Separar sempre **Aprovado**, **Proposta** e **Em aberto**. Hipótese escrita não vira fato.
- Um número tem um dono: a regra fina mora no documento do sistema; índice, roadmap e decisões apontam para lá sem duplicar valor.
- Decisão nova que conflita com texto antigo corrige o texto antigo na mesma rodada.
- Fórmula precisa de variáveis, faixas, exemplo conferido e modo de falha quando houver número relevante.
- Critério de aceitação deve ser testável. Evitar “funciona bem”, “fica divertido” ou “balanceado” sem métrica, simulação ou playtest nomeado.
- Não deixar marcador solto sem dono. Decisão em aberto precisa de nome, opções quando existirem e documento onde vai morar.

## Versionamento

- Documentação usa `docs vMAJOR.MINOR.PATCH`, separada da versão do jogo.
- Commit versionado traz a versão no início da mensagem e resumo caprichado do que mudou.
- Toda versão de docs atualiza README, CHANGELOG e versionamento na mesma rodada.
- Roadmap só anda com critério fechado ou parcial justificado. Não inflar porcentagem.

## Escopo

- Este repositório começa como documentação. Código só entra quando Isaac aprovar a rodada de implementação correspondente.
- Não publicar site, pacote ou build público sem aprovação específica.
- Não registrar segredo, token, caminho local sensível ou dado pessoal desnecessário nos documentos.
