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

As páginas de cada simulador nativo são geradas a partir dos próprios módulos (`controls`, `scenarios`, `scenDoc`, `help` e `reference`), para que a wiki não divirja do código. Para atualizar a documentação, altere o conteúdo do módulo, gere de novo e publique. Edições manuais diretas nas páginas geradas serão sobrescritas na próxima geração.


---

*Simulador desenvolvido pelo Prof. Dr. Laerte Peotta de Melo. Conteúdo elaborado com apoio de IA generativa, sob revisão do autor. Uso exclusivo para fins de ensino e pesquisa.*
