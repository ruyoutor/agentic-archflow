# Plataforma: AWS + Terraform

> Convenções da plataforma — **única na v1** da skill. Isto é *como se escreve* a infra;
> *o que se provisiona* é decisão da fase 2, tomada com a conta à vista.
>
> **Este arquivo não contém preços.** Preço vem de fonte viva com data (Infracost / Pricing API /
> página de pricing), nunca de arquivo versionado que envelhece em silêncio. O que está aqui é
> **modelo de custo** (fixo vs elástico, o que continua cobrando parado) — esse, sim, é estável.

## Layout do projeto

```
<project>/
├── infra/
│   ├── modules/                  # módulos locais, um por capacidade
│   │   ├── network/
│   │   ├── data/
│   │   ├── compute/
│   │   └── observability/
│   ├── envs/
│   │   ├── prod/
│   │   │   ├── main.tf            # composição dos módulos
│   │   │   ├── backend.tf         # state remoto DESTE ambiente
│   │   │   ├── variables.tf
│   │   │   └── terraform.tfvars
│   │   └── dev/                   # topologia PRÓPRIA, não cópia de prod
│   └── infracost-usage.yml        # premissas de volume da fase 1 (ver "Verde de infra")
├── Dockerfile
└── .github/workflows/ | bitbucket-pipelines.yml
```

**Um diretório por ambiente, com state próprio** — não workspaces. Workspace compartilha código e
esconde divergência de topologia; e a fase 2 parte do princípio de que não-prod **é** diferente de
prod. Ambiente que não existe não tem diretório (não crie `staging/` "por via das dúvidas": diretório
vazio vira `apply` acidental).

## State remoto

- Bucket S3 dedicado, versionamento ligado, acesso público bloqueado, criptografia habilitada.
- **Lock:** Terraform ≥ 1.10 usa lock nativo no S3 (`use_lockfile = true`) — sem tabela DynamoDB. Em versões anteriores, tabela DynamoDB de lock. Confira a versão antes de escolher; não copie o padrão antigo por reflexo.
- O bucket de state é **bootstrap**: criado antes de tudo, e a sua criação é o único ponto onde `apply` roda sem state prévio. Documente-o no build-log.

## Tagging (obrigatório)

Não se mitiga o que não se atribui: **sem tag, não há Cost Explorer por projeto.** Use
`default_tags` no provider, para não depender de disciplina recurso a recurso:

```hcl
provider "aws" {
  region = var.region
  default_tags {
    tags = {
      Project     = var.project
      Environment = var.environment   # prod | dev | staging
      Layer       = var.layer         # network | data | compute | delivery | observability
      ManagedBy   = "terraform"
    }
  }
}
```

Ative as tags como **cost allocation tags** no Billing console — tag existente que não foi ativada lá
não aparece no Cost Explorer, e a descoberta disso costuma acontecer um mês depois. É passo da fase 4,
não do Terraform.

**Naming:** `<project>-<env>-<recurso>` (`treino-prod-api`, `treino-dev-db`). Previsível ganha de
criativo: nome é o que você vai procurar no console às 23h.

## Repertório por camada

Menu da fase 2, com **modelo de custo** e **regimes suportados**. Escolher é lá, com a conta ao lado.

| Camada | Opções | Modelo de custo | Regimes que suporta |
|---|---|---|---|
| Compute | Lambda (+ Function URL) | por invocação/GB-s | scale-to-zero real |
| | ECS Fargate | por vCPU/GB **enquanto rodando** | sempre ligado · agendado (`desired_count=0`) · sob demanda |
| | ECS Fargate **Spot** | idem, com desconto e interrupção possível | não-prod, workload tolerante |
| | App Runner | memória provisionada cobra **em idle**; CPU só ativa | sempre ligado · pausa manual (não escala a zero sozinho) |
| | EC2 | por hora de instância | sempre ligado · agendado (start/stop) |
| Dados | DynamoDB on-demand | por request + storage | scale-to-zero real |
| | RDS / Aurora provisionado | **por hora, rodando ou não** (storage cobra mesmo parado) | sempre ligado · agendado (ver armadilha dos 7 dias) |
| | Aurora Serverless v2 | por ACU-hora (mínimo pode chegar a 0 em versões/regiões recentes — **verifique, não assuma**) | scale-to-zero condicional |
| | S3 | por GB + requests | sempre disponível, custo ~proporcional ao uso |
| Rede | Sem VPC (Lambda/serviços gerenciados) | zero | — |
| | VPC com subnets públicas + SG | zero pela VPC em si | — |
| | NAT Gateway | **fixo por hora, por AZ**, + por GB processado | — |
| | VPC endpoints | gateway (S3/DynamoDB) sem custo horário; **interface cobra por hora, por AZ** | — |
| Entrega | CloudFront → origem | por request/transferência | elástico |
| | ALB / NLB | **fixo por hora, mesmo sem tráfego** | sempre ligado |
| | API Gateway | por request | scale-to-zero |
| | Route 53 | por zona/mês + queries | fixo baixo |
| Observabilidade | CloudWatch Logs | **por GB ingerido** + retenção | retenção é decisão de custo |
| | CloudWatch Metrics/Alarms | por métrica/alarme | fixo baixo |
| CI/CD | GitHub Actions / Bitbucket Pipelines | minutos do provedor do repo | — |

**TLS:** ACM na região do ALB; para CloudFront, o certificado **precisa estar em `us-east-1`**,
independentemente da região do resto.

## Implementando cada regime

- **Scale-to-zero** — Lambda, API Gateway, DynamoDB on-demand, S3+CloudFront. Sem código de schedule: a plataforma desliga sozinha. Preço: cold start.
- **Agendado** — EventBridge Scheduler disparando: `aws ecs update-service --desired-count 0|1`, `aws rds stop-db-instance|start-db-instance`, ou ASG scheduled actions. Dois schedules (liga/desliga), ambos versionados em Terraform.
- **Sob demanda** — porta de entrada barata sempre ligada (Lambda/API Gateway) que acorda o resto e responde "subindo" enquanto isso. Gatilho: abrir o app, geofence, botão. É o regime certo quando a janela é previsível **e** o cold start seria percebido pelo usuário.
- **Sempre ligado** — o default caro. Precisa de justificativa escrita na fase 2, não é o fallback silencioso.

> **Armadilha dos 7 dias:** RDS/Aurora parado **religa sozinho** após 7 dias. Sem automação de
> re-stop (EventBridge periódico), o desligamento deixa de existir sem aviso nenhum. Todo regime
> agendado sobre RDS **precisa** desse guarda.

> **Piso do sistema desligado:** desligar compute não zera a conta. Storage (EBS, RDS storage,
> snapshots, S3, ECR), NAT Gateway, ALB, EIP alocado e interface endpoints continuam correndo. A fase
> 2 declara esse piso como linha explícita.

## Organização e contas

- **Uma aplicação, uma conta — por ambiente.** Com a segunda aplicação, a conta única deixa de servir:
  o papel de deploy de uma alcança a outra sempre que alguma permissão não cabe em prefixo. Cada
  aplicação e ambiente recebe uma conta-membro da Organization.
- **A management account só governa.** Organization, acesso humano, trilha da Organization, SCPs e
  budgets consolidados. SCP não se aplica a ela, então workload ali fica sem a camada que protege
  todas as outras.
- **O que tem de valer contra o próprio pipeline vai acima da conta.** Região, auditoria,
  criação/alteração de papéis e a própria base vão em SCP, anexada a uma OU. A policy do papel de
  deploy é o que o pipeline pode fazer; a SCP é o que ninguém na conta pode fazer.
- **A base de conta é módulo, num repo de plataforma privado**, aplicado pelo humano. O repo do app
  consome as saídas (ARN do papel, bucket de state) e fica só com o workload.
- Método, ordem de construção e migração: `phases/platform.md`.

## Identidades e bootstrap

- **Humano:** papel/permission set administrativo de curta duração (Identity Center ou equivalente),
  usado só para o bootstrap e para emergência. **Nunca root; nunca usuário IAM com chave de acesso.**
  O relatório de credenciais da conta deve mostrar zero chaves de longa duração — é critério
  verificável, não boa intenção.
- **CI:** papel de deploy assumido por **OIDC**, com confiança restrita a `repo:<org>/<repo>` **e**
  ao branch de produção (`ref:refs/heads/main`). Permissões mínimas para o que a fase 2 decidiu.
  Nenhum segredo da AWS no provedor de CI.
- **Runtime:** papel da task/função, escopado aos recursos que o app usa (parâmetros, bucket da
  réplica, modelo gerenciado). O app não recebe chave da AWS por variável de ambiente.
- **Bootstrap:** com conta por aplicação, é uma **instância do baseline** no repo de plataforma (`accounts/<app>-<env>/`), não um diretório do app. Com conta única, a stack mínima fica em `infra/bootstrap/` — provedor OIDC, papel de deploy, bucket de
  state, trilha de auditoria — aplicada **uma vez, localmente, pelo humano** (é a exceção nomeada a
  "Terraform só pelo pipeline": o pipeline não pode criar o papel que assume). State começa local e
  é migrado para o bucket recém-criado (`terraform init -migrate-state`); o build-log registra quem
  aplicou, com qual perfil e quando. Nada de workload nessa stack.

## Segredos

**O valor de um segredo nunca passa pelo Terraform.** Variável, `tfvars`, `data source` que lê o
valor: tudo isso termina **em claro no state e no plan**, e o plan é apresentado, versionado como
artefato e lido pelo Infracost. A convenção:

```hcl
resource "aws_ssm_parameter" "api_key" {
  name  = "/${var.project}/${var.environment}/api-key"
  type  = "SecureString"
  value = "preencher-fora-do-terraform"
  lifecycle { ignore_changes = [value] }
}
```

O humano coloca o valor **pelo CLI**, fora do repo e fora do pipeline
(`aws ssm put-parameter --overwrite ...`), e o runtime lê pelo papel da task. Rotação é repetir o
`put-parameter` e reiniciar o serviço — sem `apply`. **SSM Parameter Store Standard** tem tier
gratuito; Secrets Manager cobra por segredo/mês (ver custos silenciosos) — a escolha é da fase 2,
com preço de fonte viva.

Segredo de provedor externo (chave de API de modelo, por exemplo) é **segredo de produção
separado** do que o desenvolvedor usa localmente: rotacionar um não derruba o outro, e o limite de
gasto no console do provedor é configurado por chave.

## Verde de infra

Quatro condições, **todas obrigatórias** — nenhuma é opcional por conveniência:

```bash
terraform fmt -check && terraform validate
trivy config --severity HIGH,CRITICAL --exit-code 1 infra/   # sem achado grave em aberto
terraform plan -out=tfplan            # apresentado ao usuário, sempre
terraform show -json tfplan > plan.json
infracost breakdown --path plan.json --usage-file infra/infracost-usage.yml
```

O `infracost-usage.yml` carrega as **premissas de volume da fase 1** (requests/mês, GB de log, GB de
egress, horas/mês). Sem ele, custo variável vira `depends on usage` e **some do total** — o número
fica preciso e errado ao mesmo tempo. O resultado é comparado com a estimativa da fase 2; divergência
relevante vai pro checkpoint.

`infracost diff` é o formato do modo evolução: a pergunta lá é o **delta** da fatia, não o total.

O `trivy config` confere configuração e segurança do HCL (porta aberta, bucket público,
criptografia ausente, wildcard em policy). Achado HIGH/CRITICAL se corrige, ou se suprime **no
recurso** com `#trivy:ignore:<ID>` e o risco aceito do ADR no mesmo comentário — as três saídas
estão no ciclo da fase 3. Só o Trivy: as regras do tfsec foram incorporadas a ele, e rodar os dois
duplica achado sem ampliar cobertura.

## Regras de `apply`

- `apply` **só** com confirmação humana explícita, **por sub-fase**. Confirmação não é herdada da sub-fase anterior.
- `plan` sempre apresentado antes, na íntegra do que muda — não resumido em "vai criar uns recursos".
- `destroy` **nunca** sem confirmação dupla, e nunca como "limpeza" proposta pela skill.
- Nada de credencial de longa duração em CI: **OIDC** (GitHub Actions e Bitbucket Pipelines suportam) assumindo role com permissão mínima — ver "Identidades e bootstrap".
- `apply` com credencial administrativa só no bootstrap, e por humano. O pipeline aplica com o papel de deploy, nunca com admin.
- O `apply` do pipeline fica atrás de gate manual no ambiente de produção.

## Pipeline (escopo desta skill)

O caminho do commit ao container rodando é responsabilidade da skill — não só o `terraform apply`:

```
build do app → testes (comando lido da stack do projeto) → imagem → push ECR
   → terraform plan → [gate manual em prod] → apply → deploy do serviço → smoke
```

Detecte o provedor pelo remote do git (GitHub → Actions; Bitbucket → Pipelines). Os comandos de build
e teste **vêm do arquivo de stack do projeto** (`go build ./...`, `npm run build`, etc.) — não os
invente: rodar a suíte errada no pipeline dá verde falso.

**ECR precisa de lifecycle policy desde o primeiro dia.** Sem ela, cada deploy acumula imagem pra
sempre — é o custo silencioso mais fácil de evitar e o mais comum de esquecer.
