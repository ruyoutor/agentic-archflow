# Modo plataforma — a Organization e a base de cada conta

O "sistema" deste modo não é um app. É a **estrutura de contas** onde os apps moram: a Organization,
as regras que valem acima de cada conta, a auditoria de todas elas, o acesso humano, e a **base de
conta** (a identidade do pipeline, o teto de permissões e o state) que cada aplicação recebe ao nascer.

O resto da skill assume **uma conta e um repositório de aplicação**. Este modo existe porque esse
modelo quebra assim que aparece a segunda aplicação: uma conta só com stacks separadas deixa o
pipeline de uma alcançar a outra sempre que o papel de deploy tem permissão sem prefixo (`ecs:*`,
`cloudfront:*`), e o bootstrap copiado de um repo para outro deriva na primeira correção.

## Quando entra

- O `CHG-NNN` pede conta nova, mudança de conta, regra acima da conta, auditoria da Organization ou
  acesso humano entre contas.
- O repositório alvo é de **plataforma**: não tem app. O passo 7 da ativação ("existe sistema para pôr
  em produção?") **não se aplica**. Quem o consome são os repositórios das aplicações.
- A primeira volta costuma ser **greenfield de plataforma com migração**: já existe uma base de
  aplicação numa conta (muitas vezes a management account, porque era a única), e ela precisa sair
  de lá.

As fases greenfield 1–4 e o modo evolução continuam valendo como repertório. Este arquivo diz o que
muda.

## Contratos do modo

- **Três tipos de raiz Terraform no repo de plataforma**, cada uma com seu state:
  - `management/` — governança: configuração da Organization, OUs, contas, SCPs, trilha da
    Organization, acesso humano (Identity Center), budgets consolidados quando houver;
  - `modules/account-baseline/` — a base de uma conta, **parametrizada** (nada de nome de app ou
    ambiente escrito à mão);
  - `accounts/<app>-<env>/` — uma raiz por conta, que só instancia o baseline com os valores dela.
  O repositório de cada aplicação fica **só com o workload** dela.
- **Tudo neste repo é aplicado pelo humano, localmente.** É a exceção da 3.0 (bootstrap) estendida:
  nenhum pipeline assume papel na management account, e nenhum pipeline de aplicação lê este repo.
  Perfil administrativo de curta duração do Identity Center, **nunca root**, conta conferida por ID
  antes de todo `apply` (máquina com perfis de outras organizações é o cenário normal).
- **Repositório privado.** Ele tem IDs de conta, ARNs e a forma das defesas.
- **Card que atravessa repositórios.** O `CHG-NNN` vive no board de onde veio, quase sempre o do app
  que motivou a mudança. O trabalho acontece no repo de plataforma, e o repo do app costuma mudar
  também: o ARN do papel no workflow, a saída do bootstrap antigo, o ADR. Regras:
  - a seção 7 do CHG nomeia **os dois repos** e o que muda em cada um;
  - o repo de plataforma tem o seu próprio `docs/infra/` (perfil, ADR, build-log, convenções);
  - o ADR do app revisa só as decisões que eram dele, como "em que conta eu moro", e aponta para o
    ADR da plataforma;
  - a aterrissagem commita nos dois, e o footprint lista os dois.
- **Custo continua sendo força de primeira classe.** Conta-membro, OU e SCP não são cobradas, e por
  isso mesmo a conta da fatia tende a ser esquecida. Ela mora nos detalhes: duas trilhas convivendo,
  versões retidas por Object Lock, budgets acima da franquia, chave KMS de serviço gerenciado. O delta
  passa pelo `infra-cost-estimator` como em qualquer E1.

## Artefatos do repo de plataforma

Mesmos nomes do modo app, conteúdo de plataforma:

| Artefato | Conteúdo |
|---|---|
| `docs/infra/01-operational-profile.md` | **Inventário da Organization**: contas, para que serve cada uma, aplicações e ambientes previstos, regiões em uso, quem acessa o quê, o que já existe de trilha/OIDC/state/SCP, gasto atual por conta. Fatos com data |
| `docs/infra/02-topology.md` | **ADR da Organization**: layout de contas e OUs, cada guarda-corpo, a auditoria, o acesso humano, o que entra no baseline, a conta mensal e os riscos aceitos |
| `docs/infra/03-build-log.md` | quem aplicou o quê, com qual perfil, em qual conta, quando; as provas de cada guarda-corpo |
| `docs/infra/04-convencoes-de-infra.md` | o que esta Organization ensinou. Leitura obrigatória do E0 da próxima fatia |

## P0 — Inventário e pré-voo (somente leitura)

Antes de desenhar, **leia a Organization**. Os docs dizem o que alguém achou que existia; a conta diz
o que existe.

1. **Conta e credencial certas.** `sts get-caller-identity` confere o ID da management account e o
   papel (permission set administrativo, não root).
2. **A Organization:**
   - o conjunto de recursos (`describe-organization`): "all features" é pré-requisito de SCP;
   - os tipos de policy habilitados na raiz (`list-roots`);
   - as OUs e as contas, com o e-mail de cada uma **só como existência, nunca copiado para o repo**;
   - as SCPs existentes e onde estão anexadas.
3. **Auditoria:** todas as trilhas (`describe-trails` em cada região usada), qual é de organização,
   onde gravam, se estão gravando (`get-trail-status`).
4. **Identidades que atravessam contas:**
   - os provedores OIDC e **quem os usa** (eventos `AssumeRoleWithWebIdentity` na trilha, pelos 90
     dias que a busca alcança);
   - os papéis de deploy e as suas confianças;
   - o `OrganizationAccountAccessRole` das contas-membro, e se ainda existe.
5. **Acesso humano:** a instância do Identity Center, os permission sets e as atribuições por conta.
6. **States:** os buckets de state e os locks, e qual raiz Terraform escreve em cada um.

Tudo entra no `01` com data. Recurso preexistente que a fatia vai tocar é **fato do mundo**: vale a
regra do passo 3 da ativação, e importar ou deixar de fora é decisão registrada.

## P1 — Desenho (ADR da Organization, checkpoint duplo)

O checkpoint é o mesmo da fase 2: *"o desenho está certo?"* **e** *"essa conta é aceitável?"*.

### 1. Layout de contas

- **Uma conta por aplicação e ambiente.** O ambiente de testes de uma aplicação é outra conta, não
  outro prefixo.
- **A management account fica só com governança.** Workload nela é desvio registrado com data de
  saída, nunca "temporário". Duas razões: as SCPs **não se aplicam** à management account, e quem
  compromete o pipeline dela compromete a Organization inteira.
- **OU existe para anexar política.** Crie uma OU quando um grupo de contas recebe um conjunto de
  regras diferente. Hierarquia sem SCP diferente é superdesenho. Para um dono com poucas aplicações,
  uma OU de workloads costuma bastar.
- **Fechar uma conta é praticamente irreversível**, e o comportamento do provider ao remover a conta
  do código (só sai da Organization × fecha) depende de um argumento. Confira na doc viva do provider
  e trate a conta como recurso de `prevent_destroy`, com remoção por confirmação dupla.

### 2. Guarda-corpos acima da conta (SCP)

Para **cada** regra, o ADR registra:
- o risco concreto;
- o que o serviço **já garante** sem SCP;
- a intenção da negação;
- a exceção;
- onde a regra é anexada;
- **como provar** que ela nega.

Antes de escrever, quatro fatos que mudam o desenho (confirme na documentação viva da AWS, com data):
- SCP **filtra, nunca concede**. Uma permissão só existe se a policy do papel a dá **e** nenhuma SCP
  a nega.
- SCP não alcança a **management account** nem os **papéis vinculados a serviço**.
- Há limite de tamanho e de quantidade de SCPs por alvo. Consulte o valor vigente e desenhe dentro
  dele: juntar regras num documento só é o normal.
- Proteções que o serviço já dá não precisam de SCP, e escrever uma assim é ruído. Exemplo: a trilha
  da Organization não pode ser alterada a partir das contas-membro. Verifique cada caso e registre.

O repertório típico, para uma conta de aplicação com pipeline por OIDC:

| Guarda-corpo | O que impede | Cuidado |
|---|---|---|
| **Região** | Recursos fora das regiões aprovadas | Serviços globais (IAM, STS, Organizations, CloudFront, Route 53, suporte, billing) precisam ficar de fora da negação, ou a conta para de funcionar. Use a lista de exclusões da doc vigente, não de memória |
| **Auditoria** | Parar, apagar ou alterar trilhas e o bucket de log | Verifique o que já é imune por ser trilha da Organization; a SCP cobre o resto (trilha local, configurações do bucket) |
| **Criação e alteração de papéis** | Pipeline comprometido criar um papel que confia em conta externa, ou em outra branch, e ganhar acesso persistente | O teto de permissões limita o que o papel **faz**, não **quem o assume**. A defesa exige o teto em todo papel criado **e** proíbe tocar o papel do pipeline e o provedor OIDC. Restringir o principal da confiança depende das chaves de condição que o IAM oferece hoje para isso, então consulte a doc. Se não houver chave que cubra o caso, reserve um caminho IAM para papéis criados pela plataforma e registre o risco residual |
| **A própria base** | O pipeline alterar o seu próprio papel, a confiança dele, o OIDC, o teto ou a policy do bucket de state | Sem esta regra, o pipeline remove as outras amarras de dentro |
| **Dado** | Apagar histórico sem `DeleteObjectVersion`, por exemplo suspendendo o versionamento ou criando lifecycle de expiração em bucket de dado | Escopo por prefixo de bucket de dado, para não travar o bucket de artefato que expira de propósito |
| **Acesso da root da conta-membro** | Uso da root da conta-membro | Verifique se a Organization oferece gestão centralizada da root das contas-membro (remoção das credenciais). Se oferecer, prefira-a: é mais forte que uma SCP e dispensa e-mail e MFA guardados |

**A exceção é parte do desenho, não buraco.** Toda negação precisa de um caminho para a plataforma
continuar operando: o papel que aplica o baseline, ou um caminho IAM reservado. Escolha um principal
que **não** seja o que um atacante usaria primeiro. O `OrganizationAccountAccessRole` com
`AdministratorAccess`, por exemplo, é o alvo óbvio. Exceção larga demais anula a regra; exceção que
falta trava a própria plataforma.

### 3. Auditoria da Organization

- **Uma trilha da Organization**, criada na management account ou numa conta de administração
  delegada. Ela substitui as trilhas por conta, então a cópia de eventos de gestão continua uma só.
  Confira a franquia vigente.
- **Onde grava:**
  - o default corporativo é uma conta dedicada de log;
  - para um dono só, um bucket na management account com bloqueio contra apagamento é o meio-termo;
  - registre a escolha e o trade-off.
- **Bloqueio contra apagamento:**
  - o modo governança impede o administrador comum e deixa uma saída para quem tem a permissão
    especial;
  - o modo compliance não tem saída nem para a root: retenção errada não volta;
  - a retenção acompanha a expiração do lifecycle;
  - o custo das versões retidas entra na conta.
- **Migração sem buraco:** a trilha nova nasce e **prova que grava** em todas as contas antes de a
  antiga ser desligada. A janela em que as duas convivem custa uma cópia extra dos eventos. É barato
  e intencional, e vai na conta da fatia.

### 4. Acesso humano

- **Permission sets por função**, atribuídos por conta. O nome do perfil local diz em que conta ele
  entra: um nome reaproveitado de conta para conta é o caminho para o `apply` na conta errada.
- **Root:** nunca para rotina, em nenhuma conta. Liste o que só a root faz e registre cada uso no
  build-log.
- **E-mail da root da conta-membro:**
  - é obrigatório e único por conta, e vira login;
  - entra no Terraform por variável preenchida fora do repo (ambiente ou `tfvars` gitignored);
  - o build-log registra que foi preenchido, nunca o valor.

### 5. A base de conta (o módulo)

**Entra:**
- provedor OIDC do CI;
- papel de deploy com confiança restrita ao repo e à branch de produção, no formato de `sub` que o
  provedor emite **para aquele repo** (pré-voo da 3.0);
- policy do papel por prefixo derivado de `app` e `environment`;
- teto de permissões dos papéis de runtime;
- bucket de state da própria conta.

**Não entra:**
- trilha (é da Organization);
- budget (é da governança, ou da fase 4 do app);
- workload.

**Entradas e saídas.** Entradas: `app`, `environment`, a identidade do repo no formato do `sub`,
branches permitidas e regiões permitidas. Saídas: o ARN do papel de deploy, o bucket de state e o ID
da conta, que o repo do app consome.

**Como a raiz da conta alcança a conta-membro.** Pelo papel que a Organization cria na conta nova, ou
por um permission set atribuído a ela. Decida e registre. O papel criado pela Organization costuma
ter poder total e ser pouco vigiado: se ficar, entra nas exceções e nos alarmes; se sair, saia
depois que o acesso por permission set estiver provado.

### 6. Conta mensal

Recurso a recurso, pelo `infra-cost-estimator`, com o cenário de migração (duas trilhas convivendo)
separado do regime permanente. Linhas que não custam nada entram com zero e fonte. A conta zerada
também precisa de fonte.

## P2 — Construção: a ordem é parte do método

Cada passo tem o ciclo da fase 3: plan na íntegra → Infracost → confirmação nomeada → `apply` pelo
humano → smoke → build-log.

1. **`management/`, primeiro sem SCP.** Configuração da Organization, OU, conta nova
   (`prevent_destroy`), trilha da Organization e permission sets.
   *Smoke:* o dono entra na conta nova pelo perfil novo, e a trilha da Organization mostra eventos da
   conta nova e da management account.
2. **`accounts/<app>-<env>/`.** O baseline aplicado na conta nova, com o state começando local e
   migrado para o bucket que ele mesmo criou, como na 3.0.
   *Smoke:* `plan` vazio; o pipeline do app, a partir da branch de produção, assume o papel **nesta
   conta** (o registro da execução mostra o ID dela); outra branch é negada.
3. **SCPs por último, anexadas à OU, nunca à raiz na primeira volta.** Se vierem antes do baseline, a
   regra de criação de papéis pode impedir o próprio baseline de nascer. Anexadas à raiz, um erro
   alcança todas as contas de uma vez.
   *Smoke:* ver "Prova dos guarda-corpos".
4. **Migração**, quando há base numa conta antiga: ver P3.

Se a fatia passar de três destes passos, ou somar migração a mais de uma conta, recomende quebrar no
backlog.

## P3 — Migração de base entre contas

A ordem não se negocia: **criar → provar → trocar o consumidor → desmontar a origem.** Cada seta é
um checkpoint.

1. **Criar e provar** a base nova (P2, passos 1–3), com a origem intacta.
2. **Trocar o consumidor:** o repo do app passa a apontar para o papel novo (workflow, saídas
   consumidas, ADR). Essa mudança é footprint da fatia e entra no commit da aterrissagem.
   *Smoke:* o run na branch de produção mostra a conta nova.
3. **Desmontar a origem.** Recurso a recurso, com o state antigo à mão:
   - **com `prevent_destroy`:** o commit que tira o bloqueio é separado e apresentado. O `destroy`
     tem confirmação dupla;
   - **com dado:** state, logs de auditoria. Exporte e verifique antes, **ou** retire do state sem
     destruir (`removed { lifecycle { destroy = false } }`, conforme a versão do Terraform) e deixe o
     lifecycle expirar. Logs de auditoria antigos **não** se apagam por pressa: a retenção era o
     ponto;
   - **preexistente ou compartilhado:** recurso importado, OIDC de antes da fatia. Confira os
     consumidores na trilha. Sem consumidor, destrua ou retire do state, por decisão registrada. Com
     consumidor, fica, e a fatia sai do state dele;
   - **a raiz antiga no repo do app** sai na mesma fatia, e o state antigo é arquivado.
4. **Preservação:** `plan` vazio em todas as raízes (management, cada conta, workload do app), e a
   trilha sem janela descoberta entre a antiga e a nova.

## Prova dos guarda-corpos (é o que o aceite vai pedir)

- **Negação por tentativa real** a partir de uma identidade da conta-membro, uma por regra. Use
  operação inofensiva ou recurso descartável. Registre o comando e a mensagem de erro: ela diz que
  tipo de policy negou, e "negado pela SCP" é diferente de "negado porque o papel não tinha a
  permissão". Só a primeira prova a regra.
- **O caminho legítimo continua aberto**, provado também: o pipeline ainda cria um papel **com** o
  teto, e ainda opera na região permitida. Guarda-corpo que bloqueia o uso legítimo só aparece no
  teste positivo, e costuma aparecer no meio da fatia seguinte.
- **O simulador de políticas é auxiliar, nunca prova.** O que ele considera da Organization depende
  do contexto da chamada; a tentativa real não depende.
- A tentativa usa a mesma identidade que um atacante teria: o papel de deploy, ou um papel
  administrativo da conta-membro. Uma identidade que a exceção libera não prova nada.

## Anti-padrões

- **SCP na raiz da Organization na primeira volta.** Um erro alcança todas as contas de uma vez,
  inclusive o acesso para consertá-lo.
- **SCP antes do baseline.** A regra de criação de papéis impede o próprio baseline de nascer.
- **Desligar a trilha antiga antes de provar a nova.** É uma janela sem auditoria, justo durante a
  migração.
- **Workload "temporário" na management account.** Nenhuma SCP o protege.
- **O papel da Organization como acesso diário.** Poder total, pouco vigiado e o primeiro alvo.
- **E-mail da root, ID de conta ou forma das defesas em repositório público.**
- **Baseline copiado em vez de instanciado.** A segunda conta deriva na primeira correção da
  primeira.
- **Pipeline aplicando na management account.** O pipeline não cria o papel que assume. Aqui o
  problema é maior: o papel que ele assume administra a Organization.
