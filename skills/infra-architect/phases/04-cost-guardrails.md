# Fase 4 — Guard-rails de custo

**Entrada:** infra aplicada (fase 3) + `docs/infra/02-topology.md` (teto mensal, gatilhos de revisão,
regime de disponibilidade) + `docs/infra/03-build-log.md`
**Saída:** recursos de guard-rail (Terraform, na sub-fase de observabilidade ou em módulo próprio) +
seção **"Guard-rails"** preenchida no `02-topology.md`

O verbo desta fase é **enxergar**: a fase 2 evitou, a fase 3 mitigou o que foi provisionado, e agora
a conta precisa avisar sozinha quando a realidade divergir da estimativa. Nada aqui é opcional por
ser "projeto pequeno": é justamente no projeto de uma pessoa que ninguém olha a fatura até ela
chegar.

## Pré-condição: um teto em número

O perfil `quase-zero` não é alarme configurável. Se a fase 2 devolveu o teto ao usuário e a resposta
não está registrada no ADR, **pare e pergunte agora** — é o número que vira o budget. Quando o custo
tem mais de um dono (fatura da AWS **e** console de um provedor de modelo, por exemplo), são **dois
tetos**, e o segundo fica fora do alcance do Terraform: registre onde ele foi configurado e por quem.

## Método

### 1. Tags de alocação — aplicadas **e** ativadas

`default_tags` entrou na 3.0; o que falta é o passo que ninguém faz: ativar `Project`,
`Environment` e `Layer` como **cost allocation tags** no Billing. Tag existente não ativada não
aparece no Cost Explorer, e a descoberta vem um mês depois. É passo de console (não há recurso
Terraform que o substitua em toda conta) — registre no build-log com a data. Verifique no Cost
Explorer que o filtro por `Project` já responde (pode levar até 24 h para aparecer).

### 2. Budget com alertas em degraus

AWS Budgets com o teto do ADR, alertas em **50 / 80 / 100 %** do valor **e** em 100 % do
**previsto** (forecast), para destino que o dono lê (SNS → e-mail; confirme a assinatura — tópico sem
assinatura confirmada é alarme para ninguém). Como código. O custo do próprio guard-rail é verificado
em fonte viva como qualquer outro recurso — não assuma que é grátis.

### 3. O guard-rail do segundo fator: "continua ligado fora da janela"

O budget pega o custo depois que ele aconteceu. O que o antecede, em regime agendado ou sob demanda,
é um alarme de **duty cycle**: o recurso que deveria dormir está acordado há mais tempo do que a
janela da fase 1 permite. Exemplos: contagem de tasks em execução acima de zero por mais de N horas
seguidas; instância de banco em estado `available` fora da janela; o guarda de re-stop do RDS (7
dias) com alarme se falhar. O limiar vem da **premissa de horas/mês da fase 1** convertida em
horas/dia, com folga declarada. "Esqueci ligado" é a forma mais comum de o regime deixar de existir,
e este alarme é o único que avisa antes da fatura.

### 4. Higiene recorrente como código

Confira que o que o ADR listou em "desde o dia 1" **existe no state**, não só no texto: retenção de
logs, lifecycle do ECR, lifecycle/expiração de versões no S3, limpeza de snapshots. Item ausente é
achado da fase 3 — corrija ali (entrada no build-log), não compense aqui com tarefa manual.

### 5. Loop de right-sizing — método, não automação

A tabela de **gatilhos** do ADR (numéricos, de experiência e datados) vira a rotina de revisão:
**o que olhar** (Cost Explorer por `Project`/`Layer`, horas de compute, invocações, GB ingeridos),
**quando** (mensal, e nas datas dos gatilhos datados) e **que decisão cada sinal dispara**. Escreva
na seção "Guard-rails" do ADR. Gatilho sem número não dispara; gatilho datado sem data no calendário
do dono também não — diga isso a ele.

### 6. Primeira fatura contra a estimativa

Marque a data da **primeira fatura completa** depois do deploy. Quando ela chegar, a comparação com
a tabela da fase 2 (esperado/pessimista) entra no histórico de revisões do ADR, com o que divergiu e
por quê. É o fechamento do loop que a fase 2 prometeu: a estimativa foi conferida por algo que não
é o modelo.

## Verde e checkpoint

Os guard-rails em Terraform passam pelo **mesmo verde de infra** da fase 3 (fmt/validate, plan
apresentado, Infracost) e pelo mesmo `apply` com confirmação explícita.

*Checkpoint:*

- o alerta de budget **chegou no destino certo** — publique uma mensagem de teste no tópico e
  confirme o recebimento (o budget em si avalia em ciclo próprio; não espere o teto para descobrir
  que o e-mail cai no spam);
- as tags aparecem no Cost Explorer;
- o alarme de duty cycle foi disparado de propósito uma vez (deixe o recurso acordado além do
  limiar, ou use um limiar baixo temporário com valor real restaurado depois, **versionado**);
- a seção "Guard-rails" do `02-topology.md` está preenchida, com a data da primeira fatura a conferir.

Diga: "Guard-rails aplicados e testados. A infra está em regime permanente: mudanças a partir daqui
entram como `CHG-NNN` pela `feature-loop`, e esta skill opera em **modo evolução**."

## Anti-padrões

- **Budget sem assinatura confirmada.** O alarme existe e ninguém recebe.
- **Tag no provider, não no Billing.** Custo por projeto invisível por um mês.
- **Alarme só de dinheiro.** Em regime que dorme, o sinal útil é "está acordado", não "gastou".
- **Right-sizing como boa intenção.** Sem data no calendário e sem decisão associada ao sinal,
  ninguém revisa.
- **Higiene como tarefa manual.** Retenção, lifecycle e limpeza que não estão no state não
  existem na semana seguinte.
