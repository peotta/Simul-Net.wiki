# Contribuindo

## Criar um simulador novo

1. Crie a pasta `src/sims/<id>/` em kebab-case com `engine.ts`, `protocol.ts`, `topology.ts` (opcional) e `content/` (controles, cenários, ajuda, abas, explicação e referência).
2. Registre o módulo em `src/sims/native.ts` e acrescente a entrada em `src/sims/registry.ts` (fonte única).
3. Siga o padrão visual e didático: abas Cenário, Captura, Mensagem, abas próprias, Experimento, Referência e Log; ajuda em cada campo; uma informação, um lugar.
4. Inclua o rodapé de crédito padrão e respeite a acessibilidade (imagens com `alt`, foco visível, contraste AA, `prefers-reduced-motion`).
5. Atualize as impressões digitais apenas quando a mudança de comportamento for intencional: `UPDATE_GOLDEN=1 npx vitest run tests/sim-core/golden.test.ts`.
6. Antes de entregar, rode `npm run typecheck` e `npm test`.

## Regras de texto

- Português do Brasil, tom acadêmico e impessoal.
- Sem travessão longo nem meia-risca (há teste automático).
- Conteúdo baseado nas RFCs; nunca inventar comandos, parâmetros ou saídas; explicitar as limitações do simulador.
- Cenários de ataque no nível defensivo (aviso, efeito e defesa), sem passo a passo ofensivo.

## Como esta wiki é gerada

As páginas dos simuladores nativos são geradas a partir dos próprios módulos (`controls`, `scenarios`, `scenDoc`, `help` e `reference`), e as dos legados, a partir da execução da página (campos, ajuda, cenários e aba Referência). Assim a wiki não diverge do código.

1. Altere o conteúdo do módulo ou da página legada.
2. Gere as páginas: `npm run wiki -- <pasta-de-saida>`.
3. Clone `Simul-Net.wiki.git`, copie os `.md` gerados, faça o commit e o push.

Edições manuais diretas nas páginas geradas são sobrescritas na próxima geração. As páginas `Home`, `arquitetura` (cópia de `docs/arquitetura.md`), `simuladores`, `contribuindo`, `_Sidebar` e `_Footer` também são geradas.

