# Stack: Vite + React + TS + Tailwind + shadcn/ui

Convenções de **como o código frontend é construído** nesta stack. É o documento que os
agents de implementação (`ui-component-code-generator` / `ui-component-test-generator`)
consultam na fase 4 e que o orquestrador segue ao fazer scaffold. Reutilizável entre
projetos; o que é específico do projeto (tokens, telas) vive no `docs/ui/03-design-system.md`.

> **Versões:** não fixe versões aqui. No scaffold, instale as últimas estáveis e pine no
> `package.json`. Convenções de API de framework envelhecem — confirme detalhes da versão
> corrente na doc oficial (via context7) no momento do scaffold, não de memória.

## Stack e porquês

| Camada | Escolha | Porquê |
|---|---|---|
| Build/dev | **Vite** | HMR rápido, zero-config TS, SPA. Sem SSR (app de leitura autenticado/local). |
| UI | **React + TypeScript** (strict) | `tsconfig` com `strict: true`, sem `any` implícito. |
| Estilo | **Tailwind** | utilitários + tokens via CSS vars. |
| Componentes | **shadcn/ui** | primitivas copiadas pro repo (`components/ui/`), não dependência opaca. Tema por CSS vars. |
| Estado de servidor | **TanStack Query** | cache, revalidação, loading/error declarativos. É o coração de um app que é 90% leitura de API. |
| Formulários | **react-hook-form + zod** | validação tipada, schema = fonte da verdade do form. |
| Roteamento | **React Router** | rotas para drill-down (consolidado → ativo → lançamento). |
| Testes | **Vitest + React Testing Library** | mesmo motor do Vite; testa comportamento, não implementação. |
| Compilação | **React Compiler** | memoização automática no build. Norma oficial do React (1.0 estável desde out/2025): em código novo, `useMemo`/`useCallback`/`memo` à mão deixam de ser decisão do agente. |
| Lint | **oxlint** (o que o template do Vite traz) | regras de hooks e **fronteira entre features** nativas — sem ESLint e sem plugin extra. Ver "Fronteiras". |
| Acessibilidade em teste | **axe-core** (1 dev dep, Deque) | piso automático de acessibilidade dentro da suíte Vitest. Ver "Acessibilidade". |

Cada linha desta tabela paga o seu peso. Antes de acrescentar lib ou ferramenta, aplique a política
de dependência da skill (`SKILL.md`, regras transversais) — o estudo que fixou esta stack e o que
ficou de fora, com motivo, está em `docs/design/ui-architect-mercado-2026-12.md` no repo das skills.

## Estrutura de pastas — cortes verticais por feature

Organize por **feature/use-case**, não por tipo de arquivo. Cada feature é um corte vertical
que pode ser construído e testado isolado (alinhado ao "cortes verticais" da fase 4).

```
web/
  src/
    app/                 # shell: providers, router, layout, tema
      App.tsx
      router.tsx
      providers.tsx      # QueryClientProvider, etc.
    features/
      portfolio/         # uma feature por área de negócio
        api.ts           # hooks de query/mutation (usePortfolioSnapshot, ...)
        components/      # componentes da feature (ReguaGanho, PositionsTable, ...)
        PortfolioPage.tsx
      trades/
      asset-detail/
    components/
      ui/                # primitivas shadcn (geradas)
      shared/            # componentes transversais (StaleBadge, MoneyText, BenchmarkToggle)
    lib/
      api/
        client.ts        # fetch wrapper + base URL via env
        types.gen.ts     # tipos GERADOS da OpenAPI — não editar à mão
        errors.ts        # mapeia ErrorResponse.error → mensagem pt-BR
      format.ts          # dinheiro, percentual, datas (pt-BR)
      tokens.css         # CSS vars dos design tokens
    test/
      setup.ts
  package.json           # próprio — build independente do backend
  vite.config.ts
  .env.example           # VITE_API_BASE_URL=http://localhost:8080/api
```

## Fronteiras — verificadas pelo lint, não pela memória

A organização por feature só protege enquanto ninguém atravessa a fronteira; convenção escrita não
segura isso (é o acoplamento que mais envelhece mal, e o agente atravessa sem perceber). As regras:

- **Feature não importa outra feature.** O que duas features precisam vai para `components/shared/`
  ou `lib/`; quem compõe features é `app/` (rotas).
- **Camada compartilhada não importa feature nem `app/`** (`components/**`, `lib/**`).
- **Import entre pastas usa o alias `@/`**; relativo só para o mesmo diretório (`./`). `../` é
  proibido — é o que torna as regras acima verificáveis por padrão de caminho.
- **Sem ciclos** (`import/no-cycle`).

Implementação em `.oxlintrc.json`, com `no-restricted-imports` (`patterns`, sintaxe gitignore) em
`overrides` por pasta, mais `import/no-cycle`:

```jsonc
{
  "plugins": ["react", "typescript", "oxc", "import"],
  "rules": {
    "react/rules-of-hooks": "error",
    "import/no-cycle": "error",
    "no-restricted-imports": ["error", { "patterns": [{ "group": ["../*"], "message": "Use o alias @/." }] }]
  },
  "overrides": [
    { "files": ["src/components/**", "src/lib/**"],
      "rules": { "no-restricted-imports": ["error", { "patterns": [
        { "group": ["../*"], "message": "Use o alias @/." },
        { "group": ["@/features/*", "@/app/*"], "message": "Camada compartilhada não importa feature nem app." }
      ] }] } },
    // uma entrada por feature — criada junto com a pasta da feature
    { "files": ["src/features/treino/**"],
      "rules": { "no-restricted-imports": ["error", { "patterns": [
        { "group": ["../*"], "message": "Use o alias @/." },
        { "group": ["@/features/*", "!@/features/treino", "!@/features/treino/**", "@/app/*"],
          "message": "Feature não importa outra feature: mova o que é comum para components/shared ou lib." }
      ] }] } }
  ]
}
```

- Override **substitui** a regra para aqueles arquivos — por isso o padrão `../*` se repete em cada
  entrada. Confirme a sintaxe na doc do oxlint (context7) no scaffold.
- **Prova de que a regra morde:** na fundação e a cada feature nova, crie um import proibido de
  propósito, rode `npm run lint`, confirme que **falha**, apague. Regra de lint mal configurada passa
  em silêncio, e a fronteira volta a ser só convenção sem ninguém notar.

## Camada de dados — o contrato é o único acoplamento

- **Tipos gerados da OpenAPI.** Gere `lib/api/types.gen.ts` a partir do `openapi.yaml`
  (ex.: `openapi-typescript`). Nunca redigite DTO à mão — o contrato é a fonte. Script
  `npm run gen:api` regenera; rode quando a OpenAPI mudar.
- **Client HTTP fino** (`lib/api/client.ts`): wrapper sobre `fetch`, base URL de
  `import.meta.env.VITE_API_BASE_URL`, parse de `ErrorResponse` em erro tipado. Sem
  acoplamento a código do backend — só HTTP. Isso é o que mantém o `web/` extraível.
- **TanStack Query por uso:** cada use case vira um hook em `features/<x>/api.ts`
  (`usePortfolioSnapshot(benchmark)`, `useImportTrades()`, ...). Query keys incluem os
  parâmetros (`['portfolio', benchmark]`) pra cache correto na troca de benchmark.
- **Mutations invalidam o que afetam:** registrar/editar/ignorar trade → invalida
  `['portfolio']` e `['trades']` (o consolidado reflete na hora).

## Desempenho — na ordem do que mais custa

A ordem importa: o que pesa numa SPA é **espera em cascata** e **tamanho do bundle**, não re-render.
Re-render é o último item, e o React Compiler já cuida da maior parte.

1. **Sem cascata de requisições.** Queries independentes de uma tela disparam juntas (hooks lado a
   lado, ou `useQueries`); só encadeia (`enabled`) quando uma depende do **resultado** da outra.
   Componente pai que espera o dado para só então montar o filho que busca o dele é cascata escondida.
2. **Cada rota carrega sob demanda** (`lazy` do React Router por rota de página). A rota inicial não
   paga o código das outras.
3. **Re-render** só com medição em mão (React DevTools Profiler) — nunca preventivo.

Regras de servidor/RSC de guias como o `react-best-practices` da Vercel não se aplicam a esta SPA.

## Dinheiro e formatação (proveniência do contrato)

- **Dinheiro vem em centavos** (`MoneyDTO.amount: integer`). Nunca faça aritmética em float
  de reais; opere em centavos e formate só na borda. `R$ 37,85 = 3785`.
- `lib/format.ts`: `formatBRL(cents)` via `Intl.NumberFormat('pt-BR', {style:'currency'})`;
  `formatPct(ratio)`, `formatSignedBRL(cents)`.
- **`percentageDifference` é razão** (ex.: `0.0473`), não percentual pronto — **multiplique
  por 100 na exibição**. (O exemplo `4.73` na OpenAPI está enganoso; o `dto.go` serializa a
  razão crua. Sinalizado pra correção da OpenAPI.)
- **`absoluteDifference` inclui realizado** (`currentValue + realizados − equivalente`),
  conforme o código Go (ADR-011), apesar da descrição abreviada na OpenAPI.
- **Datas de calendário em UTC.** Campos de data (ex.: `tradedAt`) trafegam como `...T00:00:00Z`.
  Formate com `timeZone: 'UTC'` e fatie `slice(0,10)` para inputs `type="date"` — formatar no
  fuso local desloca o dia em fusos atrás de Greenwich (UTC-3 → dia anterior; bug UI-002).

## Tokens → Tailwind / shadcn

- Os design tokens (cores, raio, escala) saem da fase 3 e viram **CSS vars** em
  `lib/tokens.css` no `:root`.
- `tailwind.config` referencia as vars (`colors: { accent: 'var(--accent)' }`), e o tema do
  shadcn é fiado nas **mesmas** vars. Token é o contrato protótipo→produção (mesma régua do
  mockup vira o tema real).
- Light theme por default (sem dark a menos que o discovery peça).

## Componentes

- Componha a partir das primitivas shadcn (`components/ui/`). Não reescreva botão/input do zero.
- **Antes de criar, procure o que já existe** (DRY): primitiva shadcn, componente em
  `components/shared/`, elemento nativo que o design system já estiliza (`<Input type="date">` antes
  de um calendário próprio). Componente novo que duplica um existente diverge dele com o tempo.
- **Memoização é do compilador.** Não escreva `useMemo`/`useCallback`/`memo` por precaução; só com
  motivo que o compilador não cobre (identidade exigida por uma API externa, medição em mão) — e aí
  uma linha dizendo qual.
- shadcn/ui: o estilo atual usa o pacote unificado `radix-ui` (não os `@radix-ui/react-*` avulsos) e
  o `cn` do pacote `cn`. Projeto antigo migra com `shadcn migrate radix`; confirme no changelog do
  shadcn no scaffold.
- Um componente por arquivo, co-localizado na feature. Nome reflete o que o usuário vê
  (`StaleBadge`, `BenchmarkToggle`), não o mecanismo.
- Componentes de dado recebem dados já tipados (do hook), não fazem fetch dentro — separe
  "container" (usa o hook) de apresentação quando ajudar o teste.

## Estados: loading, vazio, erro — obrigatórios por tela

Toda tela que lê API trata os três, sem exceção (a UI nunca renderiza fingindo dado):

- **Loading:** skeleton, não spinner solto, em tabelas/cards densos. O skeleton tem **a forma do
  conteúdo final** (mesmas linhas, colunas e alturas): quando o dado chega, nada salta de lugar.
- **Vazio:** convite à ação ("Nenhuma trade ainda — importe do Investidor10"), não beco sem saída.
- **Todo estado tem saída.** Vazio e erro oferecem o próximo passo ou o caminho de recuperação
  (importar, atualizar, tentar de novo, voltar); tela sem ação possível é defeito, não estado.
- **Erro `503` (`quote_unavailable` / `factor_series_unavailable`):** estado específico que
  chama a ação de refresh ("Cotações desatualizadas — atualize pra ver o consolidado").
- **Dado desatualizado:** `benchmarkAsOf` vira indicador visível de defasagem (badge/carimbo),
  honesto sobre o atraso (IPCA pode estar semanas atrás). Nunca esconda a defasagem.

## Acessibilidade e motion

- WCAG AA: foco visível, navegação por teclado, labels em controles, contraste.
- **Piso automático: axe em todo teste de tela.** Helper único em `src/test/a11y.ts`, chamado em
  cada estado testado de página/container:
  ```ts
  import axe from 'axe-core'
  import { expect } from 'vitest'

  export async function expectNoA11yViolations(container: Element) {
    // jsdom não calcula cor renderizada: contraste é garantido nos pares de token da fase 3
    const { violations } = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } })
    expect(violations.map((v) => `${v.id}: ${v.help}`)).toEqual([])
  }
  ```
  É **piso, não conformidade**: a automação pega só parte dos problemas (38–57% nas medições da
  Deque). Teclado, ordem de foco e leitura dos fluxos críticos continuam sendo revisão — e o
  passeio pela tela (abaixo) cobre o teclado.
- Respeite `prefers-reduced-motion` — animações (count-up, desenho de barra) só com motion ligado.
- Tabela densa no desktop; no mobile, layout enxuto (consolidado primeiro, drill-down sob demanda).

## Erros da API → mensagem

`lib/api/errors.ts` mapeia cada `ErrorResponse.error` (snake_case) pra mensagem pt-BR na voz
da interface. Erro explica o que houve e como resolver; não pede desculpa, não fica vago.
Ex.: `quote_unavailable` → "Cotação indisponível. Atualize as cotações e tente de novo."

## Testes (guia para o test-generator)

- **Vitest + RTL.** Testa comportamento observável: o que o usuário vê e faz, não estado interno.
- Por feature: render com dados fake do hook (mock do client, não do `fetch` global quando der),
  asserta os três estados (loading/vazio/erro) + o caminho feliz.
- Formatação (centavos→R$, razão→%) tem teste unitário em `lib/format.ts` — é onde bug de
  dinheiro se esconde.
- Não testar shadcn/ui (é vendado/terceiro). Testar a composição e a lógica da feature.
- **Valor esperado vem do spec, nunca recalculado.** `expect(formatBRL(3785)).toBe('R$ 37,85')`, não
  ``toBe(`R$ ${(3785 / 100).toFixed(2)}`)``: refazer a conta do código no teste reproduz o mesmo erro
  e passa verde junto com ele.
- **Fixture tipada pelo contrato.** Dado de mock declara o tipo gerado da OpenAPI
  (`const snapshot = { ... } satisfies PortfolioSnapshotDTO`): mock que devolve o que o backend nunca
  devolveria quebra no `tsc`, não em produção.

## Verificação na tela — o agente olha o que construiu

Teste verde prova que o DOM bate com o spec, não que a tela funciona no navegador. Ao fim de cada
corte, com `npm run dev` no ar:

- **Playwright MCP é o padrão.** O agente navega até a tela, passa pelos estados que o spec declara
  (dados reais quando o backend estiver no ar), percorre os controles **por teclado** e lê o console.
  Ele enxerga a página pela árvore de acessibilidade — o que o agente não consegue alcançar por ali,
  um leitor de tela também não alcança. Achado vira correção no spec (protocolo da fase 4), não
  remendo direto. Configure o MCP com `--isolated` (perfil em memória): o perfil persistente padrão
  só aceita um navegador por vez, e duas sessões em paralelo travam uma à outra.
- **Linter de acabamento visual** nas telas que a fatia tocou, desktop e celular:
  ```bash
  npx impeccable@4.13.16 detect http://localhost:5173/<rota> ...
  npx impeccable@4.13.16 detect --viewport 390x844 http://localhost:5173/<rota> ...
  ```
  Determinístico, sem LLM, nada instalado no projeto. Pega contraste, linha longa demais,
  espaçamento apertado, hierarquia de título e os cacoetes conhecidos de UI gerada por IA. Só no
  **modo URL** — apontado para os arquivos `.tsx` ele só faz busca de texto e deixa passar a maior
  parte. Versão fixa de propósito: atualizar é decisão, não acidente. Não use o hook nem a skill do
  Impeccable (o hook roda fora da aprovação). Ele avalia só os estados que os dados do momento
  mostram, e não julga se a tela é boa — isso continua sendo revisão.
- **Claude in Chrome é opcional**, para depurar ao vivo com o autor olhando, no Chrome dele
  (`claude --chrome`; só local, com login claude.ai). Ligue só quando for usar — carregado o tempo
  todo, pesa no contexto.
- **Bug de UI:** antes de editar, reproduza com um teste RTL ou um roteiro no Playwright que
  **falhe**. Sem vermelho antes, não há como saber se a correção corrigiu.

## Separabilidade (monorepo → repo próprio)

O `web/` é autossuficiente: build/deps próprios, conversa com o backend só por HTTP via a
OpenAPI, base URL por env. Extrair pra repo separado depois = mover a pasta (preservando
histórico com `git filter-repo`/subtree) + CI próprio. Nenhum acoplamento de build-time.
