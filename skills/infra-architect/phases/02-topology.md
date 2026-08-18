# Fase 2 — Topologia & custo

**Entrada:** `docs/infra/01-operational-profile.md` + `templates/platforms/aws.md`
**Saída:** `docs/infra/02-topology.md` baseado em `templates/02-topology.md.tmpl` — ADR de infra **com a conta estimada**

O coração da skill. É aqui que o usuário vê a conta **antes de existir infra**, e é aqui que a
promessa "custo é força arquitetural de primeira classe" se cumpre ou vira retórica.

O que faz ela se cumprir é uma ordem: **enumerar → precificar → escolher**. Escolher primeiro e
precificar depois produz exatamente o mesmo documento com a mesma aparência — e a conta vira
justificativa do que já foi decidido, em vez de insumo da decisão. Se você percebeu que já sabe qual
opção vai ganhar antes do passo 3, pare e volte.

## Método

### 0. Ler o contrato de entrada

A fase 1 não entregou só premissas: entregou **trabalho endereçado a você**. Liste, antes de
qualquer coisa:

- **`F*` — fatos do código.** Cada um estabelece que algo precisa ser resolvido. **Todo `F*` sai desta fase com uma decisão** (ou com um adiamento explícito e datado). `F*` sem resposta no ADR é lacuna que reaparece na fase 3, quando já custa mais.
- **`T*` — tensões.** Requisitos declarados que não fecham entre si. Cada tensão é resolvida **mostrando o preço de cada saída** e registrando qual o usuário escolheu. Resolver uma tensão escolhendo o lado mais barato em silêncio é o pior defeito possível desta fase: é decidir por omissão exatamente onde o usuário pediu para decidir.
- **`L*` — lacunas.** Cada uma: fechada aqui (as de fato — região, disponibilidade de serviço — se fecham com fonte viva e data), devolvida ao usuário no checkpoint (as de preferência — teto mensal), carregada explicitamente com dono e prazo, ou **fechada por irrelevância**. Esta última é a mais barata das quatro e a mais esquecida: uma análise de sensibilidade mostra que a lacuna não move decisão nenhuma ("mesmo dobrando esse número, a escolha continua a mesma") e ela morre ali. **Teste se a lacuna importa antes de gastar trabalho fechando-a.**
- **Premissas consolidadas.** São o insumo numérico do agent. Se alguma linha estiver sem número, **pare e volte à fase 1** — não invente aqui o que lá foi marcado como lacuna.

Apresente essa lista ao usuário antes de desenhar. É o "eis o que preciso resolver nesta fase".

### 1. Árvore de decisão por camada — enumerar, **sem escolher**

Para cada camada, **2–3 opções viáveis para o perfil de orçamento**. Uma opção só não é árvore, é
justificativa; cinco é indecisão. As camadas:

**compute · dados · rede · entrega (DNS/TLS/CDN) · observabilidade · CI/CD**

Para cada opção, declare — ainda **sem preço**, que é o passo 2:

| Atributo | O que registrar |
|---|---|
| **Modelo de custo** | fixo (cobra parado) vs elástico (cobra por uso). Um ALB custa parado; um Lambda não |
| **Regime de disponibilidade** | sempre ligado / scale-to-zero / agendado / sob demanda — coerente com a janela de uso da fase 1 |
| **Horas/mês** | as horas que *esta opção* precisa ficar ligada. É o que o agent vai multiplicar |
| **Carga operacional** | o que o usuário vai ter que operar — cruzado com o que ele declarou **não** querer operar |
| **Lock-in** | o que custa sair depois |
| **Caminho de evolução** | "começa em X, migra pra Y quando atingir Z" — com Z numérico |

Regras desta enumeração:

- **O perfil de orçamento filtra o menu, não a qualidade.** `quase-zero` não significa "opções piores": significa que uma opção sempre ligada precisa justificar por que não pode dormir.
- **Não-prod tem topologia própria.** Nunca enumere "igual a prod, menor". Enumere para o uso real de não-prod, que quase sempre é "algumas horas por semana" — e às vezes é "não existe, roda na máquina do dev".
- **Descreva a classe antes do produto.** "Banco gerenciado relacional" antes de "RDS db.t4g.micro". A classe é o que se compara; o produto é o que se precifica.
- **`sempre ligado` precisa de justificativa escrita.** É o default caro; entra como escolha, não como omissão.
- **Opção eliminada antes do preço é registrada, não apagada.** Restrição da fase 1 (o usuário vetou operar servidor), fato que a inviabiliza (sem domínio, um ALB não fecha TLS — não é caro, é não-funcional) ou risco desproporcional: some do menu, mas aparece no ADR como *fora do menu, e por quê*. Sem esse registro, ninguém distingue "consideramos e descartamos" de "não pensamos nisso".

### 2. Precificação independente — despachar o `infra-cost-estimator`

**Você não precifica.** Monte o pedido e despache o agent. Separação de deveres: *quem desenha ≠ quem
precifica*, porque quem desenhou uma topologia tem interesse na conta dela.

O pedido leva **só o que precifica**:

- rótulos **neutros** (Opção A/B/C) — sem qual você prefere, sem justificativa, sem narrativa;
- por recurso: serviço, configuração, **região**, **horas/mês**;
- volumes das *Premissas consolidadas* (requisições, storage, egress, log, chamadas pagas), nos dois cenários;
- ambientes a precificar.

Despacho — **nomeie os parâmetros da tool, ou a instrução é decoração**:

```
Agent(subagent_type: "infra-cost-estimator", model: "sonnet")
```

Sem `subagent_type` explícito você cai no agent genérico e perde a cegueira; sem `model` o agent
herda o da sessão, sem erro e sem aviso. Sonnet é adequado: a tarefa é busca em fonte viva mais
aritmética, não julgamento arquitetural.

**Quando o agent devolver `⚠ PERGUNTA`, ela é para você resolver, não para ignorar.** Ou o dado
existe na fase 1 e você esqueceu de passar (mande de novo), ou ele não existe e vira lacuna do
checkpoint. Somar uma linha marcada com pergunta ao total é fabricar precisão.

**Preço com validade suspeita vira gatilho datado.** Se a consulta indicar que o valor é promocional
ou introdutório — inclusive quando o sinal vier de fonte não-oficial —, use o **preço oficial** como o
número e registre uma linha datada na tabela de gatilhos do passo 6, com o impacto se ele mudar. Fonte
não-oficial não vira fonte do número; mas ignorar o sinal é escolher ser surpreendido.

Se o agent não estiver instalado, veja "Agent faltante" no `SKILL.md` da `ui-architect` (mesmo
diagnóstico: arquivo ausente × sessão que não relê o disco). **Não precifique você mesmo como
substituto** — isso não é degradar, é remover o mecanismo.

### 3. Passada de custos silenciosos

Checklist obrigatório, rodado **contra todas as opções enumeradas**, não só contra a favorita. Custo
silencioso que só aparece depois da escolha não informou escolha nenhuma.

- **NAT Gateway** — fixo por hora, por AZ, + por GB. Frequentemente a maior linha de uma conta pequena.
- **ALB/NLB** — fixo por hora mesmo sem tráfego.
- **Tráfego cross-AZ e egress** — invisível no desenho, real na fatura.
- **CloudWatch Logs** — cobra por GB *ingerido*; retenção default é "pra sempre".
- **RDS ocioso** — provisionado cobra 24/7; Multi-AZ dobra; `stop` religa sozinho em 7 dias e o storage cobra parado.
- **EBS/snapshots órfãos, ECR sem lifecycle, EIP desanexado.**
- **Data transfer de imagem** — pull do ECR a cada deploy/scale.
- **Secrets Manager vs SSM Parameter Store** — um cobra por segredo/mês, o outro tem tier gratuito.
- **Interface endpoints** — cobram por hora, por AZ (gateway endpoints de S3/DynamoDB, não).
- **O piso do sistema desligado** — o que continua correndo com o compute em zero.

Cada item **presente** em uma opção aparece explicitamente na conta dela. Item ausente por decisão de
design ("esta opção não tem NAT porque…") é registrado como *evitado* — é a coluna onde o verbo
**evitar** fica visível.

**E evitado tem número:** registre quanto aquele item custaria se estivesse ali. É o que transforma
*evitar* de retórica em grandeza — e costuma produzir o número mais eloquente do documento, porque um
NAT evitado pode valer mais que a topologia inteira. Custo evitado **não entra no total**; vive em
coluna própria.

### 4. Escolher — agora, com a conta na mão

Só aqui. Para cada camada: a opção escolhida, **por quê**, e o que se está aceitando ao escolhê-la.

- **Justifique contra o perfil de orçamento e as consequências aceitas da fase 1.** Escolha que contradiz uma consequência aceita ("aceita cold start") precisa dizer por que a contradiz.
- **Resolva cada `T*` aqui**, explicitamente, com o preço de cada saída na mesa. A saída pode ser "aceitamos a tensão e o risco que ela carrega" — desde que escrito.
- **Resolva cada `F*`** com uma decisão nomeada.
- **Não otimize o que não domina a conta.** Se um recurso responde por 70% do total, é ali que a decisão importa; economizar 4% em outra camada é ruído que custa complexidade.
- **Se a escolha ótima em custo for inaceitável por outro motivo** (operação, risco, gosto do usuário), diga isso em vez de esconder: "a mais barata seria X; escolhemos Y por Z, ao custo de +US$ N/mês". Essa frase é o produto da skill.

### 5. Conta estimada por ambiente

Tabela por ambiente, com faixa (esperado/pessimista) e as **horas/mês** ao lado de cada linha de
custo horário. Sempre com:

- **o que domina** a conta e **qual decisão** o controla;
- o **piso** (tudo desligado);
- a linha de contraste **"se fosse sempre ligado: 730 h"** — a alavanca da janela de uso, em dinheiro;
- **free tier** separado do preço cheio, com validade (12 meses vs permanente). Conta que só fecha com free tier de 12 meses é conta que quebra no mês 13, e isso vai no artefato.

### 6. Mitigação e evolução

Para o que **foi** provisionado (o verbo *mitigar*, depois que *evitar* já fez o trabalho):

- o que entra **desde o dia 1** — Savings Plan/RI, Spot, schedules, lifecycle, retenção de log;
- **gatilho numérico** — o default: "quando X req/s, reavaliar Y"; "quando o storage passar de N GB, migrar de A para B". Fora dos dois tipos abaixo, gatilho sem número não dispara;
- **gatilho de experiência**, quando o sinal é genuinamente qualitativo: *"se a porta de entrada sob medida se mostrar frágil ou irritante na prática, a saída é a opção C"*. É legítimo e **não deve ser convertido em número falso** — o que não vale é gatilho vago disfarçado de numérico ("quando ficar caro"). O teste: um gatilho de experiência nomeia **o sintoma e a saída**;
- **gatilho datado**, quando uma premissa externa tem validade — preço introdutório, fim de free tier, EOL de runtime. Vai na tabela de gatilhos com a data, nunca como nota de rodapé: nota ninguém relê;
- o que **não** entra agora e por quê (ex.: Savings Plan exige compromisso de 1 ano — cedo demais para um sistema que pode mudar de forma).

### 7. Escrever o ADR

Use `templates/02-topology.md.tmpl`. Salve em `docs/infra/02-topology.md`. Apresente e pause.

*Checkpoint — duplo e indivisível:*

> **"A topologia está certa?"** e **"essa conta mensal é aceitável?"**

Reprovar a conta **devolve à árvore de decisão** — é o mecanismo funcionando, não retrabalho. E é o
momento de fechar a lacuna do teto mensal, se ela existir: apresente a conta e pergunte *"esse valor
te serve como teto?"*, porque é o número que vira alarme de budget na fase 4.

## Anti-padrões

- **Escolher antes de precificar.** O defeito estrutural desta fase. O documento fica idêntico e a conta vira decoração — ninguém consegue distinguir depois, nem você. A ordem é o mecanismo.
- **Precificar você mesmo.** "É rápido, eu já sei quanto custa" remove a única verificação cega do fluxo e reintroduz preço de memória pela porta dos fundos.
- **Uma opção por camada.** Não é árvore de decisão, é justificativa de decisão já tomada.
- **Copiar prod em não-prod.** Ambiente de desenvolvimento com topologia de produção é a forma mais comum de dobrar uma conta sem ninguém decidir dobrá-la.
- **Somar linha marcada com `⚠ PERGUNTA`.** Total que inclui suposição não declarada é pior que total incompleto: parece pronto.
- **Resolver tensão em silêncio.** Escolher o lado barato de um `T*` sem apresentar o preço do outro lado é decidir no lugar do usuário, exatamente onde a fase 1 registrou que a decisão era dele.
- **Deixar `F*` sem decisão.** Ele não some: reaparece na fase 3, quando já existe Terraform escrito em cima da suposição errada.
- **`sempre ligado` por omissão.** Se nenhuma linha do ADR justifica por que o recurso não pode dormir, ninguém decidiu que ele fica ligado — foi assumido.
- **Otimizar o irrelevante.** Três parágrafos economizando centavos na camada de observabilidade enquanto o compute responde por 80% da conta.
- **Free tier no total sem validade.** Conta que fecha com desconto de 12 meses precisa mostrar também o mês 13.
- **Linha fantasma como "folga".** Manter na conta um recurso que a decisão descartou, para a estimativa ficar conservadora, é fudge factor com nome falso — conservadorismo mora na **coluna pessimista**. E o dano não é estético: o `plan` da fase 3 não vai ter aquele recurso, então o Infracost vai acusar divergência **por construção**, calibrando errado exatamente o instrumento que existe pra pegar divergência real.
- **Cotar sem premissa de volume.** Número preciso e errado é pior que faixa honesta — e é o único tipo de erro desta fase que chega com aparência de rigor.
