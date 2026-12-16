# ui-architect × mercado — estudo e curadoria (dez/2026)

Documento pessoal de decisão. Compara a `ui-architect` com o que referências do mercado publicam
em skills, regras e práticas de frontend para agentes, e decide o que entra na skill.

## Régua da curadoria

O autor é de backend e não tem repertório para arbitrar frontend. Então a régua não é "o que o
mercado usa", é:

1. **Protege longevidade**, não estética.
2. **Peso mínimo.** Cada item é uma regra de um parágrafo ou uma checagem com no máximo uma
   dependência de dev. Ferramenta pesada, binário externo ou telemetria fica de fora.
3. **Checagem mecânica vence regra em prosa.** Se dá para virar lint ou teste, vira — não depende
   do agente lembrar nem do autor saber revisar.
4. **Técnica consolidada vence lema.** SOLID, clean code, DRY, YAGNI com nome de origem; nada de
   "escreva menos" como valor em si.
5. **Fonte oficial ou convergência.** Norma do mantenedor (React) ou várias referências
   independentes dizendo o mesmo. Opinião de uma só fonte entra só se for barata.

## O que entra na skill

| # | Item | Peso | Por quê / fonte |
|---|---|---|---|
| 1 | **Fronteira entre features como lint.** Feature não importa feature; `shared` não importa feature; ciclos proibidos. Feito com o **oxlint nativo** (`no-restricted-imports` por pasta + `import/no-cycle`), que o template do Vite já traz — o `eslint-plugin-boundaries` exigiria trazer o ESLint inteiro. A fundação inclui um import proibido de propósito que **precisa falhar** (prova de que a regra morde) | 0 | Convergência de 4 fontes: Bulletproof React (`import/no-restricted-paths`), eslint-plugin-boundaries, Steiger (FSD), `setup-ts-deep-modules` do Matt Pocock (dependency-cruiser). Hoje a fronteira é só convenção — é o acoplamento que mais envelhece mal |
| 2 | **React Compiler ligado no scaffold**, com as regras de hooks nativas do oxlint (as regras específicas do compilador, do `eslint-plugin-react-hooks`, ficaram de fora: exigiriam o suporte a plugins JS do oxlint, ainda em alpha). Agente não escreve `useMemo`/`useCallback` por conta própria | 1 dev dep (plugin oficial) | Norma oficial: React Compiler 1.0 estável desde 07/10/2025 (react.dev). Tira uma classe inteira de decisão do agente |
| 3 | **axe nos testes de componente** (`axe-core` direto, num helper de 5 linhas — sem wrapper de terceiro): todo teste de tela roda a checagem. É o **piso**, não a conformidade — WCAG AA continua exigindo revisão manual dos fluxos críticos | 1 dev dep | Deque: axe pega ~57% dos problemas (estudo 2021) / 38% num app React de teste; Claude sozinho é inconsistente. Números do fornecedor, mas a checagem é barata |
| 4 | **Agente abre a tela ao fim de cada corte** via Playwright MCP: percorre os estados do spec e confere que renderizam. Claude in Chrome (`claude --chrome`) é opcional, para depuração ao vivo com o autor olhando | 0 no projeto | Playwright MCP lê a árvore de acessibilidade (determinístico, serve em CI depois); Claude in Chrome só funciona local com login claude.ai. Fontes: playwright.dev/mcp, code.claude.com/docs/en/chrome |
| 5 | **Dois vícios proibidos nos testes gerados**: (a) *tautológico* — valor esperado recalculado como o código calcula; esperado vem literal do spec; (b) *mock drift* — mock devolve o que a API nunca devolveria; mock tipado pelos tipos gerados da OpenAPI | 0 | Matt Pocock, skill `tdd`. Encaixa no modelo de geração paralela teste/código |
| 6 | **Desempenho na ordem certa**: primeiro não encadear queries que podem ser paralelas e carregar cada rota sob demanda (`lazy`); re-render só depois | 0 | Vercel `react-best-practices` (70 regras, waterfalls e bundle = CRITICAL, re-render = MEDIUM). Regras de servidor/RSC não se aplicam a SPA |
| 7 | **Estados de tela**: além de loading/vazio/erro, todo estado oferece caminho de recuperação, e o skeleton tem a forma exata do conteúdo final (sem salto de layout) | 0 | Vercel Web Interface Guidelines; Hallmark ("4 estados por região de dados") |
| 8 | **Bug de UI só se edita com reprodução vermelha antes** (teste RTL ou script Playwright) | 0 | Matt Pocock, `diagnosing-bugs` |
| 9 | **Higiene da stack**: shadcn migrou para o pacote unificado `radix-ui` (há `shadcn migrate radix`) e para o pacote `cn`; react-hook-form fica — complementa as actions do React 19 | 0 | ui.shadcn.com/docs/changelog; react-hook-form.com/integrations/react-19 |

## Adotado depois do teste — detector do Impeccable, só modo URL (16/12/2026)

Rodado em modo leitura no `web/` do fitness-agent-v2 (v4.13.16), backend e front em portas próprias
com cópia do banco:

| Modo | Resultado | Leitura |
|---|---|---|
| Arquivos `.tsx` | 0 achados no projeto; num componente ruim de propósito, pegou 3 de 7 problemas | Só busca de texto em TSX: card em card, título pulando nível, emoji como ícone e `transition: all` passaram. **Não usar** |
| Página renderizada (4 telas desktop + 2 celular) | 2 achados, ambos reais, nenhum falso positivo: selo "ORDINÁRIO" com contraste 2,5:1; notas do preparador com ~185 caracteres por linha no desktop | **Usar** |

Nenhum sinal de "UI com cara de IA" nas telas — a fase 3 travando os tokens fez o trabalho. Limites:
é linter de acabamento, não julgamento de design; só avalia os estados que os dados do momento
mostram. Entrou na verificação na tela com versão fixa, via `npx`, sem hook nem skill.

Achado colateral do mesmo teste: o Playwright MCP com perfil persistente (padrão) trava quando outra
sessão já abriu o navegador. Corrigido com `--isolated` na configuração do MCP, e a regra foi para o
arquivo de stack.

## Em observação (não entra agora)

- **Regressão visual por screenshot** (`toMatchScreenshot` do Vitest): só é confiável em ambiente
  padronizado. Reavaliar quando houver CI.
- **Storybook MCP** (10.3, abr/2026): exige Storybook rodando e não tem regressão visual. Pesado para
  o porte atual.

## Descartado, com motivo

| Item | Motivo |
|---|---|
| Ponytail | O lema ("dev sênior preguiçoso", "o melhor código é o que não foi escrito") contraria a régua 4. O que ela tem de aproveitável já existe com nome consolidado: reuso do design system (DRY — a stack já manda compor das primitivas shadcn) e YAGNI ("Não superdesenhe" já está na skill). Nada entra |
| Hallmark | Estética de landing page com tema sorteado; o roadmap admite suporte fraco a app. Só o modelo de gates em camadas inspira |
| frontend-design (Anthropic) | Quebra o visual genérico de sites; app de produto com design system próprio ganha pouco |
| APCA no lugar de WCAG 2 | APCA ainda não é norma; WCAG AA segue como alvo auditável |
| Feature-Sliced Design / Steiger | Metodologia inteira para o mesmo ganho que o item 1 entrega com uma regra |
| TanStack Router | Nenhuma evidência verificada de ganho sobre React Router em SPA Vite; trocar tem custo |
| shadcn MCP / registry próprio | Só compensa com vários projetos consumindo o mesmo design system |
| ECC (Everything Claude Code) | Megakit de 328 skills; nada de arquitetura que a skill não tenha |
| Anatomy | Ilustração didática, fora do escopo |

## Fora da ui-architect, mas vale registrar

- **gate-review / aceite cego**: "sem caso concreto, não é achado" (corta falso positivo); baseline de
  code smells de Fowler como juízo, não violação (Pocock `code-review`); segundo agente independente
  confirmando cada achado (Cloudflare `security-audit-skill`).
- **feature-loop**: cada fatia cabe numa janela de contexto nova; refactor largo de símbolo
  compartilhado vira expand-contract (Pocock `to-tickets`).

## Lacunas da pesquisa

- Nenhuma fonte mede se essas regras melhoram o código gerado por agente; quase tudo é prescrição de
  uma referência (exceção: React Compiler).
- Sem fonte verificada sobre práticas oficiais de TanStack Query e zod em 2026, nem sobre Kent C. Dodds.

## Fontes principais

- Vercel — `vercel-labs/agent-skills` (react-best-practices, web-design-guidelines); vercel.com/design/guidelines
- React — react.dev/blog/2025/10/07/react-compiler-1
- Bulletproof React — github.com/alan2207/bulletproof-react/blob/master/docs/project-structure.md
- eslint-plugin-boundaries — github.com/javierbrea/eslint-plugin-boundaries
- Playwright MCP — playwright.dev/mcp/introduction · Claude in Chrome — code.claude.com/docs/en/chrome · Chrome DevTools — developer.chrome.com/blog/chrome-devtools-agentic-era-2026
- Storybook MCP — storybook.js.org/docs/ai/mcp/overview · Vitest visual — vitest.dev/guide/browser/visual-regression-testing
- Deque — deque.com/get-predictable-results-using-claude-for-accessibility-testing/
- Matt Pocock — github.com/mattpocock/skills · Impeccable — github.com/pbakaus/impeccable · Hallmark — github.com/Nutlope/hallmark · Ponytail — github.com/DietrichGebert/ponytail · Cloudflare — github.com/cloudflare/security-audit-skill
