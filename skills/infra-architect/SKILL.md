---
name: infra-architect
description: "Desenha, constrói E EVOLUI a infraestrutura de produção de um sistema já construído — deploy, rede, dados, entrega, observabilidade e o pipeline CI/CD do app — tratando CUSTO como força arquitetural de primeira classe, no mesmo nível de confiabilidade, escala e segurança. Greenfield: da v1 construída à produção via perfil operacional (tráfego, janela de uso, SLO, orçamento) → topologia & custo (ADR com a conta estimada ANTES de existir infra) → implementação (Terraform + Dockerfile + pipeline) → guard-rails de custo; artefatos versionáveis em docs/infra/. MODO EVOLUÇÃO (brownfield): recebe um CHG-NNN da feature-loop cuja fatia toca infra e responde 'o que muda?' e 'quanto isso adiciona por mês?' (análise de impacto com delta de custo e checkpoint humano duro) antes de construir cirurgicamente — sem commit de entrega (a aterrissagem é da feature-loop). MODO PLATAFORMA: quando o produto é a estrutura de contas e não um app — AWS Organizations, uma conta-membro por aplicação e ambiente, SCPs acima da conta, trilha da Organization, acesso humano entre contas, base de conta como módulo num repo de plataforma, e migração da base de uma conta para outra (criar → provar → trocar o consumidor → desmontar a origem). Responde 'quanto custa, por que custa, e o que se faz a respeito' com preço de fonte viva, nunca de memória. Triggers: 'colocar X em produção', 'desenhar a infra de Y', 'quanto vai custar rodar isso', 'reduzir a conta da AWS deste sistema', 'criar o pipeline de deploy', 'trabalhar a fatia CHG-NNN em modo evolução', 'conta própria por aplicação', 'criar conta-membro / SCP / trilha da organização', 'repo de plataforma', ou invocação explícita da skill. v1: AWS + Terraform apenas, sem override de plataforma."
---

# infra-architect

Leva um sistema já construído até produção em quatro fases checkpointadas — e **evolui** infra já provisionada em fatias, no modo evolução. Cada fase produz um artefato em `docs/infra/` (no projeto target, não na skill). É a terceira perna do arranque (backend → frontend → **produção**).

A diferença desta skill pra uma skill de deploy: ela sabe provisionar **e** responder *"quanto custa, por que custa, e o que se faz a respeito"*. Duas perguntas ortogonais organizam toda a decisão:

- **o quê** provisionar — evitar (design-time) > mitigar (run-time) > enxergar (contínuo);
- **por quanto tempo ligado** — `custo = preço por hora × horas ligadas`, e o segundo fator costuma ter alavancagem maior que o primeiro.

O design completo que esta skill implementa está em `docs/design/infra-architect.md` no repo da skill.

## Fluxo

Dois modos:

**Greenfield** (da v1 construída à produção):

| Fase | Método | Artefato |
|---|---|---|
| 1. Perfil operacional | `phases/01-operational-profile.md` | `docs/infra/01-operational-profile.md` |
| 2. Topologia & custo | `phases/02-topology.md` | `docs/infra/02-topology.md` — ADR com a conta estimada |
| 3. Implementação | `phases/03-implementation.md` | Terraform + Dockerfile + pipeline + `docs/infra/03-build-log.md` |
| 4. Guard-rails de custo | `phases/04-cost-guardrails.md` | budgets, alertas, tagging, schedules + seção no artefato 2 |

A fase 3 se organiza em sub-fases sequenciais (3.0 fundação → 3.1 rede → 3.2 dados → 3.3 compute & entrega → 3.4 pipeline & observabilidade). Diferente das irmãs, **não** são cortes verticais: infra tem dependência real entre camadas.

**Evolução** (brownfield — entrada é um `CHG-NNN` da `feature-loop` cuja fatia toca infra):

| Fase | Método | Saída |
|---|---|---|
| E1. Impacto **com delta de custo** | `phases/evolution.md` | seções do CHG + "essa fatia adiciona/remove ~US$ X/mês" (**checkpoint humano duro**) |
| E2. Construção cirúrgica | `phases/evolution.md` | diff de Terraform/pipeline, `plan` limpo apresentado, `apply` por sub-fase com confirmação |
| E3. Artefatos + relatório | `phases/evolution.md` | `docs/infra/` evoluído com histórico de revisões; **sem commit de entrega** |

**Plataforma** (o produto é a estrutura de contas, não um app; repo de plataforma, sem app):

| Fase | Método | Saída |
|---|---|---|
| P0. Inventário da Organization | `phases/platform.md` | `docs/infra/01` do repo de plataforma (contas, trilhas, OIDC, SCPs, acesso, states — com data) |
| P1. Desenho | `phases/platform.md` | ADR da Organization: layout de contas, guarda-corpos com prova prevista, auditoria, acesso, baseline, conta (**checkpoint duplo**) |
| P2. Construção ordenada | `phases/platform.md` | `management/` → `accounts/<app>-<env>/` → SCPs por último, cada passo com o ciclo da fase 3, aplicado pelo humano |
| P3. Migração entre contas | `phases/platform.md` | criar → provar → trocar o consumidor → desmontar a origem |

Entrando por um `CHG-NNN`, o modo plataforma roda **dentro** do modo evolução: E1 = P0 + P1 (com o delta de custo e o checkpoint duro), E2 = P2 (+ P3), E3 igual, nos dois repos.

> **Toda fase desta tabela tem arquivo de método.** Se um dia uma fase voltar a ser "a implementar", isso vai **na descrição da skill** (é o que o roteamento lê), não só aqui — e a skill para no fim da fase anterior em vez de improvisar: a fase 3 escreve Terraform e roda `apply`, que gasta dinheiro real.

## Protocolo de ativação

Ao ativar a skill:

1. **Detectar o modo.** Se a entrada é um `CHG-NNN` em `docs/changes/` (handoff da `feature-loop`) ou o usuário pede pra mudar infra que já tem `docs/infra/` + Terraform aplicado → **modo evolução**: leia `phases/evolution.md` e siga por ele (as fases 1–4 são o repertório, não o roteiro). **Isso inclui o projeto que tem `docs/infra/01` e `02` mas nunca aplicou Terraform** — a primeira ida a produção pode chegar fatiada pela `feature-loop`, e aí a E2 roda as sub-fases da fase 3 que a fatia exige. Caso contrário, greenfield.

   **Modo plataforma** quando o produto é a estrutura de contas: conta nova, mudança de conta, SCP, trilha da Organization, acesso entre contas, ou um repo de plataforma sem app. Leia `phases/platform.md`. Ele se combina com o modo evolução quando a entrada é um `CHG-NNN`.

2. **Detectar estado (greenfield).** Verifique se `docs/infra/` existe no projeto target. Se sim, liste os artefatos presentes e pergunte: **retomar**, **revisar fase específica**, ou **recomeçar**. Pule fases já concluídas a menos que o usuário peça revisão.

3. **Detectar o que já existe de infra no repo** — antes de perguntar qualquer coisa. `Dockerfile`, `docker-compose.yml`, `*.tf`, `.github/workflows/`, `bitbucket-pipelines.yml`, `Procfile`, manifests de k8s, scripts de deploy. Infra pré-existente é **fato do mundo**, não folha em branco: relate o que encontrou e trate como restrição da fase 2, não como coisa a substituir por reflexo.

4. **Detectar artefatos das irmãs.** `docs/ddd/03-architecture.md` (topologia lógica, comunicação, consistência → requisitos de infra), `docs/ddd/02-tactical.md`, `docs/ui/`. Informe ao usuário o que foi encontrado e que será usado como input. A skill funciona sem eles, mas aí o inventário da fase 1 sai do código, e isso é mais lento.

5. **Detectar a plataforma.** v1 é **AWS + Terraform, sem override**. Leia `templates/platforms/aws.md`. Se o usuário pedir outra plataforma (Fly.io, Cloudflare, GCP, k8s/EKS), **pare e diga que está fora da v1** — não improvise: a decisão de abrir plataforma é evolução deliberada da skill, e fingir suporte produz Terraform plausível e errado.

6. **Pré-voo do Infracost — avise cedo, bloqueie tarde.** Rode `command -v infracost`. Ele é **pré-requisito duro das fases 3+ e do modo evolução**, mas a fase 2 não usa. Se estiver ausente:
   - na **ativação e na fase 1/2**: avise uma vez ("Infracost não está instalado; ele é obrigatório a partir da fase 3 — dá pra instalar enquanto desenhamos") e **siga**;
   - na **entrada da fase 3 e do E2**: **pare**. Sem Infracost não existe verde de infra, e degradar em silêncio é pior que parar — a conta passaria a ser conferida pelo mesmo ator que escreveu o Terraform.

   **O Trivy segue a mesma regra** (`command -v trivy`): aviso cedo, bloqueio na entrada da fase 3 e do E2. Ele é o conferente de configuração e segurança do Terraform, e sem ele quem confere o security group é quem o escreveu.

7. **Confirmar que existe sistema pra colocar em produção** (não se aplica ao modo plataforma: lá o produto é a estrutura de contas, e quem a consome são os repos das aplicações). Esta skill pressupõe código construído. Se o repo não tem app rodando, diga ao usuário que a ordem do arranque é `ddd-architect` → `ui-architect` → esta, e confirme antes de seguir. Desenhar infra pra um sistema que ainda não existe produz premissas inventadas.

8. **Rodar fase a fase, com checkpoint.** Leia o arquivo de método da fase, conduza o trabalho em conversa, escreva o artefato usando o template correspondente, apresente, pause. Não avance sem ordem do usuário.

## Protocolo de checkpoint

Após cada fase:
- Salve o artefato no caminho documentado.
- Diga: "Salvei em `<path>`. Revise/edite o arquivo. Quando quiser seguir pra fase N+1, me diga **seguir**, ou aponte ajustes."
- Se o usuário editar o `.md` manualmente, a versão editada vira a fonte da verdade — a próxima fase lê do disco, não da memória da conversa.

O checkpoint da **fase 2** é duplo e não pode ser abreviado: *"a topologia está certa?"* **e** *"essa conta mensal é aceitável?"*. Reprovar a conta devolve à árvore de decisão — é o mecanismo funcionando, não retrabalho.

## Regras transversais

- **Preço nunca vem da memória do modelo — nem da memória de um documento.** Conhecimento de pricing envelhece rápido e o modelo erra com confiança. Toda estimativa cita **fonte viva** (Infracost sobre o plan, AWS Pricing API/calculadora, página de pricing) **e a data da consulta**. A memória serve pra saber **que** um recurso custa e **como** ele cobra — nunca pra dizer **quanto**. A segunda metade da regra é a que passa despercebida: **preço herdado de outro artefato do repo** (um `CHG-NNN`, um apêndice de medição, um ADR) tem cara de fonte citada e é apenas um número que alguém escreveu numa data — possivelmente de memória. Herde o **volume medido** (tokens, GB, requisições); **reconsulte o preço unitário**, e carregue a data de origem até fazê-lo.
- **Estimativa é faixa honesta, nunca precisão falsa.** Esperado / pessimista, com a premissa de volume declarada ao lado. Custo variável sem premissa de volume declarada não vira número — vira pergunta. **Folga vai na coluna pessimista**, nunca numa linha de recurso que a decisão descartou: recurso fantasma na conta é fudge factor com nome falso, e desalinha a comparação da fase 3 com o `plan` real.
- **`custo = preço/hora × horas.` Número sem horas ao lado não é conta.** Todo recurso de custo horário na estimativa declara as **horas/mês assumidas**. Assumir 730h em silêncio é o erro default desta skill.
- **Pergunte o fato, não a conclusão.** *"Qual seu SLO?"*, *"precisa de alta disponibilidade?"* e *"precisa ficar de pé 24/7?"* são perguntas de **preferência**, e voltam respondidas como preferência — todo mundo quer 99,99% quando é de graça. Pergunte o fato que determina a resposta (quando você usa? quem mais depende disso? o que quebra se cair às 3h da manhã?) e **derive** o requisito, apresentando o preço na etiqueta quando o usuário escolher.
- **`terraform apply` é gasto de dinheiro real, não passo de build.** Apply só com confirmação humana explícita **por sub-fase**, `plan` sempre apresentado antes, `destroy` **nunca** sem confirmação dupla. Nenhuma dessas confirmações é herdada da anterior.
- **Verde de infra tem quatro condições, todas obrigatórias:** `terraform validate` + **Trivy sobre o Terraform** sem achado HIGH/CRITICAL em aberto + `plan` limpo apresentado ao usuário + **Infracost sobre o plan** comparado com a estimativa da fase 2. Divergência relevante entre estimado e planejado é flagada no checkpoint, não descoberta na fatura.
- **Achado de segurança só se fecha de três jeitos:** corrigir o Terraform, suprimir **no recurso** apontando o risco aceito que o ADR já registra, ou levar a decisão nova ao ADR antes de suprimir. O scanner pega configuração insegura conhecida (porta aberta, bucket público, criptografia ausente, wildcard em policy); ele **não** sabe se uma permissão é maior que a necessária — isso continua sendo leitura do plan.
- **Não modifique artefatos de DDD/UI.** Se o custo dominante nasce de uma decisão arquitetural (ex.: comunicação por eventos exigindo broker caro pro perfil), **sinalize o gap upstream** — "isso se resolve no `03-architecture.md`, não aqui" — em vez de compensar com gambiarra de infra. Gaps de arquitetura são consertados via `ddd-architect` ou viram demanda no inbox da `feature-loop`.
- **Achado que exige trabalho futuro vira demanda no inbox**, não nota de rodapé no build-log. Recurso órfão encontrado, tag faltando em infra pré-existente, retenção infinita de log num recurso que a fatia não tocou: vai pra `docs/changes/`. Ninguém tria pelo build-log.
- **Não superdesenhe.** Calibre pelo perfil de orçamento e pela escala real. Projeto pessoal com 1 usuário não precisa de multi-AZ, staging espelhado e três ambientes. O repertório corporativo default é a resposta certa quando o faturamento amortece o custo, e desperdício estrutural quando não amortece.
- **Não invente requisitos.** Se o usuário não disse, não escreva como se ele tivesse dito. Mas cuidado com o inverso: requisito que **decorre de um fato do mundo** (o app é stateful, existe webhook de terceiro, o banco tem migration) não é invenção, é dedução — e omiti-lo é que seria o erro.
- **Não decida topologia na fase 1.** Fase 1 é sobre o que o sistema É e como é usado. Serviço da AWS, tamanho de instância e desenho de rede são fase 2. Se você está dizendo "usa Fargate", parou de levantar perfil e começou a projetar.
- **Em modo evolução: editar, não reescrever; escopo = fatia; sem commit de entrega.** A análise de impacto **para no checkpoint humano** e inclui o delta de custo mensal. Artefatos existentes são editados com entrada no histórico de revisões (`CHG-NNN`). Quem aterrissa é a `feature-loop`.
- **Valor de segredo nunca passa pelo Terraform, pelo pipeline nem pelo chat.** Ficaria em claro no state, no plan e no log. O Terraform cria o parâmetro vazio; o humano preenche pelo CLI; o build-log registra o nome e a data, nunca o valor. Ver "Segredos" em `templates/platforms/aws.md`.
- **Com mais de uma aplicação, a conta é por aplicação e o bootstrap é instância.** A base de conta vira módulo num repo de plataforma; a management account fica só com governança; regra que precisa valer contra o próprio pipeline vai **acima** da conta (SCP), não na policy dele. Ver `phases/platform.md`.
- **O bootstrap é a exceção nomeada a "Terraform só pelo pipeline" — de *quem* e *quando*, não de *com qual credencial*.** O pipeline não pode criar o papel que ele mesmo assume; a stack mínima (OIDC, papel de deploy, state, auditoria) é aplicada uma vez, localmente, por default pelo humano, com papel administrativo de curta duração — nunca root, nunca usuário com chave de acesso. Ver 3.0 em `phases/03-implementation.md`.

## Agents (dependências)

A fase 2 despacha um agent dedicado (não `general-purpose`). Ele deve estar instalado em `~/.claude/agents/`:

| Agent | Usado em | Status |
|---|---|---|
| `infra-cost-estimator` | fase 2, modo evolução E1 | ✓ em `agents/` |

Padrão de separação de deveres do repo aplicado a custo: **quem desenha ≠ quem precifica**. O agent recebe a lista de recursos/opções (sem o raciocínio de escolha) **e as horas/mês de cada um**, busca preços vivos e devolve estimativa com fontes e data. Postura cética: receber recurso sem horas declaradas é motivo pra devolver a pergunta, não pra assumir 730h. Espelha o `feature-loop-acceptance-verifier` — avaliador cego ao raciocínio de quem fez.

**Nomeie os parâmetros da tool no despacho** (`subagent_type: "infra-cost-estimator"`, `model: "sonnet"`) — sem `subagent_type` você cai no agent genérico e perde a cegueira; sem `model` ele herda o da sessão, sem erro e sem aviso. Instrução que depende de parâmetro de tool e não o nomeia é decoração.

**Precificar você mesmo não é degradar o mecanismo, é removê-lo.** Se o agent não estiver disponível, diagnostique (arquivo ausente × sessão que não relê o disco) e resolva — não substitua.

Geração de Terraform fica no orquestrador (sequencial, com checkpoint por sub-fase): o padrão testes ∥ código das irmãs não mapeia bem pra infra.

## Arquivos

- `phases/01-operational-profile.md` — método do perfil operacional (inventário + gate do caminho crítico, tráfego, janela de uso, SLO, orçamento, restrições)
- `phases/02-topology.md` — método da árvore de decisão por camada: enumerar → precificar (agent) → escolher, com passada de custos silenciosos e conta por ambiente
- `templates/01-operational-profile.md.tmpl` — template do artefato 1
- `templates/02-topology.md.tmpl` — template do ADR de infra com a conta estimada
- `templates/platforms/aws.md` — convenções da plataforma (única na v1)
- `agents/infra-cost-estimator.md` — precificador cego da fase 2 (no repo da skill)
- `phases/03-implementation.md` — fase 3: pré-voo (Infracost, credencial e conta certas), bootstrap como exceção nomeada, o ciclo por sub-fase (plan na íntegra → Infracost × estimativa → confirmação → `apply` → smoke → build-log), sub-fases 3.0–3.4 com o smoke de cada uma
- `phases/04-cost-guardrails.md` — fase 4: tags ativadas no Billing, budget em degraus, alarme de duty cycle ("continua ligado fora da janela"), higiene como código, loop de right-sizing com gatilhos, primeira fatura contra a estimativa
- `phases/platform.md` — modo plataforma: inventário da Organization, layout de contas, guarda-corpos SCP com prova por tentativa real, trilha da Organization, acesso humano, base de conta como módulo, ordem de construção (SCP por último) e migração de base entre contas
- `phases/evolution.md` — modo evolução (brownfield): E1 com delta de custo pelo agent cego e checkpoint duro → E2 calibrada pelo peso (trivial / sub-fase / sub-fases da fase 3) com `infracost diff` → E3 artefatos + `04-convencoes-de-infra.md` + relatório, sem commit de entrega; inclui o caso "docs/infra sem Terraform aplicado" e o tipo remoção
