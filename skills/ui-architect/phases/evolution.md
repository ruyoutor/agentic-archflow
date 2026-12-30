# Modo evolução — uma fatia de UI sobre o sistema existente (entrada: CHG-NNN)

Brownfield. A `feature-loop` (PO) escreveu uma história em `docs/changes/CHG-NNN-<slug>.md` —
possivelmente com um **mockup de UX** apensado (do agent `ux-mockup-designer`) — e o usuário roteou
o card pra cá. Este modo responde, com o design system e o código à mão, **o que precisa mudar na
interface para que o pedido funcione** e **quais trade-offs considerar** — e só então constrói,
cirurgicamente, dentro da fatia.

As fases greenfield (1–4) não rodam aqui; são o repertório. Contratos do modo:
- **Editar, não reescrever.** Componente/tela existente se edita; reescrita só quando edição não resolve — e dito explicitamente.
- **Escopo = a fatia.** Os componentes/telas que ela toca. Redesign fora da fatia é demanda nova, não carona.
- **Sem commit de entrega.** A entrega é o diff + artefatos evoluídos + relatório; quem aterrissa é a
  `feature-loop`. **Exceção nomeada:** o **commit de congelamento do spec**, antes do despacho dos
  agents (ver E2) — artefato de contrato, nunca código.
- **Suíte inteira + build, sempre.** A superfície testável existente é contrato — preservação é critério de aceite.

## E0 — Ler tudo antes de opinar

1. **A história:** o `CHG-NNN` completo — JTBD, contexto, critérios de aceite (incluindo preservação),
   ambiguidades **5b** (as perguntas que são suas) e **5c** (os fatos já apurados sobre o mundo
   externo — consuma prontos, não os re-investigue), e o **mockup de UX** (rotulado
   construível/aspiracional).
2. **O contrato de backend (gate duro — continua valendo, nas duas metades):** OpenAPI real (+
   ADRs/tático) para a **forma**, e o **código-fonte do backend** para a **semântica** de todo campo
   que esta fatia vai **interpretar** — unidade, granularidade, janela, causa, ramos de erro do
   handler (ver o passo 4 do protocolo de ativação, no `SKILL.md`). Inventário com as duas colunas +
   **não-capacidades**. Se a fatia é full-stack e o backend ainda não aterrissou o contrato novo,
   **pare** — o front nunca precede o contrato real.
   - **Contrato impreciso conserta-se no `openapi.yaml` ANTES do código.** Campo nullable que o
     contrato declara como sempre-presente é bug que a suíte não pega — os dois agents concordam com
     a imprecisão e ficam verdes juntos. Precisar o contrato transforma essa classe em erro de
     compilação na hora. Se o ajuste do contrato exceder o escopo da fatia, é demanda registrada, não
     contorno no front.
3. **O modelo vivo de UI:** `docs/ui/03-design-system.md` (tokens, catálogo, specs), `02-ia-flows.md`
   — e **`05-convencoes-de-implementacao.md`, leitura obrigatória**: são os padrões destilados das
   fatias anteriores, cada um resolvendo um bug concreto. Ignorá-los recria defeito já pago.
   - **O build-log não se lê inteiro.** Ele é a narrativa das fatias e só cresce; o que dele vale
     para a fatia seguinte é o que foi destilado no `05`. Liste as seções (`grep -n '^## '`) e leia
     só as das fatias que tocaram as mesmas telas/componentes desta, mais a última — é onde está a
     calibragem mais recente. Lição que só existe no build-log e falta no `05` é falha de
     destilação: destile no fechamento e registre o achado.
   - **Dos specs em `docs/ui/specs/`, só os das telas que a fatia toca** e os dos componentes que
     elas compõem — não o diretório inteiro.
4. **O código na vizinhança:** os componentes/telas/hooks que a fatia toca, e seus testes — inclusive
   os `data-testid`/copy/roles que testes existentes assertam (é superfície contratada).
5. **A stack:** `templates/stacks/<stack>.md` (default `vite-react-ts`).

## E1 — Análise de impacto & promoção do mockup

1. **Adjudicar o mockup contra o contrato.** Cada elemento do mockup rastreia a uma capacidade real?
   - **Construível** → segue pra promoção.
   - **Aspiracional** (excede o backend) → o excesso vira **demanda registrada** (backlog de
     `docs/ddd/` / novo CHG), nunca gambiarra nem renderização fingida. Diga explicitamente o que
     ficou de fora desta fatia.
2. **Promover o mockup a spec de componente** (`templates/component-spec.md.tmpl`): o mockup do
   `ux-mockup-designer` já traz estados, copy, proveniência e superfície testável **sugerida** — a
   promoção valida contra o contrato, decide reuso vs. componente novo, e **pina** props, hooks,
   `data-testid`/roles/copy. Spec novo em `docs/ui/specs/`, ou edição do spec existente quando a
   fatia altera componente que já tem um. Ao listar o que a suíte precisa provar, escreva **um defeito
   por linha**, e peça "nas duas variantes" só onde o código ramifica por variante: o agent de teste
   cumpre a lista inteira.
3. **O que precisa mudar** — escrito na seção 6 do CHG (parte de UI):
   - Telas/componentes: **novos** vs. **editados** (e o que a edição preserva — estados e superfície
     testável que continuam valendo).
   - Design system: reusa tokens/átomos? Estende o catálogo? Variação de componente existente ou
     componente novo (e por quê)?
   - Dados: hooks novos/alterados em `api.ts`, tipos da OpenAPI regenerados?
   - **O que NÃO muda** — proteção do critério de preservação.
4. **Trade-offs** — deliberação como sparring partner (opções, trade-offs, recomendação); resíduo no
   log de decisões do CHG. Ambiguidades 5b de UI todas endereçadas.
5. **Plano de build (seção 7):** calibragem (ver E2), ordem, footprint previsto.
6. **CHECKPOINT DURO — apresente e PARE.** Status → `em análise de impacto`, checkpoint `pendente`.
   "Segue" explícito → E2. Lacuna de **produto/UX** (história subespecificada, mockup inancorável) →
   anote no CHG, status → `em refinamento`, devolva o card à `feature-loop` e pare de vez.

## E2 — Construção cirúrgica (após o "segue"; status → `em construção`)

**Calibre o mecanismo pelo peso da fatia** — a calibragem mora aqui, não no PO:

| Peso | Caminho |
|---|---|
| Trivial (copy, estilo, ajuste de layout) | edite direto + rode a suíte. |
| Componente/tela **novo** | fluxo padrão da fase 4.1..N escopado: hooks em `api.ts` → stubs com `data-testid` do spec → **commit de congelamento** → `ui-component-code-generator` ∥ `ui-component-test-generator` (cegos, convergem pelo spec promovido). |
| **Bug** de UI | reprodução que **falha** antes de editar (teste RTL ou roteiro no Playwright MCP) — ela vira o teste de regressão da fatia; depois, o caminho da linha que couber. |
| Componente **existente alterado** | protocolo cirúrgico: atualize o **spec primeiro** (o que muda e o que fica na superfície testável) → **commit de congelamento** → despache os agents em modo edição (passe os arquivos existentes de código E teste, com a instrução de preservar o que o spec manteve) — ou edite direto se trivial. |

**O commit de congelamento** (`docs(ui): congela spec da fatia CHG-NNN`) entra **antes** do despacho e
inclui o spec + os stubs + o `api.ts` do corte. Ele faz três trabalhos de uma vez: carimba a versão
que os dois agents vão ler, coloca o contrato dentro do worktree do agent de teste, e faz
o par "spec congelado × correções expostas pela construção" ficar legível no histórico — o segundo
commit de spec mostra exatamente o que a construção ensinou. **Só artefato: nada de código de
produção nesse commit**, e a aterrissagem confere.

Registre a calibragem no build-log — é a lição da próxima fatia.

- **Integração com componentes existentes:** filho novo montado num pai já testado → atualize o
  `vi.mock` do teste do pai para o novo hook (tarefa do orquestrador, não dos agents — lição do dogfood 4.4).
- **O protocolo do contrato de convergência vale igual aqui** (`phases/04-implementation.md`): spec
  **congelado** no despacho com a versão registrada; achado posterior não edita o arquivo — vai para
  a reconciliação, ou reexecuta **os dois**; defeito achado por qualquer um (inclusive por você)
  conserta-se no **spec** e volta aos agents; build-log registra **quem achou** e a assimetria de
  duração. Em modo edição isso vale com mais força: os agents recebem arquivos **existentes**, então
  um spec desatualizado no meio do voo produz regressão em código já entregue.
- **Reconciliação:** `npm run build` + `npm run lint` + `vitest run` na suíte **completa**, e **leia o
  código entregue** — não aceite o relato de palavra. Depois, **verificação na tela** pelo Playwright
  MCP nos estados que a fatia tocou (seção do arquivo de stack). Teste antigo vermelho é sinal de preservação violada;
  teste vs. código do corte divergindo é spec ambíguo — conserte a **causa**, nunca afrouxe o teste.
  Mudar asserção de teste existente é decisão explícita, registrada.
- **Enxugar os testes novos — depois do verde, antes da E3.** Cada caso novo responde: *que defeito só
  ele pega?* Sem resposta, sai ou se junta a outro. Os cortes comuns:
  - a mesma regra provada em duas camadas: fica na que mostra o comportamento; na outra, só o que
    aquela não alcança;
  - tabela de entradas que caem no mesmo ramo do código: fica uma por ramo;
  - repetição "nas duas variantes" quando o código não ramifica por variante naquele ponto;
  - reprodução do bug igual a um caso novo: fica um dos dois.

  Na dúvida, prove: plante o defeito numa **cópia descartável**, nunca na árvore, e veja quem falha. Se
  só um caso o pega, ele fica. **Não** saem: a prova de cada critério de aceite, valor de fronteira e
  teste que já existia antes da fatia (esse só muda por decisão registrada). O build-log registra os
  casos antes e depois do corte e as linhas de teste e de produção adicionadas. A proporção é sinal
  para olhar de novo, não meta.
- **Proveniência:** cada elemento novo rastreia a um campo do contrato; nada renderiza sem fonte.

## E3 — Evoluir os artefatos + relatório de entrega

1. **Editar** (não regenerar): `docs/ui/03-design-system.md` (catálogo + tokens se tocados), specs em
   `docs/ui/specs/`, e `02-ia-flows.md` se a navegação mudou.
2. **Histórico de revisões:** entrada `{{data}} · CHG-NNN · o que mudou · por quê` em cada artefato
   tocado (crie a seção no rodapé se não existir).
3. **Build-log:** seção da fatia (modo evolução), com calibragem, proveniência, resultados.
4. **Destilar — etapa terminal, não opcional.** Antes do relatório, escreva no artefato de convenções
   do projeto (`docs/ui/05-convencoes-de-implementacao.md`; crie se não existir) o que esta fatia
   ensinou: **o que virou convenção, o que nasceu de bug, o que divergiu entre os agents paralelos**.
   Duas propriedades obrigatórias:
   - cada convenção registra **o problema concreto que resolveu** (com `arquivo:linha` ou o commit) —
     preferência sem caso concreto não é convenção, é gosto;
   - o artefato é **entrada obrigatória** do E0 da próxima fatia, não leitura opcional.

   > **Por que isto é passo do fluxo e não bom senso:** o conhecimento mais caro que a fatia produz é
   > o que nasceu de bug, e ele vive no contexto da sessão e nos commits — **lugares que não
   > sobrevivem à troca de chat**. Cada fatia roda num chat próprio, então o vazamento é estrutural.
   > A existência do artefato **não** gera a etapa: já aconteceu de o arquivo existir, ser lido como
   > entrada, e a fatia fechar sem destilar nada — a lição mais cara só entrou porque o usuário pediu,
   > depois do commit.

5. **Promover — o que é genérico sobe.** Distinto da destilação: pergunte, de cada convenção nova, se
   ela vale **para qualquer projeto** ou só para este. Critério de fronteira: *convenção que cita um
   arquivo do projeto fica; convenção que cita uma **classe de defeito** sobe.* O que sobe vai para
   `docs/process/melhorias-de-processo.md` (crie se não existir) **com evidência** — arquivo, commit
   ou bug concreto —, para ser colhido depois no repo das skills.
   Sem esta etapa o projeto fica cada vez melhor e a skill congela na versão de antes dos bugs: o
   próximo projeto começa do template e revive defeito já pago, escrito e a um diretório de distância.

6. **Rotear achados que exigem trabalho futuro.** Achado que a fatia decidiu **não** consertar vai
   para o inbox (`docs/changes/`) como demanda — **inclusive quando é de front, e inclusive quando a
   fatia o consertou numa tela e não nas outras**. O build-log registra a **decisão**; ele nunca
   substitui o item de inbox, porque **ninguém tria pelo build-log** — ele é narrativa da fatia.
   *Gatilho barato:* toda vez que você escrever "pendência", "divergência declarada", "backport" ou
   "não tocado nesta fatia", isso é um item de inbox esperando ser escrito.

7. **Relatório de entrega:** diff resumido, footprint real vs. previsto, suíte + build, screenshot ao
   vivo quando o backend estiver no ar. Status do CHG → `construída`.
8. **PARE. Sem commit de entrega.** Aterrissagem é da `feature-loop`.

## Regras

- Mockup é intenção; o spec promovido é o contrato. Não construa direto do mockup sem promover.
- Aspiracional nunca vira gambiarra — excesso é demanda registrada, dito com todas as letras.
- Superfície testável existente (testids/copy/roles assertados) só muda com decisão registrada.
- Escopo é a fatia. Redesign do vizinho vira demanda, não carona.
- Artefato dessincronizado no fim da E3 é entrega incompleta — a aterrissagem devolve.
