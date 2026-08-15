# Fase 1 — Perfil operacional

**Entrada:** código construído + (opcional) `docs/ddd/03-architecture.md`, `docs/ddd/02-tactical.md`, `docs/ui/` + conversa
**Saída:** `docs/infra/01-operational-profile.md` baseado em `templates/01-operational-profile.md.tmpl`

Esta fase levanta **o que o sistema é e como ele é usado**. Nada aqui decide serviço da AWS, tamanho
de instância ou desenho de rede — isso é fase 2. O que sai daqui são **premissas numéricas**, e toda
estimativa de custo da fase 2 herda essas premissas: premissa errada aqui propaga conta errada pra
frente, e o erro só aparece na fatura.

## Derive antes de perguntar

O código e os artefatos das irmãs já respondem metade do questionário. Chegar perguntando o que está
escrito no repo queima a paciência do usuário justamente antes das perguntas que só ele pode
responder.

Ordem: **(1)** leia e monte o inventário do passo 1; **(2)** apresente o inventário como *"foi isso
que eu li — corrija o que estiver errado"*; **(3)** só então pergunte os passos 2–5, que são fatos do
mundo que não estão em lugar nenhum do repo.

## Método

Conduza o raciocínio nesta ordem. Não escreva o artefato antes de passar por todos os passos em
conversa com o usuário.

### 1. Inventário do que o sistema É

Lido do código e dos artefatos, **com fonte** (`arquivo:linha` ou artefato de origem) — não de
suposição sobre o que sistemas geralmente têm:

- **Stateful ou stateless?** Onde mora o estado — banco, disco, memória, arquivo local?
- **Persistência** — qual banco, migrations, tamanho esperado do dado, o que acontece se sumir.
- **Integrações externas** — quem o sistema chama, e **quem chama o sistema** (webhook, callback de pagamento, integração de terceiro). A segunda metade é a esquecida, e é ela que restringe janela de uso.
- **Jobs, schedulers, workers** — o que roda sem ninguém pedir, e em que horário.
- **Fila / eventos / broker** — o `03-architecture.md` do DDD normalmente já decidiu isso.
- **Como o app é buildado e testado** — comando de build, suíte, artefato final (binário? imagem?). O pipeline da fase 3 é escopo desta skill, e sai daqui.
- **Onde o código mora** — remote do git (GitHub ou Bitbucket): decide a plataforma de CI/CD na fase 3.
- **Infra que já existe** — `Dockerfile`, `*.tf`, workflows, scripts de deploy. Restrição, não folha em branco.
- **Secrets e configuração** — o que o app precisa receber de fora pra subir.

Se `docs/ddd/03-architecture.md` existe, leia a topologia lógica e a decisão de consistência: elas
traduzem direto em requisito de infra. Se há discrepância entre o que a ADR decidiu e o que o código
faz, **sinalize** — não escolha um dos dois em silêncio.

#### Gate do caminho crítico — o sistema *funciona* fora da máquina do dev?

Inventariar o que existe não basta: é preciso checar se o caminho principal do sistema **sobrevive
fora do ambiente local**. Rode a checagem explicitamente, não por acaso:

- **Stub que morre em produção** — variável de ambiente que seleciona motor/adapter e cujo valor "de verdade" está não-implementado, ou falha na inicialização. Procure os ramos de seleção no entrypoint e leia **cada** braço.
- **Dependência do host** — binário externo invocado por `exec`, credencial herdada de CLI logado na máquina, caminho absoluto, arquivo em disco local.
- **Costura que só o dev server faz** — proxy do bundler unindo front e API, rewrite de rota, CORS que ninguém precisou emitir porque em dev tudo é same-origin. Em produção o dev server não existe.
- **Autenticação inexistente porque a rede protegia** — app aberto cuja única barreira é a máquina ser local ou estar numa tailnet/VPN.
- **Estado em filesystem local** — arquivo (SQLite, uploads, cache) sob um processo que em produção roda em container efêmero.

Cada achado vira um **fato numerado `F1..Fn`** no artefato, e cada um estabelece *que algo precisa
ser resolvido* — **sem escolher como**. "Precisa de barreira de acesso" é fase 1; "vai ser Cognito"
é fase 2.

> Este gate é o que separa "levantei o perfil" de "o sistema está pronto pra sair de casa". Um `F*`
> pode revelar que a ida a produção **depende de trabalho que ainda não existe** (feature em
> refinamento, `CHG-NNN` não construída). Quando isso acontecer, **pare e pergunte ao usuário**:
> constrói antes, ou vai a produção sem essa capacidade? A resposta vira a seção *Dependência de
> escopo registrada* do artefato, com data e autor da decisão — nunca uma suposição sua.

### 2. Perfil de tráfego — em números, não em adjetivos

Perguntado, e traduzido em **premissa numérica**. "Pouco tráfego" não vira conta; `~50 requisições/dia,
pico de 20/min às 19h` vira.

- Quantas pessoas usam? (Não "quantos usuários cadastrados" — quantas **usam de fato**, e ao mesmo tempo.)
- Padrão: constante, picos previsíveis, sazonal, horário comercial, uso esporádico?
- Volume de dados: quanto entra por mês, quanto acumula, quanto sai (egress é linha de fatura).
- Crescimento esperado em 6–12 meses — e se ele é hipótese ou compromisso com alguém.

Quando o usuário não souber, **estime junto e registre como estimativa**, com a conta à vista
("3 treinos por semana × 20 requisições = ~240/mês"). Estimativa rastreável é insumo; número solto
sem origem é ficção que a fase 2 vai tratar como fato.

### 3. Janela de uso — quando o sistema precisa estar de pé

Pergunta de **primeira classe**, no mesmo nível do SLO, e a de maior alavancagem econômica da fase:
`custo = preço/hora × horas ligadas`, e este passo determina o segundo fator. Um sistema usado 1h por
dia roda ~4% do mês — nenhuma escolha de componente entrega corte equivalente.

- **Quando você usa?** Horário, dias da semana, duração típica da sessão.
- **Quão previsível é a janela?** Fixa (todo dia 18h–21h), previsível com antecedência (o usuário sabe quando vai), ou imprevisível?
- **O que é aceitável pra quem chega fora da janela?** Esperar 30s pelo wake? Encontrar fora do ar? Isso vale pra você e pra qualquer terceiro do passo 1.
- **Quem mais depende disso estar de pé?** Webhook de terceiro que reenvia (ou não), integração que expira, outra pessoa usando.
- **Jobs do passo 1 rodam quando?** Se o sistema dorme, o cron dorme junto.

Disponibilidade passa a ter **forma, não só altura**: *"99% das 18h às 21h, sem garantia fora"* é um
requisito mais honesto — e muito mais barato — que "99%" liso.

> **Registre a janela (fato), não o regime (decisão).** *"Uso 1h/dia na academia, entre 18h e 20h"* é
> fase 1. *"Fargate com `desired_count=0` e wake por EventBridge"* é fase 2. Fechar o regime aqui pula
> a árvore de decisão e a conta comparada — que é justamente o produto da skill.

### 4. SLO e tolerâncias

**Dentro da janela declarada no passo 3** (fora dela, o alvo é outro ou não existe):

- **Disponibilidade alvo** — apresente com preço na etiqueta, sempre. "99,9% dentro da janela" e "99,99% dentro da janela" são decisões de custo diferentes, e o usuário só escolhe bem vendo as duas.
- **RTO — dois números, nunca um.** Sistema com janela de uso apertada tem duas recuperações diferentes, e tratá-las como uma é como um perfil barato se vende como seguro:
  - **partida a frio** (sistema íntegro, só desligado): a tolerância aqui é o que **compra** as horas desligadas. Costuma ser generosa quando perguntada direito — "espero 5 min" em vez dos 30 s que a gente assume.
  - **falha real** (sistema quebrado, alguém precisa consertar): num perfil sem ninguém de plantão, a resposta honesta é *"até alguém perceber e agir"*. **Escreva a consequência concreta** disso (uma sessão perdida? um dia de vendas?) — é o que a fase 2 vai precificar quando apresentar o custo de comprimir esse número.

  Se o usuário responder um número só, ele está respondendo a partida a frio. Pergunte o segundo separadamente, com o cenário concreto: *"e se quebrar de verdade às 19h de um dia de uso, quem conserta e em quanto tempo?"*
- **RPO** — quanto dado pode se perder? "Nenhum" e "o do último dia" são backups de preços diferentes.
- **Janela de manutenção** aceitável — e se deploy pode derrubar o serviço (num sistema de 1 usuário, quase sempre pode, e isso economiza um bocado).
- **O que acontece de verdade quando cai?** Prejuízo, cliente reclamando, ou "eu abro amanhã"? Esta é a pergunta que calibra todas as anteriores.

### 5. Perfil de orçamento

Um dos três, **perguntado, nunca adivinhado**:

| Perfil | Contexto típico | Postura |
|---|---|---|
| `corporativo-amortizado` | app corporativa com faturamento corrente | disponibilidade e compliance mandam; custo é otimizado **sem** sacrificá-los |
| `custo-sensível` | produto early-stage, MVP com orçamento definido | teto mensal explícito; trade-offs de disponibilidade vêm com preço na etiqueta |
| `quase-zero` | projeto pessoal, side-project | custo fixo tende a zero; scale-to-zero, free tiers e janela de uso negociável; aceita degradação operacional consciente |

Registre também:
- **Teto mensal** em número, quando houver — vira o alarme de budget da fase 4. Nome de perfil **não é teto**: `quase-zero` é instrução de postura, não alarme configurável. Se o usuário não tiver número, isso é **lacuna com dono** (a fase 2 devolve a pergunta apresentando a conta: *"esse valor te serve como teto?"*), não um campo vazio.
- **Consequências aceitas** do perfil, explicitamente (ex.: `quase-zero` aceita RTO de horas e cold start; `corporativo-amortizado` não).
- **O que o perfil NÃO derruba** — o requisito que o usuário se recusa a sacrificar mesmo no perfil mais barato (tipicamente durabilidade do dado). É o limite que impede a fase 2 de "economizar" no lugar errado.
- **Quem paga a conta** — cartão pessoal, conta da empresa, crédito de startup. Muda o que é "caro".

**Cheque a coerência do conjunto antes de seguir.** Perfil de orçamento, consequências aceitas,
requisitos duros e fatos do código (`F*`) frequentemente **não fecham entre si** — `quase-zero` +
"não posso perder dado" + "não opero servidor" + estado em arquivo local é uma combinação apertada,
e ela é comum. Quando encontrar um conflito assim, **registre como tensão `T*` e devolva à fase 2**:
tensão não se resolve aqui, e escolher um lado em silêncio é decidir topologia sem a conta na mão.

### 6. Restrições

- **Compliance** — dados no país, LGPD, PCI, retenção obrigatória, auditoria.
- **Conta e região AWS** — conta existente ou a criar (a skill assume existente), região preferida, se há Organization/SCP restringindo.
- **Rede corporativa** — VPN obrigatória, IP fixo, peering com rede existente.
- **Domínio e DNS** — domínio já existe? Onde está registrado? Quem controla o DNS?
- **Ambientes necessários** — prod só, ou dev/staging também? (Não assuma três. Não-prod tem topologia própria, e às vezes o ambiente certo é "nenhum".)
- **Limites do usuário** — o que ele **não** quer operar (ex.: "não quero cuidar de Kubernetes", "não quero servidor com SSH").

### 7. Escrever o artefato

Use `templates/01-operational-profile.md.tmpl`. Salve em `docs/infra/01-operational-profile.md`.
Apresente ao usuário e pause.

A seção **"Premissas consolidadas"** do template é o **contrato com a fase 2**: é dali que saem as
horas/mês e os volumes que a estimativa de custo e o `infra-cost-estimator` vão consumir. Toda linha
tem valor numérico e origem (`declarado pelo usuário` / `estimado junto — mostrar a conta` / `lido do
código`). Linha sem número não é premissa, é lacuna — e vai pra seção de lacunas, não pra tabela.

Inclua sempre a linha de contraste **"horas/mês se o regime fosse sempre ligado: 730 h"**. Ela não é
decoração: é a alavanca econômica do sistema posta ao lado do número real, e alavanca que não está
escrita não é usada.

**Numere as lacunas (`L1..Ln`) e as tensões (`T1..Tn`).** As linhas da tabela de premissas e os fatos
`F*` citam lacunas por número; sem numeração a referência cruzada não existe e a incerteza vira nota
solta que ninguém rastreia.

**Preço herdado de artefato do projeto é preço sem data — trate como tal.** Quando uma premissa de
custo vier de outro documento do repo (um `CHG-NNN`, um apêndice de medição, um ADR), ela **não** é
fonte viva: alguém escreveu aquele número em alguma data, possivelmente de memória. Registre a origem
**com a data do artefato de origem** e marque para **reverificação em fonte viva na fase 2**. A regra
"preço nunca vem da memória do modelo" tem essa segunda metade: também não vem da memória de um
documento. O que se herda de bom grado é o **volume medido** (tokens, GB, requisições) — o preço
unitário se reconsulta.

*Checkpoint:* as premissas numéricas batem com a realidade? A janela de uso está certa? O perfil de
orçamento está certo? Toda estimativa da fase 2 herda isso.

## Anti-padrões

- **Perguntar a conclusão em vez do fato.** *"Qual seu SLO?"*, *"precisa de HA?"*, *"pode ficar fora do ar?"* voltam respondidas como preferência — e a preferência de todo mundo é 99,99% enquanto for de graça. Pergunte quando usa, quem depende, o que quebra se cair — e derive.
- **Aceitar 24/7 por reflexo.** O default corporativo "prod é sempre ligado" é uma decisão de custo tomada por omissão. Se ninguém perguntou a janela de uso, ela foi assumida como 730h/mês — o pior caso, em silêncio.
- **Adjetivo no lugar de número.** "Tráfego baixo", "poucos usuários", "cresce rápido" não viram conta. Toda premissa vira número com origem, mesmo que seja estimativa feita junto na hora.
- **Estimar sem mostrar a conta.** Número sem a aritmética ao lado é indistinguível de chute, e a fase 2 vai tratá-lo como fato.
- **Adivinhar o perfil de orçamento.** "É projeto pessoal, então `quase-zero`" pode estar errado — tem projeto pessoal que o dono faz questão de que não caia. Pergunte.
- **Esquecer quem chega de fora.** Janela de uso levantada só pelo dono do sistema ignora webhook de terceiro, integração e outros usuários. O duty cycle de um vira indisponibilidade do outro.
- **Decidir topologia na fase 1.** "Vai ser Lambda", "usa RDS", "precisa de VPC" — isso é fase 2, depois da árvore de decisão e da conta comparada. Antecipar aqui transforma a fase 2 em justificativa do que já foi escolhido.
- **Nomear a opção em vez de registrar a restrição.** É a borda fina do anti-padrão acima, e a mais fácil de cruzar sem perceber. *"O usuário não vetou banco com servidor, então essa porta segue aberta"* é fase 1: registra o espaço de solução que continua disponível. *"Então RDS e Aurora seguem no menu"* já é fase 2 entrando pela janela — nomear serviços ancora a árvore de decisão antes de ela existir. **Descreva a classe da solução, não o produto.** Eliminar um *regime* por dedução de um fato ("horário imprevisível elimina schedule fixo") continua sendo fase 1: é consequência lógica, não escolha.
- **Ignorar a infra que já existe.** `Dockerfile`, workflow ou Terraform no repo são restrição e informação. Passar por cima por reflexo joga fora decisão que alguém já tomou por um motivo.
- **Levantar perfil de sistema que não existe.** Sem código construído, todo número é inventado. Confirme o estado do repo antes.
- **Inventariar sem rodar o gate do caminho crítico.** Listar o que existe é a parte fácil; o que quebra a ida a produção é o stub que falha no `main`, a credencial herdada do CLI do host, o CORS que o dev server escondia e a autenticação que a VPN substituía. Inventário sem gate produz um perfil bonito de um sistema que não sobe.
- **Resolver a tensão em vez de registrá-la.** Quando o perfil de orçamento colide com um requisito duro, a saída não é escolher o lado mais barato (nem o mais seguro) — é escrever `T*` e devolver à fase 2, que decide com o preço na mão.
- **Um RTO só.** Quem responde um número está respondendo partida a frio. Falha real é outra pergunta, com outro dono e outra conta.
