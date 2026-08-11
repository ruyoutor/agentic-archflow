# Fase 3 — Arquitetura

**Entrada:** `docs/ddd/01-strategic.md`, `docs/ddd/02-tactical.md`
**Saída:** `docs/ddd/03-architecture.md` (formato ADR) baseado em `templates/03-architecture-adr.md.tmpl`

## Método

Decisões arquiteturais decorrem dos artefatos estratégico e tático. **Não proponha padrões que o mini-mundo não justifica.**

### 1. Avaliar complexidade

Pontue o sistema nestes eixos (low / medium / high):

- **Nº de bounded contexts** (1 = monolito, 5+ = distribuição séria)
- **Consistência inter-contextos** (eventual ok? forte necessária?)
- **Throughput / escala**
- **Tamanho e estrutura do time** (Conway's law)
- **Maturidade operacional** (o time roda sistemas async hoje?)
- **Pressão temporal** (entrega em 2 semanas ou 6 meses?)

Os scores vão para o ADR. Eles justificam as decisões.

### 2. Decidir topologia de deployment

Árvore de decisão:

- **Um único bounded context, baixa complexidade** → monolito modular, um deployable
- **Múltiplos contextos, baixa maturidade ops** → monolito modular com fronteiras de pacote internas (prepara extração futura, não extrai agora)
- **Múltiplos contextos, alta maturidade ops, alto throughput** → serviços por contexto

**Default monolito primeiro.** Distribuição custa. Pague quando justificado.

### 3. Decidir comunicação inter-contextos

Para cada edge do mapa de contextos:

- **API síncrona (REST/gRPC)** — quando o downstream precisa de resposta síncrona (e.g., checkout precisa verificar estoque agora)
- **Eventos assíncronos** — quando o downstream reage a mudanças mas não bloqueia (e.g., notificação ao criar pedido)
- **Ambos** — comum: chamada síncrona para necessidade imediata + eventos para os outros consumidores

Documente a escolha por edge.

### 4. Decidir estratégias de consistência

Para cada operação cross-aggregate ou cross-context:

- **Transação local** — se fica num único agregado, default
- **Outbox pattern** — quando emite eventos que precisam refletir uma mudança de estado atomicamente (quase sempre, em async)
- **Saga / process manager** — para workflows multi-passo de longa duração com compensação
- **2PC / transações distribuídas** — quase nunca. Justifique muito bem.

### 5. Decidir padrões de leitura

- **CRUD direto a partir do agregado** — default
- **CQRS com projeções** — quando o shape de leitura diverge muito do modelo de escrita, ou escala de leitura > escala de escrita
- **Event sourcing** — só quando auditoria / queries temporais / replay são requisitos de primeira classe. Pesa operacionalmente.

### 6. Planejar evolução

Escreva:

- Qual a versão **mais simples** que entrega valor (v1)?
- Quais sinais justificariam o **próximo passo** (extrair contexto, adicionar CQRS, adotar event sourcing)?
- O que está deliberadamente **fora de escopo** para v1?

Essa seção mantém o ADR honesto sobre o agora vs o depois.

### 7. Declarar as premissas externas de cada decisão (com data)

ADR que depende de realidade externa — API de terceiro, parâmetro suportado, preço, limite de
serviço, versão de runtime, condição de disponibilidade — **apodrece sem emitir sinal**. Nenhum teste
quebra, nenhum build falha, e o ADR segue parecendo válido enquanto orienta na direção errada. ADR
obsoleto é pior que ADR ausente: o ausente você sabe que não tem.

Para cada decisão que dependa do mundo externo, registre a premissa **com data de verificação**:

> "O provedor aceita o parâmetro `temperature` — verificado em 2026-07-16."

Duas consequências operacionais:
- **Premissa externa sem data é premissa que ninguém sabe se ainda vale.** É o sanity check barato:
  varra o ADR procurando afirmação sobre o mundo lá fora que não tenha carimbo.
- **A revalidação tem gatilho, não calendário:** toda fatia que toca a integração revalida as
  premissas dos ADRs adjacentes (fase E1 do modo evolução). Revisão periódica ninguém roda.

### 8. Decidir dependências externas (quando a decisão aparecer)

Sem doutrina, essa decisão se re-litiga inteira a cada vez — e costuma ser decidida contra um zero
imaginário. A política:

1. **Estabeleça o menu real.** Meça o que a opção "sem lib" custa **de fato**. É o erro mais comum:
   descobrir que hand-roll ainda arrasta 2 módulos e 12 dependências indiretas muda a comparação —
   "sem dependência" muitas vezes nem está no menu.
2. **Aceite quando** a lib encapsula complexidade essencial ou risco de correção (cripto, protocolo,
   parsing, formato) **e** a procedência é primária/padrão-de-fato **e** ela entra **confinada num
   adapter atrás de uma porta**.
3. **Rejeite quando** falta qualquer uma das três — sobretudo se entraria no domínio ou na aplicação.
4. **Declare o custo em número** (módulos linkados, superfície de CVE, peso), não em impressão.
5. **Assimetria LLM-first, explícita — e é regra de bolso, não fato:** código escrito tem custo
   *recorrente* de leitura, verificação e manutenção, o que desloca o ponto de equilíbrio a favor da
   lib em relação à heurística tradicional "evite dependências". **Desloca, não elimina.**

Regra de bolso: *quanto mais perto do domínio, mais alta a barra; quanto mais essencial a
complexidade, mais baixa.* **Dependência no domínio não é dívida, é hipoteca.**

### 9. Escrever o ADR

Use `templates/03-architecture-adr.md.tmpl`. Salve em `docs/ddd/03-architecture.md`. Cada decisão tem: contexto, opções consideradas, decisão, consequências. Apresente e pause.

## Anti-padrões

- **Microservices num mini-mundo pequeno.** Custo > benefício.
- **Outbox sem async.** Se você não emite eventos, não precisa de outbox.
- **CQRS por default.** Adiciona complexidade. Justifique com divergência concreta de read/write ou argumento de escala.
- **Event sourcing porque é cool.** Se auditoria não é requisito declarado, pule.
- **Decisão sem alternativa registrada.** "Decidimos REST" sem listar gRPC/eventos como considerados é uma decisão sem rastro. ADR registra alternativas.
