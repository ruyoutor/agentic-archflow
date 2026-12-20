# Fase 3 — Implementação

**Entrada:** `docs/infra/01-operational-profile.md` + `docs/infra/02-topology.md` (o ADR, com a conta
estimada) + `templates/platforms/aws.md` + o arquivo de stack do projeto (das irmãs — é de lá que
vêm os comandos de build e teste)
**Saída:** `infra/` (Terraform) + `Dockerfile` + pipeline CI/CD + `docs/infra/03-build-log.md`

A fase 2 decidiu **o quê** e mostrou **quanto**. Esta fase escreve e aplica — e é a única do fluxo
em que um comando gasta dinheiro de verdade e cria coisa que continua existindo depois que o chat
fecha. Por isso ela é a mais regrada das quatro: toda sub-fase passa por **Trivy sem achado grave
em aberto → plan apresentado → Infracost contra a estimativa → confirmação humana → apply → prova
de que funcionou → build-log**, nessa ordem, sem pular e sem herdar confirmação da sub-fase
anterior.

Diferente das irmãs, as sub-fases **não** são cortes verticais: infra tem dependência real entre
camadas (não há task sem rede, não há deploy sem imagem, não há pipeline sem papel para assumir). A
ordem é sequencial e o checkpoint é por sub-fase.

## Pré-voo — pare aqui se faltar qualquer um

1. **Infracost presente.** `command -v infracost`. Ausente → **pare** e peça instalação. Sem ele não
   existe verde de infra, e degradar em silêncio é pior que parar: a conta passaria a ser conferida
   pelo mesmo ator que escreveu o Terraform. (Versão: o Infracost avisa quando há mais nova; atualizar
   é barato e evita cobertura de preço defasada.)
2. **Trivy presente.** `command -v trivy`. Ausente → **pare**, pelo mesmo motivo: sem ele a
   configuração de segurança é conferida só por quem a escreveu.
3. **Terraform presente e a versão anotada.** A versão decide o lock do state (≥ 1.10 usa lock
   nativo no S3; antes disso, tabela DynamoDB — ver `aws.md`). Não copie o padrão antigo por reflexo.
4. **A credencial é a certa, e nunca é root.** `aws sts get-caller-identity --profile <perfil>` e
   confira o **ID da conta** contra o que a fase 1 registrou. Máquina com vários perfis (pessoal e
   corporativos) é o cenário normal, e `apply` na conta errada não dá erro — dá fatura. Credencial
   de root não se usa nem para bootstrap: o perfil é um papel/permission set administrativo de curta
   duração.
5. **Provedor de CI detectado pelo remote** (`git remote -v`: GitHub → Actions; Bitbucket →
   Pipelines). O pipeline da 3.4 nasce para o provedor real, não para o que você conhece melhor.
6. **Stack do projeto lida.** O `Dockerfile` e o pipeline usam os comandos de build e teste **da
   stack** (`go build ./...`, `npm run build`, …). Inventar os comandos dá verde falso no pipeline.
7. **O ADR não tem `⚠ PERGUNTA` nem `F*` sem decisão.** Se tiver, volte à fase 2 — Terraform escrito
   sobre lacuna é a forma mais cara de descobrir a lacuna.

## O contrato de entrada: ler o ADR como lista de tarefas

Antes de escrever uma linha de HCL, extraia do `02-topology.md`:

- **as decisões por camada (`D-*`)** — cada uma vira recursos nomeados numa sub-fase;
- **"o que entra desde o dia 1"** (lifecycle do ECR, retenção de log, `default_tags`, versionamento
  do bucket, desligamento por ociosidade…) — são requisitos desta fase, não da 4;
- **os riscos aceitos** — o que *não* vai ser construído, para você não construir por reflexo
  (multi-AZ, NAT, WAF). São também a **única fonte legítima de supressão** no Trivy: achado que não
  corresponde a um risco listado aqui não se suprime, se decide;
- **a conta estimada por linha, com horas/mês** — é contra ela que o Infracost será comparado;
- **as premissas de volume** — viram `infra/infracost-usage.yml` na 3.0.

Apresente essa lista ao usuário como "eis o que a fase 3 vai construir, sub-fase a sub-fase". Se o
ADR tiver decisão que o código não consegue honrar (serviço que não existe na região, limite de
cota, recurso que exige o que a fase 1 vetou), **isso é achado**: volta ao ADR com entrada no
histórico de revisões, não se contorna em silêncio no Terraform.

## O ciclo de cada sub-fase

Toda sub-fase, sem exceção, roda este ciclo:

1. **Escrever** o Terraform (e o que mais a sub-fase pede), conforme `aws.md`.
2. **Verde de infra** — as quatro condições, todas obrigatórias:
   ```bash
   terraform fmt -check && terraform validate
   trivy config --severity HIGH,CRITICAL --exit-code 1 ../..   # a árvore infra/ inteira
   terraform plan -out=tfplan
   terraform show -json tfplan > plan.json
   infracost breakdown --path plan.json --usage-file ../../infracost-usage.yml
   ```
   O Trivy roda **antes** do plan: lê o HCL, não precisa de credencial e aponta arquivo e linha.
   Cada achado HIGH ou CRITICAL tem três saídas, e "depois eu vejo" não é nenhuma delas:
   - **corrigir o Terraform** — o default;
   - **suprimir no recurso**, quando o achado é consequência de um risco que o ADR **já** aceitou
     (sem WAF, sem NAT, sem chave KMS própria): `#trivy:ignore:<ID>` na linha acima do recurso,
     com o `D-*` ou o risco aceito no mesmo comentário. Use o ID que a saída imprime — o formato
     muda entre versões do Trivy;
   - **levar ao ADR** — o achado revela um risco que ninguém decidiu. Pare, apresente, e só
     suprima depois que a decisão entrar em "riscos aceitos" com entrada no histórico de revisões.

   Supressão por arquivo (`.trivyignore`) vale para o diretório inteiro: só para check que não tem
   recurso onde pendurar o comentário, e com o motivo escrito. MEDIUM e LOW não param a sub-fase:
   rode uma vez sem `--severity` e leve a lista ao checkpoint — boa parte é custo que a fase 2 já
   recusou (log de acesso, flow logs), e o que não for vira item de inbox.
3. **Apresentar o plan na íntegra do que muda** — recurso a recurso, não "vai criar uns recursos".
   Junto, a **lista de supressões do Trivy** desta sub-fase, cada uma com o risco aceito que a
   justifica: é o que o humano está aceitando ao confirmar o `apply`.
   Junto, a **tabela Infracost × estimativa da fase 2**, linha a linha, para os recursos desta
   sub-fase. Divergência relevante vai para o checkpoint, não para a fatura. Relevante é: recurso no
   plan que não está na estimativa (ou vice-versa), ou linha com diferença acima de **20%** ou de
   **US$ 1/mês**, o que for menor em termos absolutos para a conta em questão. Divergência tem três
   saídas: corrigir o Terraform (você construiu diferente do decidido), corrigir o ADR (a estimativa
   estava errada — entrada no histórico de revisões, com data), ou aceitar com registro.
4. **Confirmação humana explícita para o `apply`.** "Segue" da sub-fase anterior **não vale**. A
   confirmação nomeia a sub-fase.
5. **`apply`** e, imediatamente, **a prova de que funcionou**: cada sub-fase tem um smoke próprio
   (abaixo). Recurso criado não é recurso funcionando.
6. **Build-log** (`docs/infra/03-build-log.md`), seção da sub-fase, **antes** de propor qualquer
   commit. Campos mínimos:
   - iniciada / concluída;
   - quem confirmou o `apply` e quando;
   - resumo do plan aplicado (recursos criados/alterados, com os identificadores que o console
     mostra — nome, ARN curto);
   - tabela Infracost × estimativa, com a data da consulta;
   - Trivy: versão, contagem por severidade, e cada supressão com o recurso e o risco aceito;
   - smoke: o que foi observado funcionando, com o comando ou a tela;
   - decisões tomadas durante a sub-fase e divergências em relação ao ADR (com o que foi feito a
     respeito);
   - achados que exigem trabalho futuro → **inbox** em `docs/changes/`, não nota de rodapé aqui.
7. **Checkpoint.** Apresente, pause, espere a ordem para a próxima sub-fase.

**Commit:** a fase 3 greenfield commita por sub-fase, depois do build-log e com o usuário
confirmando — Terraform aplicado e não versionado é drift esperando para acontecer, e o hash é o
registro de qual código produziu os recursos. (No modo evolução vale a regra da fatia: sem commit
de entrega — ver `evolution.md`.)

## 3.0 — Fundação

O que tudo o mais pressupõe: identidade para aplicar, lugar para guardar o state, tags, a imagem do
app, e as premissas de volume em forma que o Infracost leia.

**Bootstrap — a única exceção nomeada a "Terraform só pelo pipeline".** O pipeline assume um papel
por OIDC; alguém precisa criar esse papel, o provedor OIDC e o bucket de state **antes** de haver
pipeline. Essa stack mínima (`infra/bootstrap/`, state próprio) é aplicada **uma vez, localmente,
com credencial administrativa de curta duração** — e, por default, **pelo humano**, porque é o
único `apply` do fluxo que roda com privilégio elevado. A skill escreve a stack, apresenta o plan e
entrega o comando; quem aperta é decisão registrada no build-log (com data e perfil usado). Depois
disso, tudo passa pelo pipeline e o papel administrativo volta a ser só de leitura/emergência.

Entram no bootstrap: provedor OIDC do CI, papel de deploy com **confiança restrita ao repositório e
ao branch de produção** (`main`), bucket de state (versionado, bloqueio de acesso público,
criptografia, lock conforme a versão do Terraform), e a trilha de auditoria da conta. **Não** entra
nada de workload. O state do bootstrap começa local e é **migrado para o bucket** que ele mesmo criou
(`terraform init -migrate-state`) — registre no build-log; é o único momento em que state vive em
disco.

**Com mais de uma aplicação na Organization**, o bootstrap não mora no repo do app: é uma instância
do baseline no repo de plataforma, e a trilha é a da Organization. Ver `phases/platform.md`. Se o
projeto tem um `infra/bootstrap/` numa conta compartilhada, a saída dele é migração (P3), não edição.

**Permissões do papel de deploy:** mínimas para o que a fase 2 decidiu, por serviço e, onde o
serviço permitir, por recurso nomeado. "Admin para facilitar" é o anti-padrão: é credencial
assumível por qualquer workflow na `main`.

**O resto da 3.0:**

- layout de `infra/` conforme `aws.md` — um diretório por ambiente **que existe** (a fase 1 disse
  quais; sem `staging/` "por via das dúvidas");
- `default_tags` no provider, com os quatro valores de `aws.md`;
- `Dockerfile` lido da stack: multi-stage, imagem final mínima, usuário não-root, **arquitetura
  coerente com a decisão de compute** (arm64 se o ADR escolheu Graviton), porta e variáveis que o
  `main` do app realmente lê. Confira que a imagem **sobe localmente** com as variáveis de ambiente
  que produção vai passar — é o smoke desta sub-fase. O `Dockerfile` passa pelo mesmo conferente
  do Terraform (`trivy config --severity HIGH,CRITICAL --exit-code 1 Dockerfile`), com as mesmas
  três saídas;
- `infra/infracost-usage.yml` com as premissas de volume da fase 1 (requisições/mês, GB de storage,
  egress, log, **horas/mês** por recurso horário). Sem ele, custo variável some do total do
  Infracost e o número fica preciso e errado.

**Smoke da 3.0:** `aws sts get-caller-identity` **assumindo o papel de deploy** (de fora do pipeline
ainda, pelo perfil que o humano usou) devolve o papel, não o admin; a imagem roda local com `docker
run` e responde no endpoint de saúde ou equivalente.

## 3.1 — Rede

VPC, subnets, security groups, IGW — **ou a ausência deliberada deles**, se a fase 2 escolheu
serviços sem VPC. A regra é construir exatamente o que a `D-rede` diz, inclusive o que ela evita:
NAT Gateway, interface endpoints e segunda AZ **não** entram "para depois" — o ADR registrou o custo
evitado, e um recurso evitado que aparece no plan é a primeira divergência que o Infracost vai
acusar.

Security group é **por origem nomeada**, não por CIDR aberto: a task aceita só do SG da porta de
entrada; o egress sai só para onde o app chama (a fase 1 listou os destinos externos).

**Smoke da 3.1:** o plan da 3.1 não contém recurso de custo horário fixo que a fase 2 não previu
(NAT, endpoint de interface, EIP). O Infracost desta sub-fase deve ser ~zero se o ADR escolheu
subnet pública.

## 3.2 — Dados

Banco, buckets, filas, parâmetros e segredos — conforme a `D-dados`.

- **Durabilidade é requisito da fase 1, não detalhe:** o mecanismo que o ADR escolheu para não
  perder dado (réplica contínua, versionamento, snapshot, Multi-AZ) entra **aqui**, com o lifecycle
  que o ADR fixou. "Backup depois" é o backup que não existe no dia em que falta.
- **Segredos nunca passam pelo Terraform** (o valor ficaria em claro no state e no plan). O
  Terraform cria o parâmetro/segredo com valor placeholder e `ignore_changes` no valor; o **humano**
  coloca o valor real pelo CLI, fora do repo e fora do pipeline — ver "Segredos" em `aws.md`.
  Registre no build-log **que** o valor foi colocado (nome do parâmetro, data), nunca o valor.
- Banco gerenciado com regime agendado exige o **guarda de re-stop** desde aqui (armadilha dos 7
  dias), não na fase 4.

**Smoke da 3.2:** o mecanismo de durabilidade **funcionou uma vez**: um arquivo/registro de teste
escrito, replicado e **restaurado** de volta. Réplica que nunca foi restaurada é esperança, não
backup.

## 3.3 — Compute & entrega

O serviço, a imagem no registro, e o caminho até o usuário (CDN/TLS/porta de entrada/barreira de
acesso) — conforme `D-compute` e `D-entrega`.

- **O regime de disponibilidade é código, não intenção.** Se o ADR escolheu *agendado* ou *sob
  demanda*, o mecanismo que desliga (schedule, desligamento por ociosidade, porta de entrada que
  acorda) entra **nesta sub-fase**, junto com o serviço. Um `desired_count = 1` sem o mecanismo de
  desligar é a opção *sempre ligado* escolhida por omissão — e o Infracost vai precificar com as
  horas da estimativa, não com as 730 h reais, mascarando a divergência. Declare no build-log **como**
  o desligamento acontece e **como você provou** que acontece.
- Lifecycle policy no ECR **antes** do primeiro push.
- A barreira de acesso que o ADR decidiu (cookie, allowlist, auth) entra aqui; endpoint público sem
  a barreira não fica de pé nem "só para testar".

**Smoke da 3.3:** o app responde pela URL pública com TLS válido; a barreira recusa quem não tem o
que ela exige; e o regime **desliga**: depois da janela de ociosidade, o serviço está em zero (ou
o schedule desligou), e **acorda** dentro do tempo que a fase 1 declarou aceitável. Anote os tempos
medidos — são os primeiros números reais do sistema.

## 3.4 — Pipeline & observabilidade

O caminho do commit ao container rodando, mais o que permite ver se ele está rodando.

**Pipeline** (provedor do remote; OIDC assumindo o papel de deploy; nenhuma credencial de longa
duração):

```
build do app → testes (comandos da stack) → trivy config (Dockerfile) → imagem → trivy image
   → push ECR → trivy config (infra/) → terraform plan → [gate manual em prod] → apply
   → deploy do serviço → smoke
```

- O `trivy config` do pipeline é o **mesmo comando** do verde de infra, com `--exit-code 1`: achado
  HIGH/CRITICAL sem supressão quebra o job antes do plan. É o que mantém a regra depois que o chat
  fecha — Terraform editado à mão passa pelo mesmo portão.
- **Se o pipeline constrói imagem, ele a varre antes de publicar:**
  ```bash
  trivy config --severity HIGH,CRITICAL --exit-code 1 Dockerfile
  trivy image  --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 <imagem>:<tag>
  ```
  O `trivy image` roda depois do build e **antes do push** — imagem reprovada não chega ao
  registro. `--ignore-unfixed` porque vulnerabilidade sem correção publicada não tem ação
  possível. Sem build de imagem (função em zip, site estático), esses dois passos não existem.
- **O deploy pode quebrar sem ninguém ter mudado o código.** O banco de vulnerabilidades muda todo
  dia. A saída default é atualizar a imagem base ou a dependência. Quando não dá no momento, o
  aceite vai para o `.trivyignore` com o CVE, o motivo e **prazo** (`exp:AAAA-MM-DD`): vencido o
  prazo, o pipeline volta a quebrar sozinho.
- **O scanner é código de terceiro dentro do pipeline.** Ele roda em job ou etapa **sem credencial
  da nuvem** — antes de qualquer passo que assuma o papel de deploy — e entra por versão fixada com
  checksum conferido, ou por action fixada em SHA de commit. Nunca por tag: tag se reescreve.
- **Imagem parada envelhece.** O pipeline só varre o que está sendo implantado; a que está em
  produção há meses acumula CVE sem ninguém ver. Varredura no registro ou job agendado é decisão
  da fase 2 (com preço de fonte viva) ou item de inbox — não default silencioso, nem omissão
  silenciosa.
- O `plan` roda em todo push ao branch de produção (e em PR, se o projeto usa PR) e é publicado
  como artefato legível; o `apply` fica atrás do gate manual.
- Deploy do serviço só depois do `apply`, e o smoke do pipeline é o mesmo da 3.3 (URL responde).
- O pipeline **não** acorda nem desliga nada fora do que o deploy exige; se o regime é agendado/sob
  demanda, o deploy acorda, implanta e devolve ao estado dormindo.
- **Consequência para o projeto:** a partir daqui existe gate automatizado. Em projeto que seguia
  "merge direto na `main` por falta de CI", a regra de aterrissagem da `feature-loop` muda para
  "PR para a `main`" — registre no build-log e abra item de inbox para o `CLAUDE.md` do projeto.

**Observabilidade:** logs do serviço no destino decidido, com a **retenção que o ADR fixou** (nunca o
default infinito); alarme de falha → notificação (a resolução de tensão de RTO que a fase 2 costuma
registrar) entra aqui como recurso, não como promessa.

**Smoke da 3.4:** um commit vazio na `main` percorre o pipeline inteiro até o smoke verde, com o
log do workflow mostrando o papel assumido por OIDC; um alarme de teste chega ao destino. Os passos
do Trivy aparecem no log **com o alvo varrido e a contagem por severidade** — portão que passa sem
imprimir nada pode estar olhando o diretório errado.

## Checkpoint final da fase 3

Com as cinco sub-fases aplicadas:

- **conta real vs estimada:** `infracost breakdown` do estado final, lado a lado com a tabela da fase
  2, com a data; as horas/mês reais só aparecem na fatura, então registre a data em que a fase 4
  deve conferir o primeiro mês;
- **`terraform plan` vazio** em todos os ambientes (o código reflete a conta);
- **state no bucket**, nenhum state em disco;
- **nenhum segredo** em arquivo versionado (`git grep` pelos nomes de variável de segredo);
- **build-log completo**, e os achados roteados para o inbox.

Diga: "Infra aplicada e versionada. Revise `docs/infra/03-build-log.md`. Quando quiser os guard-rails
de custo (fase 4), me diga **seguir**."

## Anti-padrões

- **Aplicar tudo de uma vez.** "É pequeno, vou aplicar as cinco sub-fases juntas" remove exatamente
  os checkpoints em que o plan é lido — e o plan é a única hora em que um NAT por reflexo é barato
  de tirar.
- **Confirmação herdada.** O "segue" da 3.1 não autoriza o `apply` da 3.2.
- **Plan resumido.** "Vai criar 14 recursos" não é apresentação; a lista nomeada é.
- **Infracost ignorado porque "bate mais ou menos".** Divergência tem três saídas nomeadas; "mais ou
  menos" não é nenhuma delas.
- **Supressão sem endereço.** `#trivy:ignore` sem o risco aceito ao lado, ou `.trivyignore` para
  calar o que tem recurso onde comentar. Supressão é decisão registrada, não botão de silenciar.
- **Aceite de CVE sem prazo.** `.trivyignore` sem `exp:` é supressão permanente de um problema que
  ia ter correção na semana seguinte.
- **Scanner por tag, ou no job que tem a credencial.** Uma tag reescrita no repositório da
  ferramenta passa a rodar com o papel de deploy na mão.
- **Trivy verde lido como "está seguro".** Ele reconhece configuração insegura conhecida; permissão
  de IAM mais larga que o necessário passa por ele e só aparece na leitura do plan.
- **Segredo no `tfvars`, no state ou no pipeline.** Vai para o git ou para o log, e não volta.
- **Sempre ligado por omissão.** O serviço sobe, ninguém escreve o mecanismo de desligar, e a conta
  do mês 1 é a opção C que a fase 2 descartou.
- **Dockerfile de memória.** Imagem que ignora a stack (arquitetura, porta, variáveis, CGo) roda no
  laptop e morre no Fargate.
- **Pipeline com a suíte errada.** Comando de teste inventado dá verde para código quebrado.
- **Diretório de ambiente que não existe.** `staging/` vazio vira `apply` acidental.
- **Lifecycle do ECR e retenção de log "depois".** São as duas linhas que crescem para sempre sem
  ninguém decidir.
- **Bootstrap com root, ou com usuário de chave de acesso.** A exceção ao pipeline é de *quem* aplica
  e *quando*, não de *com qual credencial*.
- **Recurso aplicado sem commit.** Terraform que criou recursos e ficou só no disco é drift com
  data marcada.
