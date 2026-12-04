# Design — skill `infra-architect`

> **Status:** design v1 **validado** (14/08/2026) — questões abertas fechadas, pronto pra implementação.
> Não é a skill ainda: é o documento que a precede e que ela deve honrar.

## Resumo

Skill design-first para **pensar, arquitetar e implementar a infraestrutura de produção** de um
sistema — deploy, rede, dados, entrega e observabilidade — tratando **custo como força
arquitetural de primeira classe**, no mesmo nível de confiabilidade, escala e segurança.

Espelha o padrão das irmãs (`ddd-architect`, `ui-architect`): fases checkpointadas, artefatos
markdown versionáveis em `docs/infra/`, modo evolução para fatias `CHG-NNN` da `feature-loop`.
É a **terceira perna do arranque** (backend → frontend → **produção**) e fecha o ciclo de vida:

```
mini-mundo → ddd-architect → ui-architect → infra-architect → v1 EM PRODUÇÃO
                                                  ↓
                          feature-loop + builders em modo evolução (inclui esta)
```

## A tese

Skills de deploy tradicionais sabem **provisionar**. Esta sabe provisionar **e responder "quanto
custa, por que custa, e o que se faz a respeito"**. O repertório corporativo default
(RDS Multi-AZ + ECS + VPC completa + ALB) é a resposta certa quando o faturamento amortece o
custo — e é desperdício estrutural quando não amortece. A decisão entre um e outro acontece no
**desenho**, não na fatura do mês seguinte.

Três verbos organizam a capacidade:

| Verbo | Quando | Exemplos |
|---|---|---|
| **Evitar** | design-time | não contratar a classe de custo: scale-to-zero, single-AZ fora de prod, topologia sem NAT Gateway (VPC endpoints ou subnets públicas + SG), Fargate Spot, SQLite+Litestream em vez de RDS quando o workload permite |
| **Mitigar** | run-time | para o que foi provisionado: Savings Plans/RIs, Spot, autoscaling, schedules de desligamento de não-prod, lifecycle S3, retenção de logs, right-sizing periódico |
| **Enxergar** | contínuo | tagging de alocação, AWS Budgets + alertas, custo por ambiente/feature — não se mitiga o que não se atribui |

**Evitar > mitigar > enxergar** é também a ordem de alavancagem: a decisão de design que elimina
uma classe de custo vale mais que qualquer otimização posterior sobre ela.

Os três verbos respondem **o quê** provisionar. Há uma segunda pergunta, ortogonal e igualmente
econômica — **por quanto tempo ligado** — tratada na seção "Regime de disponibilidade".

## Premissas

- A skill produz **decisão, especificação e código de infra** (Terraform + Dockerfile + pipeline CI/CD) — não opera a infra em produção (não faz incident response, não roda `terraform apply` sem checkpoint).
- **O pipeline do app é escopo desta skill**, não só o da infra: "colocar em produção" é o caminho inteiro do commit ao container rodando (build → test → imagem → deploy), com o `plan/apply` da infra como um gate dentro dele.
- **Preço nunca vem da memória do modelo.** Conhecimento de pricing envelhece rápido e o modelo erra com confiança. Toda estimativa cita fonte viva (página de pricing, AWS Pricing API, Infracost sobre o plan) e data da consulta.
- Estimativas são **faixas honestas** (esperado / pessimista), nunca precisão falsa. Custo variável (tráfego, storage, requests) declara a premissa de volume usada.
- Cada fase tem checkpoint humano. A versão editada do `.md` é a fonte da verdade pra fase seguinte.
- **v1 é AWS + Terraform, sem override de plataforma.** A mecânica de arquivo de plataforma (`templates/platforms/aws.md`, espelhando os arquivos de stack das irmãs) existe desde a v1 com **um único arquivo** — é o que torna barato abrir pra outras plataformas depois sem pagar a superfície agora.
- Cloud é pré-requisito de conta: a skill assume credenciais/conta existentes; bootstrap de organização/conta AWS fora do escopo.
- **Infracost é pré-requisito de ferramenta**, não conveniência. Sem ele, as fases 3+ e o modo evolução não têm verde — a skill para e pede instalação, não degrada. Racional: desenho de infra é atividade deliberada e checkpointada, não resposta a incidente; parar pra instalar um binário custa minutos, e o que se perde sem ele (o único verificador de conta cego ao raciocínio de quem escreveu o Terraform) não se recupera depois.

## Não-objetivos (v1)

- **Operação contínua** (incident response, on-call, capacity planning reativo). A skill entrega guard-rails e o loop de right-sizing como *método documentado*, não como automação que roda sozinha.
- **Plataformas fora da AWS** (Fly.io, Cloudflare, Hetzner, GCP, Azure) e **multi-cloud**. A v1 é AWS only — inclusive no perfil `quase-zero`, atendido com o repertório barato da própria AWS. Abrir pra outra plataforma é evolução deliberada da skill, não improviso no meio de um projeto.
- **Kubernetes.** Fora da v1 — nem default, nem opção. O degrau mais simples que atende o perfil vem antes; `eks` entra como plataforma futura se vier demanda real.
- **FinOps corporativo de portfólio** (showback/chargeback entre times, RI planning de organização). O escopo é o custo *do sistema em questão*.

## Perfis de orçamento

A força que diferencia esta skill: o mesmo sistema tem topologias corretas **diferentes** conforme
o perfil de orçamento. O perfil é capturado na fase 1 como requisito de primeira classe (como
escala e SLO) e calibra toda a árvore de decisão da fase 2.

| Perfil | Contexto típico | Postura |
|---|---|---|
| `corporativo-amortizado` | app corporativa com faturamento corrente | disponibilidade e compliance mandam; custo é otimizado **sem** sacrificá-los (evitar desperdício ≠ cortar redundância) |
| `custo-sensível` | produto early-stage, MVP com orçamento definido | teto mensal explícito; trade-offs de disponibilidade são apresentados com preço na etiqueta |
| `quase-zero` | projeto pessoal, side-project | custo fixo tende a zero; scale-to-zero e free tiers dominam; **a janela de disponibilidade é negociável** (ver Regime de disponibilidade); aceita-se degradação operacional consciente (cold start, single instance) |

O perfil **não** é adivinhado: a fase 1 pergunta. E o artefato registra as consequências aceitas
(ex.: `quase-zero` aceita RTO de horas; `corporativo-amortizado` não).

**Os três perfis são atendidos dentro da AWS** (v1 AWS only). O `quase-zero` não vira "vá pro
Fly.io" — vira o repertório barato da própria AWS: Lambda/App Runner com scale-to-zero, S3 +
CloudFront, DynamoDB on-demand, sem NAT Gateway, sem ALB, sem RDS provisionado 24/7. É uma
restrição que **aperta a tese**, não a enfraquece: se a skill consegue chegar perto de zero na
plataforma cujo default corporativo é caro, o mecanismo de decisão está funcionando de verdade —
e não terceirizando o resultado pra uma plataforma que já é barata por construção.

## Regime de disponibilidade (o segundo fator)

**`custo = preço por hora × horas ligadas`.** Os três verbos acima atacam o primeiro fator —
escolher o componente mais barato que atende. O segundo fator é **ortogonal** e, no `quase-zero`,
tem alavancagem maior: um sistema usado 1h por dia roda **~4% do mês**. Nenhuma troca de
componente entrega corte de 96%, e esse corte não se paga em arquitetura — se paga em **janela de
disponibilidade**.

A consequência é contraintuitiva: o eixo temporal **devolve** opções ao `quase-zero` em vez de
restringi-las. Um RDS proibitivo 24/7 pode caber rodando 4% do tempo. "Barato" deixa de ser
sinônimo de "serverless" — o que pesa muito na v1 AWS only, onde o repertório serverless nem
sempre é o melhor encaixe pro domínio.

Quatro regimes, escolhidos **por camada** (misturar é o normal: banco agendado + front sempre
ligado numa página estática):

| Regime | Como desliga | Custo parado | Preço a pagar |
|---|---|---|---|
| **Sempre ligado** | não desliga | integral | nenhum — é o default caro |
| **Scale-to-zero** | a plataforma desliga sozinha na ausência de tráfego e acorda na requisição | ~zero de compute | cold start na primeira requisição; nem todo recurso oferece |
| **Agendado** | horário conhecido liga/desliga (EventBridge Scheduler → `desired_count`, RDS start/stop) | ~zero de compute fora da janela | rigidez: fora do horário, não tem sistema |
| **Sob demanda** | gatilho explícito acorda **antes** do uso (abrir o app, geofence da academia, um botão) | ~zero | exige uma porta de entrada barata sempre ligada + tolerar o tempo de wake |

**O que não para quando você desliga** — a conta nunca vai a zero, e a fase 2 declara esse piso:
storage cobra sempre (EBS, RDS storage e snapshots, S3, ECR); há recursos por hora sem "off" (NAT
Gateway, ALB, EIP, interface endpoints); e **RDS parado religa sozinho em 7 dias** — sem automação
de re-stop, o desligamento silenciosamente deixa de existir e ninguém percebe até a fatura.

**Perguntas que o regime obriga a responder** (fase 2, contra a topologia proposta):

- **Quem chega fora da janela?** Webhook de terceiro, integração, outro usuário — o duty cycle de um vira indisponibilidade do outro.
- **Jobs e backup rodam quando?** Se o sistema dorme, o cron dorme junto: ou o job acorda a infra, ou muda de horário, ou vira função à parte.
- **Deploy fora da janela?** O pipeline precisa acordar o que for preciso e devolver ao estado dormindo.
- **O wake é percebido pelo usuário?** Cold start de 40s no meio do treino é falha de produto, não economia. Quando a janela é previsível, o regime "sob demanda" existe justamente pra pagar o wake **antes** de a pessoa chegar.

## Fluxo

**Greenfield** (da v1 construída à produção):

| Fase | Método | Artefato |
|---|---|---|
| 1. Perfil operacional | `phases/01-operational-profile.md` | `docs/infra/01-operational-profile.md` |
| 2. Topologia & custo | `phases/02-topology.md` | `docs/infra/02-topology.md` (ADR com conta estimada) |
| 3. Implementação | `phases/03-implementation.md` | Terraform + Dockerfile + pipeline + `docs/infra/03-build-log.md` |
| 4. Guard-rails de custo | `phases/04-cost-guardrails.md` | budgets, alertas, tagging, schedules + seção no artefato 2 |

**Evolução** (brownfield — entrada é um `CHG-NNN` da `feature-loop` cuja fatia toca infra):

| Fase | Saída |
|---|---|
| E1. Análise de impacto **com delta de custo** | seções do CHG + "essa fatia adiciona/remove ~$X/mês" (**checkpoint humano duro**) |
| E2. Construção cirúrgica | diff de Terraform/pipeline, `plan` limpo apresentado |
| E3. Artefatos + relatório | `docs/infra/` evoluído com histórico de revisões; **sem commit** (aterrissagem é da `feature-loop`) |

## Detalhamento das fases

### Fase 1 — Perfil operacional

**Entrada:** código construído + (opcional) `docs/ddd/03-architecture.md` + conversa
**Saída:** `docs/infra/01-operational-profile.md`

Método — derivar o máximo dos artefatos e do código antes de perguntar (mesmo espírito do
"Modo A enriquecido" da `ui-architect`):

1. **Inventário do que o sistema É** — lido do código/artefatos: stateful ou stateless, storage usado, integrações externas, jobs/schedulers, necessidade de fila/eventos (o `03-architecture.md` do DDD já responde muito disso).
2. **Perfil de tráfego** — perguntado: usuários, padrão (constante, picos, sazonal, interno-horário-comercial), crescimento esperado. Traduzido em premissas numéricas pro cálculo de custo.
3. **SLO, janela de uso e tolerâncias** — disponibilidade alvo, RTO/RPO, janela de manutenção. E, no mesmo nível de importância: **quando o sistema precisa estar de pé** — horário e dias de uso real, quão previsível é a janela, e o que é aceitável pra quem chega fora dela (espera 30s? não tem sistema?). Disponibilidade passa a ter **forma, não só altura**: "99% das 18h às 21h, sem garantia fora" é requisito mais honesto — e muito mais barato — que "99%" liso. É esta resposta que habilita os regimes agendado e sob demanda na fase 2.
4. **Perfil de orçamento** — um dos três perfis + teto mensal quando houver.
5. **Restrições** — compliance (dados no país, PCI, LGPD), rede corporativa, conta AWS existente, região.

*Checkpoint:* as premissas numéricas (tráfego, volume, crescimento) batem com a realidade? O
perfil de orçamento está certo? Toda estimativa da fase 2 herda essas premissas — premissa errada
aqui propaga conta errada pra frente.

### Fase 2 — Topologia & custo

**Entrada:** `docs/infra/01-operational-profile.md`
**Saída:** `docs/infra/02-topology.md` — ADR de infra **com a conta estimada**

O coração da skill. Método:

1. **Árvore de decisão por camada** — compute, dados, rede, entrega (DNS/TLS/CDN), observabilidade, CI/CD. Para cada camada, 2–3 opções viáveis pro perfil, cada uma com: custo mensal estimado (esperado/pessimista), **modelo de custo** (fixo vs elástico — um ALB custa parado, um Lambda não), **regime de disponibilidade** (sempre ligado / scale-to-zero / agendado / sob demanda — ver seção), carga operacional, lock-in, caminho de evolução ("começa em X, migra pra Y quando atingir Z").
2. **Precificação por agent independente** — as opções desenhadas são precificadas pelo `infra-cost-estimator` (ver Subagents), cego ao raciocínio de quem desenhou. Separação de deveres: *quem desenha ≠ quem precifica* — o viés de quem escolheu a topologia não contamina a conta dela.
3. **Passada de custos silenciosos** — checklist obrigatório contra a topologia proposta (ver seção "Custos silenciosos").
4. **Conta estimada por ambiente** — tabela dev/staging/prod com total mensal (faixa), destacando o que domina a conta e qual decisão o controla. Cada linha declara as **horas/mês assumidas** junto do preço (US$/h só vira conta com o número de horas ao lado), e a tabela mostra o **piso**: o que se paga com tudo desligado. Não-prod tem topologia própria (mais barata), não cópia de prod.
5. **Estratégia de mitigação e evolução** — pro que foi provisionado: o que entra de Savings Plan/Spot/schedule desde o dia 1, e quais gatilhos numéricos disparam revisão ("quando X req/s, reavaliar Y").

*Checkpoint:* o usuário vê a conta ANTES de existir infra. A pergunta do checkpoint é dupla:
"a topologia está certa?" **e** "essa conta mensal é aceitável?". Reprovar a conta devolve à
árvore de decisão — é o mecanismo funcionando.

### Fase 3 — Implementação

**Entrada:** artefatos 1–2 + `templates/platforms/aws.md`
**Saída:** Terraform + Dockerfile + pipeline CI/CD + `docs/infra/03-build-log.md`

Fatias sequenciais com checkpoint (infra tem dependência real entre camadas, diferente dos cortes
verticais das irmãs):

| Sub-fase | Conteúdo |
|---|---|
| 3.0 Fundação | estrutura Terraform (state remoto, workspaces/envs), tagging padrão, Dockerfile |
| 3.1 Rede | VPC/subnets/SGs — ou a ausência deliberada deles, conforme fase 2 |
| 3.2 Dados | banco, cache, buckets, filas |
| 3.3 Compute & entrega | serviço, LB/DNS/TLS/CDN |
| 3.4 Pipeline & observabilidade | CI/CD (build → test → plan → apply com gate), logs/métricas/alarmes |

Verde de infra = `terraform validate` + `plan` limpo apresentado ao usuário +
**Infracost sobre o plan** comparado com a estimativa da fase 2 — divergência relevante entre
estimado e planejado é flagada no checkpoint, não descoberta na fatura. As três condições são
obrigatórias: sem Infracost não há verde (ver Premissas). `apply` **sempre** atrás
de confirmação humana explícita, por sub-fase.

### Fase 4 — Guard-rails de custo

**Entrada:** infra aplicada
**Saída:** recursos de guard-rail + seção "Guard-rails" no `02-topology.md`

1. **Tagging de alocação** aplicado e validado (projeto, ambiente, camada).
2. **AWS Budgets + alertas** — teto do perfil de orçamento vira alarme (50/80/100%).
3. **Higiene recorrente** — retenção de logs, lifecycle S3, limpeza de ECR/snapshots — como código, não como tarefa manual.
4. **Schedules — de não-prod e, quando o regime pedir, de prod** — desligar fora da janela como código versionado, incluindo a automação de **re-stop do RDS** (que religa sozinho em 7 dias). E o guard-rail do eixo temporal: **alarme quando algo continua ligado fora da janela declarada** — o análogo do budget alert pro segundo fator, porque "esqueci ligado" é a forma mais comum de o duty cycle deixar de existir na prática.
5. **Loop de right-sizing** — documentado como método com gatilhos numéricos (não automação): o que olhar no Cost Explorer, quando, e que decisão cada sinal dispara.

*Checkpoint:* alerta de budget testado (chegou no destino certo?), tags visíveis no Cost Explorer.

## Custos silenciosos (checklist da fase 2)

O conhecimento que separa quem já pagou essas contas de quem ainda vai pagar. A fase 2 passa a
topologia proposta contra a lista inteira; cada item presente na topologia aparece na conta
estimada explicitamente:

- **NAT Gateway** — custo fixo por hora + por GB processado, por AZ. Frequentemente a maior linha de uma conta pequena. Alternativas: VPC endpoints, subnets públicas + SG bem feito, NAT instance.
- **ALB/NLB** — custo fixo por hora mesmo sem tráfego. Em `quase-zero`: CloudFront→origem direta, API Gateway, ou um Caddy na instância.
- **Tráfego cross-AZ e egress** — invisível no desenho, real na fatura. Multi-AZ tem custo de dados além do custo de réplica.
- **CloudWatch Logs ingestion** — cobra por GB *ingerido*; app verboso em produção vira linha relevante. Retenção default é "pra sempre".
- **RDS ocioso** — instância provisionada cobra 24/7; Multi-AZ dobra. Não-prod raramente justifica. E `stop` não é permanente: a instância **religa sozinha em 7 dias**, e o storage/snapshot cobra mesmo parada.
- **O piso do sistema desligado** — desligar compute não zera a conta: storage, NAT, ALB, EIP e endpoints continuam correndo. Todo regime agendado/sob demanda declara seu piso mensal.
- **EBS/snapshots órfãos, ECR sem lifecycle, EIPs desanexados** — lixo que acumula.
- **Data transfer de imagem de container** — pull do ECR cross-region/AZ em cada deploy/scale.
- **Secrets Manager vs SSM Parameter Store** — um cobra por segredo/mês, o outro tem tier gratuito.

(Lista viva — cresce com aprendizados de validação, como as irmãs fazem.)

## Fontes de preço

Ordem de preferência, sempre com data da consulta registrada no artefato:

1. **Infracost** sobre `terraform plan` — **obrigatório** nas fases 3+ e no modo evolução, onde já existe Terraform. Preço real dos recursos declarados.
2. **AWS Pricing API / calculadora** — a fonte da fase 2, onde ainda não existe Terraform pra Infracost ler.
3. **Páginas de pricing via web** (serviços fora da cobertura do Infracost e da Pricing API).

Nota sobre cobertura: Infracost precifica bem o **provisionado** (instância, NAT, LB, disco); custo
**variável** (tráfego, requests, GB ingerido) ele só computa com um `infracost-usage.yml` — sem
esse arquivo, essas linhas viram "depends on usage" e **somem do total**. Por isso o `usage.yml` é
derivado das premissas de volume da fase 1 e versionado junto: sem ele, o número do Infracost é
preciso e errado ao mesmo tempo, exatamente a precisão falsa que a terceira premissa proíbe.

A memória do modelo serve pra saber **que** um recurso custa e **como** ele cobra (modelo de
custo) — nunca pra dizer **quanto**.

## Plataforma (v1: AWS only)

**AWS + Terraform + Dockerfile + pipeline** (Bitbucket Pipelines ou GitHub Actions, detectado pelo
remote do repo). Racional: é o repertório do autor e o mercado dominante — agentes acertam mais
onde há mais material, e a validação da v1 fica honesta em vez de rasa em cinco plataformas.

A skill lê `templates/platforms/aws.md` — **um único arquivo na v1**, mesma mecânica dos arquivos
de stack das irmãs. Manter a indireção agora custa quase nada e é o que evita reescrever as fases
quando a segunda plataforma chegar: as fases falam com o arquivo de plataforma, não com a AWS.

**Fora da v1** (registrado como caminho, não como promessa): `fly-io`, `cloudflare`,
`hetzner-vps` — candidatas naturais pro `quase-zero` — e `eks`. Quando a fase 2 identificar que o
perfil ficaria significativamente mais barato fora da AWS, ela **diz isso no checkpoint** ("nesse
perfil, AWS custa ~$X; existe plataforma onde custaria menos") e segue em AWS. É informação pro
usuário decidir fora da skill, não um desvio que a skill toma sozinha.

## Modo plataforma (várias contas)

O desenho original assumia **um sistema, uma conta, um repositório**. Isso deixa de valer na segunda
aplicação da mesma Organization. Uma conta só, com stacks separadas, deixa o pipeline de uma aplicação
alcançar a outra sempre que alguma permissão do papel de deploy não cabe em prefixo. Um bootstrap
copiado entre repositórios deriva na primeira correção. O caso real é a CHG-034 do
`fitness-agent-v2`: a prontidão bloqueou o handoff (PROC-055 daquele repo) porque a skill não tinha
método para Organizations, SCP, trilha da Organization nem migração de base entre contas.

**Decisões do modo:**
- **Uma conta por aplicação e ambiente.** A management account fica só com governança.
- **Três raízes num repositório de plataforma privado:** `management/`,
  `modules/account-baseline/` e `accounts/<app>-<env>/`. O repo da aplicação fica só com o workload.
- **Tudo aplicado pelo humano.** É a exceção do bootstrap estendida: nenhum pipeline administra a
  Organization.
- **SCP para o que tem de valer contra o próprio pipeline**, anexada a uma OU, por último na ordem de
  construção, com prova por tentativa real e prova do caminho legítimo.
- **Migração em quatro tempos:** criar, provar, trocar o consumidor, desmontar a origem.

**Risco aceito:** a forma exata das negações (chaves de condição, exclusões de serviços globais,
limites de SCP) muda com a AWS. O método manda consultar a documentação viva com data em vez de
fixar listas, pelo mesmo princípio que proíbe preço de memória.

## Integração com as irmãs

- **Lê** `docs/ddd/03-architecture.md` (topologia lógica, comunicação, consistência → requisitos de infra) e o código (Dockerfile existente? migrations? filas?). **Não modifica** artefatos de DDD/UI.
- **Sinaliza gap upstream** em vez de compensar: se o custo dominante nasce de uma decisão arquitetural (ex.: comunicação por eventos exigindo broker caro pro perfil), a fase 2 flagra "isso se resolve no `03-architecture.md`, não aqui" — mesmo padrão da `ui-architect` com gaps de tático.
- **`feature-loop`:** no modo evolução, o delta de custo entra na análise de impacto (E1) e vira parte do footprint que a aterrissagem já audita. Candidato a item futuro na `feature-loop`: o template de CHG ganhar campo opcional "impacto de custo".

## Subagents previstos

| Agent | Usado em | Status |
|---|---|---|
| `infra-cost-estimator` | fase 2, modo evolução E1 | a criar |

Padrão de separação de deveres do repo aplicado a custo: **quem desenha ≠ quem precifica**. O
agent recebe a lista de recursos/opções (sem o raciocínio de escolha) **e as horas/mês de cada um**,
busca preços vivos, devolve estimativa com fontes e data. Postura cética: flagra premissas de
volume **e de janela** ausentes em vez de assumir — receber um recurso sem horas declaradas é
motivo pra devolver a pergunta, não pra assumir 730h. Espelha o `feature-loop-acceptance-verifier` (avaliador cego ao raciocínio de quem fez).

Geração de Terraform em v1 fica no orquestrador (sequencial, com checkpoint por sub-fase) — o
padrão testes ∥ código das irmãs não mapeia bem pra infra; se surgir paralelismo útil na
validação (ex.: módulos independentes), promove-se a agent depois.

## Decisões e riscos aceitos

Todas as questões do design v1 estão fechadas (14/08/2026). Os itens 3, 4 e 6 permanecem como
**riscos aceitos com mitigação** — a validação em projeto real é que diz se a mitigação segura.

1. ~~**Nome.**~~ **Decidido: `infra-architect`.** Coerente com as irmãs (`ddd-architect`, `ui-architect`) e honesto quanto ao escopo — deploy é uma fase da skill, não a capacidade inteira.
2. ~~**Infracost como dependência.**~~ **Decidido: dependência dura.** Nada de fallback — sem Infracost, as fases 3+ não têm verde. Racional: a análise não é intempestiva (infra se desenha com calma, não sob incidente), então o custo de parar e instalar é baixo, e o que ele entrega é insubstituível — é o único ponto do fluxo em que a conta é conferida por algo que não é o mesmo ator que escreveu o Terraform. Primeira dependência de binário externo do repo: o modo como ela é declarada e checada vira precedente pras irmãs. Resíduo a resolver na implementação: onde a checagem acontece (pré-voo da fase 3 vs início da skill) e como a mensagem de instalação é escrita.
3. **Estimativa vs realidade** — *risco aceito*. Mesmo com preço vivo, premissa de volume errada gera conta errada. Mitigação mantida: faixas + premissas explícitas + `infracost-usage.yml` derivado da fase 1 + fase 4 fechando o loop com budget alerts (a realidade avisa). Validar na prática se basta.
4. **`terraform apply` por agente** — *risco aceito, regra dura*. Apply cria recursos que custam dinheiro real: só com confirmação explícita por sub-fase, plan sempre apresentado antes, `destroy` nunca sem confirmação dupla. Revisar na validação se a regra segura sem virar atrito insuportável.
5. ~~**Escopo do pipeline.**~~ **Decidido: o CI/CD do app é desta skill.** "Colocar em produção" inclui o caminho do commit ao container rodando — build, test, imagem, deploy — com o `plan/apply` da infra como gate dentro do mesmo pipeline. Consequência: a fase 3.4 tem peso maior do que o nome sugere, e a skill precisa ler como o app é testado/buildado (a stack das irmãs informa isso).
6. **Perfil `quase-zero` na AWS** — *risco aceito*. ~~Plataformas alternativas multiplicam a superfície.~~ **Decidido: v1 AWS only**, sem override de plataforma. O `quase-zero` é atendido com o repertório barato da própria AWS (scale-to-zero, free tier, sem NAT/ALB/RDS 24/7). O risco que sobra é o inverso do original: existe piso de custo na AWS que uma Fly.io/Cloudflare não teria — se a validação mostrar que o `quase-zero` fica estruturalmente caro mesmo bem desenhado, isso é sinal pra abrir plataformas na v2, e a fase 2 já sinaliza esse caso no checkpoint. Campo de validação: os projetos pessoais do autor.

## Próximos passos

1. ~~Validar este design (nome, questões abertas 1–6).~~ **Feito — 14/08/2026.**
2. Implementar `SKILL.md` + `phases/01-operational-profile.md` + `templates/platforms/aws.md` + template do artefato 1.
3. Validar a fase 1 com um projeto real (candidato: um projeto pessoal já arrancado pelo fluxo, perfil `quase-zero` — o contraste máximo com o repertório corporativo é o melhor teste da tese).
4. Implementar fase 2 + agent `infra-cost-estimator`.
5. ~~Fases 3–4 + modo evolução~~ **Feito — 28/11/2026** (PROC-051 do fitness-agent-v2: a skill anunciava fases sem método, e o handoff só descobriu na Definition of Ready). Pendente: retroalimentar `feature-loop` com o campo "impacto de custo" no template do CHG.
