# Fase 4 — Implementação

Orquestra a construção do frontend em **cortes verticais por use case**, despachando
`ui-component-code-generator` e `ui-component-test-generator` **em paralelo** por corte. Lê:
specs da fase 3, contrato de backend (OpenAPI), arquivo de stack. Produz código +
`docs/ui/04-build-log.md`.

**Gate:** os dois agents devem estar instalados em `~/.claude/agents/`. Se faltar, PARE — mas
**diagnostique antes de prescrever**: arquivo ausente ≠ tipo não registrado na sessão (protocolo no
`SKILL.md`, seção Agents). O mesmo vale pra agent que morre no meio: **olhe o disco antes de
reexecutar**.

## 4.0 — Fundação (uma vez)
- Scaffold da stack (`templates/stacks/<stack>.md`): Vite+React+TS, Tailwind, shadcn/ui, libs
  (TanStack Query, React Router, react-hook-form, zod).
- Gerar tipos da OpenAPI (`src/lib/api/types.gen.ts`) + script `gen:api`.
- Tokens da fase 3 → `tailwind.config`/CSS vars + tema shadcn (ponte token→produção).
- App shell: providers (QueryClient), router, base URL por env (+ proxy de dev pro backend).
- Camada base: `lib/api/client.ts` (verbos + `ApiError`), `lib/format.ts`, `lib/api/errors.ts`.
- Setup de testes: Vitest + RTL + jsdom (`src/test/setup.ts`) + helper de axe (`src/test/a11y.ts`).
- React Compiler ligado no plugin React do Vite (siga o guia de instalação do react.dev para a versão
  corrente — via context7, não de memória).
- Lint com as fronteiras (seção "Fronteiras" do arquivo de stack): `.oxlintrc.json` com as regras por
  camada + **prova de que morde** (import proibido de propósito → `npm run lint` falha → apaga).
- Rotas de página com `lazy`.
- Verificar: `npm run build` e `npm run lint` verdes.

## 4.1..N — Cortes verticais (um por use case/tela)
Por corte, o orquestrador prepara o **contrato** e despacha os dois agents:

1. **Contrato de dados:** escreva os hooks em `features/<x>/api.ts` (query/mutation) a partir
   dos tipos da OpenAPI. Signatures fixas — é o que os dois agents consomem. Feature nova ganha
   também a sua entrada de fronteira no `.oxlintrc.json`, com a prova de que morde.
2. **Stubs de componente:** crie os `.tsx` com a **props interface** + um esqueleto que já
   posiciona os `data-testid` declarados no spec (lógica como TODO). Isso ancora a superfície
   testável: o code-gen preenche sem mover os testids; o test-gen asserta os mesmos.
3. **Congele o contrato:** commit `docs(ui): congela spec do corte <N>` com spec + stubs + `api.ts`.
   **Antes** do despacho, e **só artefato** — nenhum código de produção aqui. É o que carimba a versão
   que os dois vão ler e o que coloca o contrato dentro do worktree do agent de teste.
4. **Despache EM PARALELO** (uma única mensagem, dois agents — senão não há ganho de tempo),
   **nomeando os parâmetros na chamada da tool `Agent`** (instrução em prosa que depende de parâmetro
   é decoração — sem o parâmetro, o default silencioso vale):
   - `ui-component-code-generator` — `model: "sonnet"`: specs + stack + `types.gen.ts` + `api.ts` + stubs a preencher.
   - `ui-component-test-generator` — `model: "sonnet"`, **`isolation: "worktree"`**: specs + stack +
     `types.gen.ts` + `api.ts` + caminhos dos `*.test.tsx`.
   Eles não se veem; convergem pelo spec (superfície testável) + signatures dos hooks.

   > **Por que o worktree no agent de teste, e não nos dois.** A cegueira dele é a única garantia que
   > o arranjo dá, e ela é assimétrica: escrever teste exaustivo custa 2–3× implementar, então o agent
   > de teste quase sempre é o lento — e passa metade da janela sozinho num worktree onde a
   > implementação pronta está a um `Read` de distância. Proibir em prosa não segurou (vazou em três
   > ondas seguidas); `isolation: "worktree"` impõe pelo ambiente. **Custo declarado:** os `*.test.tsx`
   > nascem no worktree e o orquestrador os recolhe na reconciliação. **Pré-condição:** o commit de
   > congelamento do passo 3 — worktree é criado do git, e o que estiver untracked simplesmente não
   > existe lá (um agent trabalhando contra uma árvore sem o contrato produz trabalho plausível e
   > inútil, sem erro nenhum).
5. **Reconciliação:** recolha os `*.test.tsx` do worktree do agent de teste; rode `npm run build`,
   `npm run lint` e `vitest run` (**suíte completa**, não só os arquivos do corte) — e **leia o código entregue**; não
   aceite o relato de palavra. Teste vermelho por
   selector/copy que não bate é **sinal**, não ruído: ou o code-gen não honrou o spec, ou o spec
   estava ambíguo. Conserte a **causa** (pelo spec — ver o protocolo), nunca
   afrouxe o teste pra passar. Esse sinal é o valor do approach (a) — verificação real, não tautologia.
   - **Integração com componentes existentes:** se o corte monta um componente novo dentro de um
     pai já testado, atualize o `vi.mock` do teste do pai para cobrir o novo hook que o filho usa
     (senão o teste do pai quebra com "No X export defined on the mock"). É tarefa do orquestrador,
     não dos agents (lição do dogfood 4.4).
6. **Checkpoint por corte:** build + lint + testes verdes + **verificação na tela** pelo Playwright
   MCP (seção do arquivo de stack): estados do spec, teclado, console, e o linter de acabamento
   visual nas rotas do corte. Registre no `04-build-log.md`
   com proveniência (cada elemento → campo do contrato) e o que a verificação na tela encontrou.

## Protocolo do contrato de convergência (vale em 4.1..N e no modo evolução)

O arranjo de dois agents cegos só entrega valor enquanto **o contrato é um só e a cegueira é real**.
As quatro regras abaixo protegem exatamente isso.

**1. O spec congela no despacho — e o carimbo é um commit.** O commit de congelamento (`docs(ui):
congela spec…`, só artefato) vem antes do despacho, e o hash é o registro de **qual versão cada agent
leu**, no build-log. O spec não muda entre o despacho do primeiro agent e a entrega do segundo.

**2. Achou algo depois de despachar? Não edite o arquivo.** Anote e aplique na reconciliação, quando
os dois já entregaram e a correção pode ir para os dois. Se a descoberta **invalida** o trabalho em
andamento, a regra é **tudo ou nada**: reexecute os dois a partir da versão nova — nunca deixe um
deles no contrato velho.

> **Por que isto é caro se falhar:** com o spec editado no meio do voo, os dois agents não divergem
> por ambiguidade — cada um está **perfeitamente correto** em relação ao texto que leu. E o sintoma é
> **indistinguível** de spec ambíguo (testes vermelhos, os dois lados defensáveis), com a agravante
> de que a doutrina manda procurar a ambiguidade — que não existe. Você vai "consertar" um spec que
> já está certo. O único sinal que separa os dois casos é o carimbo de tempo da edição, e nada manda
> olhar para ele a não ser esta regra.

**3. Defeito achado em qualquer ponto da onda conserta-se no SPEC, e a aplicação volta aos agents** —
inclusive quando quem achou foi o **orquestrador**. Editar código e teste na mão reintroduz
precisamente a correlação que os dois agents cegos existem para quebrar: código e teste passam a vir
da mesma cabeça, com o mesmo ponto cego. Nota operacional que torna isso barato: os agents da onda
**continuam retomáveis com o contexto intacto** (`SendMessage`) — reaplicar cada lado custa segundos,
não um despacho novo.

**4. Registre quem achou cada divergência, e meça a assimetria de duração.** Se quem achou foi o
orquestrador, os testes daquela onda valem proporcionalmente **menos** como evidência independente —
diga isso no build-log em vez de deixar o número de testes falar sozinho. E vigie a duração: escrever
teste exaustivo custa mais que implementar (2–3× é o normal), então **a janela em que o agent lento
roda sozinho é acesso livre ao gabarito**. Nessa janela, *"o agent de teste relatou verde"* é **sinal
de vazamento, não de sucesso** — o verde é da reconciliação, que é do orquestrador.

## 4.Z — Smoke
Suíte completa (`vitest run`) + build + lint + verificação na tela (Playwright MCP) da app inteira
contra o backend.

## Fechamento de corte — destilar, promover, rotear (não opcional)

O conhecimento mais caro de um corte é **o que nasceu de bug**, e ele vive no contexto da sessão e
nos commits — lugares que **não sobrevivem à troca de chat**. Como cada corte roda num chat próprio,
o vazamento é estrutural, não acidental. Três etapas distintas:

1. **Destilar** → `docs/ui/05-convencoes-de-implementacao.md` (crie se não existir): o que virou
   convenção, o que nasceu de bug, o que divergiu entre os agents. Cada item registra **o problema
   concreto que resolveu** — sem caso concreto é preferência, não convenção. O arquivo é **entrada
   obrigatória** do corte seguinte.
2. **Promover** → `docs/process/melhorias-de-processo.md`: o que é **genérico** sobe, com evidência.
   Critério de fronteira: *convenção que cita um arquivo do projeto fica; convenção que cita uma
   classe de defeito sobe.* É o que impede a skill de congelar na versão de antes dos bugs enquanto o
   projeto melhora.
3. **Rotear** → achado que exige trabalho futuro vira **item de inbox** (`docs/changes/`), não linha
   de build-log: **ninguém tria pelo build-log**. Vale inclusive para defeito de front, e inclusive
   quando o corte consertou numa tela e não nas outras. Gatilho: escreveu "pendência", "backport",
   "não tocado neste corte"? É item de inbox.

**Medição registrada declara validade.** Número de smoke/probe que entra em qualquer artefato vai no
formato *valor · como foi medido · o que invalida usar isto como proxy*. Sem a ressalva, todo número
medido é uma armadilha esperando o próximo leitor — que costuma ser um agent sem o contexto de quando
a medição foi feita.

## Regras
- Cada elemento de tela rastreia a um campo do contrato (proveniência no build-log).
- Mockup aspiracional que excede o backend → demanda registrada (`docs/ddd/` backlog), não gambiarra.
- Submissão/mutação real contra dados do usuário só com ordem explícita.
- Não silencie divergência teste×código fechando o teste — investigue a causa.
