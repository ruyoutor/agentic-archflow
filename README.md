# agentic-archflow

**Arquitetura em fluxo, conduzida por agentes.** Um conjunto de skills e agents para o
[Claude Code](https://docs.claude.com/en/docs/claude-code) que leva um sistema de software de uma
**história de negócio** (mini-mundo) até uma **v1 rodando** — e daí em diante, mantém a evolução
contínua em cortes verticais, no estilo de um fluxo ágil/kanban.

O fio condutor: **decisões de arquitetura (de software e sistêmica), engenharia, design e modelagem
com excelência, sem perda entre as camadas** — o domínio, a arquitetura, a UI e a evolução ficam
amarrados por artefatos versionáveis que são a fonte da verdade de cada fase.

## O que tem aqui

Três skills, cobrindo as duas fases do ciclo de vida de um sistema:

| Skill | Fase | O que faz |
|---|---|---|
| **`ddd-architect`** | Arranque (backend) + evolução | Do mini-mundo ao código: estratégico → tático → arquitetura → implementação (DDD, código + testes em paralelo via subagents). Em **modo evolução**, recebe um `CHG-NNN` e responde "o que precisa mudar?" e "quais trade-offs?" antes de construir a fatia cirurgicamente. Artefatos em `docs/ddd/`. |
| **`ui-architect`** | Arranque (frontend) + evolução | Do mini-mundo (+ contrato do backend) à UI: discovery → IA & fluxos → design system → implementação em cortes verticais. Em **modo evolução**, promove o mockup de UX da história a spec de componente e evolui a UI dentro da fatia. Artefatos em `docs/ui/`. |
| **`feature-loop`** | Regime permanente | Depois da v1, toda demanda emergente (feature, mudança, remoção, bug) vira uma fatia vertical em raias de board. **PO puro**: escreve a história (valor, critérios de aceite, mockup de UX) e aterrissa (aceite independente + commit) — **não desenvolve**; a construção é roteada pelo usuário às builders em modo evolução. Registro em `docs/changes/`. |

E os agents que as skills despacham em paralelo (em `agents/`):

- `ddd-domain-{code,test}-generator`, `ddd-app-{code,test}-generator` — camadas de domínio e aplicação
- `ui-component-{code,test}-generator` — componentes de UI
- `ux-mockup-designer` — mockup de UX product-side na fase de história (feature-loop), estruturado pra ser promovido a spec de componente pela `ui-architect`
- `feature-loop-acceptance-verifier` — aceite independente, read-only, cego ao build (separação de deveres "quem decide ≠ quem aprova")

## Princípios

- **Design-first.** Reflete sobre o domínio antes de escrever código. Cada fase produz um artefato markdown revisável.
- **Checkpoint é sagrado.** Cada fase pausa para revisão humana. O artefato editado vira a fonte da verdade da fase seguinte.
- **Artefatos são o contrato entre fases.** A fase N+1 nunca usa informação que não esteja escrita. Artefato vago? Conserta o artefato — não compensa depois.
- **Cortes verticais, não camadas horizontais.** Cada volta entrega uma mudança fim-a-fim, verde e commitada.
- **Não superdesenhe.** A complexidade é calibrada pelo mini-mundo, com tradeoffs explícitos.
- **Modelo vivo.** `docs/ddd`, `docs/ui` e `docs/changes` evoluem junto com o sistema — nunca ficam desatualizados. Quem constrói a fatia atualiza os artefatos, com histórico de revisões por `CHG`.
- **Separação de deveres pela estrutura, não pela promessa.** O PO (`feature-loop`) não desenvolve; quem constrói (builders, em sessão própria) não aprova (aceite por agent cego ao build); quem aprova não comita (gate humano). A análise de impacto é de quem constrói — com checkpoint humano antes do código.

## Como usar

### Instalação

As skills e agents vivem neste repo. Aponte o Claude Code para eles via symlink no seu diretório de configuração:

```bash
# Skills
ln -s "$(pwd)/skills"/* ~/.claude/skills/

# Agents (as fases de implementação os despacham em paralelo)
ln -s "$(pwd)/agents"/*.md ~/.claude/agents/
```

> Ajuste os caminhos conforme sua instalação. Os agents precisam estar em `~/.claude/agents/` — as skills param e pedem instalação se faltar algum obrigatório.

### Arrancar um projeto novo (do zero até a v1)

Veja o **[`KICKOFF.md`](./KICKOFF.md)** — o guia passo a passo, com a sequência recomendada
(backend → contrato → frontend), prompts prontos para copiar e colar, e a todo list.

Resumo do fluxo:

```
mini-mundo
  → ddd-architect:  estratégico → tático → arquitetura → código+testes  → docs/ddd/ + app + OpenAPI
  → ui-architect:   discovery → IA & fluxos → design system → implementação  → web/
```

### Evoluir um projeto existente (regime permanente)

Com a v1 de pé, o fluxo é um board com handoff manual — **você move o card entre as raias**:

```
demanda → feature-loop (PO):      história + aceite + mockup UX  →  CHG "pronta pra desenvolvimento"
(CHG-NNN)   você roteia ↴
          builder (modo evolução): análise de impacto (checkpoint humano) → construção → artefatos c/ changelog
            você volta ↴                                                                   (sem commit)
          feature-loop (aterrissagem): aceite independente + auditoria de sync + footprint + commit
```

1. **Refinar** (chat novo): "Tenho uma demanda nova no `<projeto>`. Vamos conduzir pela skill
   `feature-loop`, começando pela triagem. A demanda é: `<descreva>`."
2. **Rotear** (chat novo, quando `pronta para desenvolvimento`): "Vamos trabalhar a fatia
   `docs/changes/CHG-NNN-<slug>.md` pela skill `<builder>` em **modo evolução**. Comece pela análise
   de impacto e pare no checkpoint pra eu revisar."
3. **Aterrissar** (quando `construída`): "A fatia `CHG-NNN` está construída. Vamos aterrissar pela
   `feature-loop`."

Se a análise de impacto da builder revelar lacuna de produto, o card volta pro refinamento — é o
mecanismo funcionando, não falha.

O desenho completo do fluxo — uma sessão por raia, os três portões humanos e as regras de economia de
tokens — está no **[`FLUXO.md`](./FLUXO.md)**.

**Modo PO independente:** quando as ideias chegam mais rápido que o tempo, despeje-as no inbox do
`backlog.md` e mande a `feature-loop` **triar o inbox em lote** (refino assíncrono): ela refina tudo
com as decisões de produto como *recomendações pendentes de aprovação* (`aguardando revisão`), você
aprova em batch quando quiser, e puxa cards `pronta para desenvolvimento` conforme o tempo aparece.
Prompts no [`KICKOFF.md`](./KICKOFF.md), seção "Modo PO independente".

## Como estas skills evoluem (a colheita)

As skills não melhoram sozinhas: elas melhoram porque um projeto real esbarrou em algo. O caminho tem
**três hops**, e cada um tem dono declarado — o segundo e o terceiro são os que costumam falhar em
silêncio:

| Hop | Onde acontece | Dono | Artefato |
|---|---|---|---|
| **Destilar** — o que a fatia ensinou | no projeto, ao fechar cada fatia/corte | a builder (etapa terminal da E3 / fase 4) | `docs/<área>/05-convencoes-de-implementacao.md` |
| **Promover** — o que é genérico | no projeto, na mesma etapa | a builder | `docs/process/melhorias-de-processo.md` |
| **Colher** — o que vira skill | **aqui**, neste repo | você, quando quiser | as skills, os templates, os agents |

**Critério de fronteira entre destilar e promover:** *convenção que cita um arquivo do projeto **fica**
no projeto; convenção que cita uma **classe de defeito** sobe.* Sem o segundo hop, o projeto que serve
de campo de prova fica cada vez melhor e a skill congela na versão de antes dos bugs — o próximo
projeto começaria do template e reviveria defeito já pago, escrito, e a um diretório de distância.

**A regra que mantém o `melhorias-de-processo.md` útil: todo item cita evidência.** Um arquivo com
linha, um commit, um bug que aconteceu, uma decisão que teve de ser tomada do zero por falta de
doutrina. Item sem evidência é preferência disfarçada de melhoria. Item colhido vira
`status: canonizado` com a referência de onde foi aplicado — **não se apaga**: o histórico de por que
a skill é como é vale mais que a limpeza. Item que se prove errado vira `descartado`, **com o motivo**
(errar sobre processo é dado).

Para colher: abra este repo apontando o `melhorias-de-processo.md` do projeto e trabalhe por
**mecanismo**, não item a item — achados distintos costumam ser sintomas da mesma causa, e a correção
por mecanismo é mais curta e mais forte que 20 parágrafos avulsos.

## Estrutura do repo

```
skills/
  ddd-architect/     # backend design-first (DDD)
  ui-architect/      # frontend design-first
  feature-loop/      # evolução contínua em cortes verticais
agents/              # subagents despachados pelas fases de implementação
docs/design/         # notas de design das próprias skills
KICKOFF.md           # guia para arrancar um projeto novo
FLUXO.md             # como operar o regime permanente com qualidade e economia de tokens
```

## Stacks

- **Backend:** default Go, com override (java-spring, node-ts, etc.) via arquivo de stack.
- **Frontend:** default Vite + React + TS + Tailwind + shadcn/ui, com override (next-app-router, remix, sveltekit, etc.).

---

Idioma dos artefatos e da condução: **português brasileiro**.
