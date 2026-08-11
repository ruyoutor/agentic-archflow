# Fase 4 — Implementação

**Entrada:** os três artefatos em `docs/ddd/` + arquivo de stack escolhido
**Saída:** código rodável + `docs/ddd/04-build-log.md` (decisões e divergências)

## Sub-fases

A implementação roda em 5 sub-fases, cada uma com seu checkpoint.

| Sub-fase | Método | Modo |
|---|---|---|
| 4.0 Contratos | `phases/04-0-contracts.md` | sequencial |
| 4.1 Domínio (testes ∥ código) | `phases/04-1-domain.md` | paralelo via subagents |
| 4.2 Aplicação (testes ∥ código) | `phases/04-2-application.md` | paralelo via subagents |
| 4.3 Adapters | `phases/04-3-adapters.md` | sequencial, código → testes |
| 4.4 Composition | `phases/04-4-composition.md` | sequencial |

Após cada sub-fase: build, vet, test. Mostre o diff (ou os arquivos novos) ao usuário e pause.

## Tratamento de stack

Leia `templates/stacks/<stack>.md` uma vez no início da fase 4. Esse arquivo define:

- Convenções de layout
- Padrões idiomáticos (tamanho de interface, estrutura de pacote, error handling)
- Framework e convenções de teste
- Comandos de build/lint

`<stack>` default é `go`. Se o usuário especificou override, use-o. Se `templates/stacks/<stack>.md` não existir, **pare** e peça ao usuário as convenções; escreva o arquivo de stack antes de continuar.

## Protocolo do contrato de convergência (4.1, 4.2)

Os dois agents convergem pelos **contratos compartilhados** (tático + `contracts.go`: signatures,
types, errors, eventos). O arranjo só entrega valor enquanto **o contrato é um só e a cegueira é
real** — as regras abaixo protegem isso.

**1. O contrato congela no despacho — e o carimbo é um commit.** O commit de congelamento
(`docs(ddd): congela contratos…`, só artefato: tático + `contracts.go`) vem antes do despacho, e o
hash é o registro de **qual versão cada agent leu**, no build-log. Tático e contratos não mudam entre
o despacho do primeiro agent e a entrega do segundo.

> Se o agent de teste da sub-fase rodar com `isolation: "worktree"` (cegueira imposta pelo ambiente
> em vez de pedida em prosa), este commit é **pré-condição**: worktree é criado do git, e contrato
> untracked simplesmente não existe lá — o agent produziria trabalho plausível contra a árvore errada,
> sem erro nenhum. O custo declarado é recolher os `*_test.go` do worktree na reconciliação.

**2. Achou algo depois de despachar? Não edite o contrato.** Anote e aplique na reconciliação, com os
dois já entregues. Se a descoberta invalida o trabalho em andamento, é **tudo ou nada**: reexecute os
dois a partir da versão nova — nunca deixe um deles no contrato velho. Com um só atualizado, os dois
estão **corretos em relação ao que leram**, o sintoma é idêntico ao de contrato ambíguo, e você vai
"consertar" um contrato que já está certo.

**3. Divergência achada por qualquer um conserta-se no CONTRATO, e a aplicação volta aos agents.**

1. **Mostre o diff** ao usuário — cada mismatch (teste espera `X.Y(...)`, código provê `X.Z(...)`).
2. **Corrija a causa no contrato compartilhado**, não escolhendo um lado no escuro: divergência entre
   os dois quase sempre significa que o contrato era ambíguo ou se contradizia. Quando não houver
   ambiguidade, **recomende** ajustar o código para casar com o teste (o teste está mais perto da
   spec).
3. **Aguarde a decisão do usuário** antes de aplicar qualquer mudança.
4. Reaplicado o contrato, mande **cada agent aplicar o seu lado** — inclusive quando quem achou a
   divergência foi você. Editar código e teste na mão reintroduz a correlação que os dois agents
   cegos existem para quebrar. Os agents da sub-fase seguem retomáveis com o contexto intacto
   (`SendMessage`): custa segundos.

Nunca reconcilie em silêncio.

**4. Registre quem achou cada divergência.** Se foi o orquestrador, os testes daquela sub-fase valem
proporcionalmente **menos** como evidência independente — diga isso no build-log. E vigie a
assimetria de duração: a janela em que o agent lento roda sozinho é acesso livre ao gabarito, e nela
*"o agent de teste relatou verde"* é sinal de **vazamento**, não de sucesso.

## Build log — atualizar a cada sub-fase, ANTES de propor commit

Cada sub-fase (4.0, 4.1, 4.2, 4.3.X, 4.4) deve ter sua seção em `docs/ddd/04-build-log.md` **ANTES** de o orquestrador propor commit. Build log é o **rastro de auditoria** entre sub-fases e entre chats diferentes — sessão futura abre o build log e entende exatamente onde parou.

Campos mínimos por sub-fase:

- **Iniciada / Concluída** (datas)
- **Modo** (sequencial / paralelo via subagents / fallback `general-purpose`)
- **Resultados de build/test** (`go build/vet`, `go test ./...`, `go test -tags=integration ./...` quando houver)
- **Arquivos criados/modificados** (lista com 1 linha por arquivo descrevendo o conteúdo)
- **Decisões tomadas** durante a sub-fase (tradeoffs, alternativas consideradas)
- **Ambiguidades flagadas** (ou explicitamente "Nenhuma.")
- **Ajustes pós-review** (se houver — review-go, code-review, achados aplicados/mantidos)

Não pule. Não deixe pro fim. Build log atualizado é precondição pra propor commit.

**Medição registrada declara validade.** Número de smoke/probe que entra no build log (ou em qualquer
artefato) vai no formato *valor · como foi medido · o que invalida usar isto como proxy*. Um custo
medido por um harness que embute overhead próprio, por exemplo, é correto **e inválido** como proxy do
custo por chamada direta — sem a ressalva, o próximo leitor projeta em cima e erra por múltiplos.

## Fechamento — destilar, promover, rotear (não opcional)

O aprendizado mais caro da fase 4 é o que nasceu de bug ou de divergência entre os agents, e ele vive
no contexto da sessão — que **não sobrevive à troca de chat**. Ao fechar a fase (ou um corte grande):

1. **Destilar** → `docs/ddd/05-convencoes-de-implementacao.md`: o que virou convenção, o que nasceu de
   bug, o que divergiu. Cada item com **o problema concreto que resolveu**. Entrada obrigatória do
   próximo corte/fatia.
2. **Promover** → `docs/process/melhorias-de-processo.md`: o que é genérico sobe, com evidência.
   *Convenção que cita arquivo do projeto fica; convenção que cita classe de defeito sobe.*
3. **Rotear** → achado que exige trabalho futuro vira item de inbox em `docs/changes/`, não linha de
   build log — ninguém tria pelo build log.

## Regras gerais para subagents

A skill usa **agents dedicados** (não `general-purpose`) para o paralelismo de testes ∥ código:

| Fase | Agent de testes | Agent de código |
|---|---|---|
| 4.1 (domínio) | `ddd-domain-test-generator` | `ddd-domain-code-generator` |
| 4.2 (aplicação) | `ddd-app-test-generator` *(a criar)* | `ddd-app-code-generator` *(a criar)* |

Os agents vivem em `~/.claude/agents/<nome>.md`. Cada agent carrega seu próprio role, mandato, convenções, restrições e formato de retorno. No `prompt` da invocação, o orquestrador passa **apenas** dados específicos da execução:

1. **Caminhos absolutos** dos artefatos a ler (tático, stack, contratos)
2. **Caminhos absolutos** dos arquivos a escrever ou modificar
3. **Nome do bounded context** sendo processado
4. **Ambiguidades já resolvidas** pelas fases anteriores
5. **Dados de convergência** quando aplicável (e.g., listas de exemplos para algoritmos conhecidos — **verifique antes de passar**, são ponto de divergência inevitável quando errados)
6. **Algoritmos específicos** que o tático referencia mas não detalha

Despache os dois agents (testes e código) **na mesma mensagem**, com chamadas `Agent` paralelas. Eles não devem se ver. O ponto do paralelismo é forçar duas interpretações independentes a encontrar-se nos contratos compartilhados.

Se um dos agents não existir, **pare** e peça ao usuário para criar os agents antes de prosseguir, ou caia em `general-purpose` com prompt completo inline — flagga que isso é workaround temporário. **Antes de reportar, diagnostique**: arquivo ausente em `~/.claude/agents/` ≠ tipo não registrado nesta sessão (a segunda só se resolve com sessão nova). E **agent que morreu no meio pode ter entregado** — olhe o disco antes de reexecutar. Protocolo no `SKILL.md`, seção Agents.
