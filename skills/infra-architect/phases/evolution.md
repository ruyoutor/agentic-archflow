# Modo evolução — uma fatia sobre a infra existente (entrada: CHG-NNN)

Brownfield. A `feature-loop` (PO) escreveu uma história em `docs/changes/CHG-NNN-<slug>.md` cuja
fatia toca infra (deploy, rede, dados, entrega, observabilidade, pipeline, conta, identidades), e o
usuário roteou o card para cá. Este modo responde, **com o Terraform e a conta à mão**, as duas
perguntas que o PO não responde: **o que muda?** e **quanto isso adiciona ou remove por mês?** — e só
então constrói, cirurgicamente, dentro da fatia.

As fases greenfield (1–4) não rodam aqui; são o repertório. Contratos do modo:

- **Editar, não reescrever.** O ADR (`02-topology.md`) e o Terraform existentes são editados com
  entrada no histórico de revisões (`CHG-NNN`), nunca regenerados.
- **Escopo = a fatia.** O módulo/recurso que ela toca. Refatorar o vizinho (ou "aproveitar para
  arrumar a retenção daquele log") é demanda nova no inbox, não carona.
- **Delta de custo antes de qualquer HCL.** A análise de impacto só está completa com o número
  mensal da fatia, de fonte viva, pelo `infra-cost-estimator`.
- **Sem commit de entrega.** A entrega é o diff + os artefatos evoluídos + o relatório; quem
  aterrissa é a `feature-loop`. A exceção nomeada da fase 3 (o bootstrap aplicado pelo humano) **não
  é exceção de commit**: o `apply` acontece, o commit espera a aterrissagem.
- **`apply` é dinheiro real.** As regras da fase 3 valem inteiras: plan na íntegra, Infracost,
  confirmação explícita por sub-fase, `destroy` com confirmação dupla.
- **A conta inteira, sempre.** O `plan` de **todos** os ambientes é o detector de preservação: a
  fatia terminou com plan vazio fora do que ela tocou.

### Modo evolução sem Terraform aplicado

É o caso de um projeto que tem `docs/infra/01` e `02` mas nunca rodou a fase 3 — a primeira ida a
produção chega **como fatia da `feature-loop`**, muitas vezes partida em várias (base da conta →
produção → guard-rails), porque o PO fatia por valor entregue. Isto é modo evolução mesmo assim:
há um `CHG-NNN` com critérios de aceite, e eles mandam. O que muda é a E2: ela roda **as sub-fases da
fase 3 que a fatia exige**, na ordem da fase 3, cada uma com o seu ciclo completo, e para onde o
card para. A fatia seguinte retoma de onde o build-log diz que ficou.

## E0 — Ler tudo antes de opinar

1. **A história:** o `CHG-NNN` completo — JTBD, contexto, critérios de aceite (incluindo
   preservação), fatia, ambiguidades **5b** (as técnicas, que são suas), **5c** (fatos já apurados
   pelo refinamento — consuma prontos, não os re-investigue), log de decisões de produto (teto,
   provedor, de onde se faz deploy…). Decisão de produto **pendente** no card bloqueia a E1: devolva.
2. **O modelo vivo de infra:** `docs/infra/01-operational-profile.md` (as premissas), `02-topology.md`
   (as decisões, a conta, os gatilhos, os riscos aceitos), `03-build-log.md` (o que as fatias
   anteriores aplicaram e o que ficou), e **`04-convencoes-de-infra.md`, leitura obrigatória** quando
   existir — os padrões destilados das fatias anteriores, cada um resolvendo um problema concreto.
3. **O Terraform e o state na vizinhança da fatia:** o módulo/ambiente afetado e, com credencial de
   leitura, `terraform plan` (deve estar vazio antes de você tocar — se não estiver, há drift, e
   drift é achado a registrar antes de somar o seu diff a ele). Vá ao state, não só aos docs: ADR
   atrás do recurso real é divergência a datar, não a silenciar.
4. **A plataforma e a stack:** `templates/platforms/aws.md`; o arquivo de stack do projeto, se a
   fatia toca imagem ou pipeline.
5. **O card é de plataforma?** Se a fatia cria conta, muda o app de conta, toca SCP, trilha da
   Organization ou acesso entre contas, o repertório é `phases/platform.md`. O E0 inclui o P0 dele
   (inventário da Organization), e a seção 7 nomeia os dois repos, o de plataforma e o do app.
6. **O pré-voo da fase 3** (Infracost, Terraform, credencial e conta certas, provedor de CI) — vale
   igual aqui.

## E1 — Análise de impacto com delta de custo

**Ler o ADR dissolve ambiguidade.** Antes de deliberar um item 5b, cheque se a decisão já está
tomada no `02-topology.md` — muitas vezes a "dúvida" é só expor o que a fase 2 escreveu.

1. **O que precisa mudar** — por camada, escrito na seção 6 do CHG:
   - **Conta e identidades:** papéis, confiança, permissões, auditoria, bootstrap.
   - **Rede · Dados · Compute · Entrega · Observabilidade · Pipeline:** recursos novos, alterados,
     removidos, nomeados como o console os mostra.
   - **Regime de disponibilidade:** a fatia muda horas/mês de alguma coisa? Então muda a conta
     mais do que qualquer troca de recurso — diga.
   - **ADR:** toca/revisa qual `D-*`? **Se a fatia toca um provedor externo ou uma premissa datada
     do ADR, revalide-a agora**, com data nova: preço ainda vale? serviço ainda disponível na
     região? **e esta conta consegue invocar** (uma chamada real de custo ~zero, não só o status no
     console — cota aplicada em zero não aparece no painel de acesso)? Premissa vencida se conserta
     aqui; premissa sem data é achado — date-a.
   - **Pipeline e fluxo do projeto:** a fatia cria ou muda gate? Então muda a regra de aterrissagem
     da `feature-loop` naquele projeto (merge direto × PR) — registre como consequência.
   - **E explicitamente o que NÃO muda** — a proteção do critério de preservação (ambientes,
     recursos, dado existente).

2. **Delta de custo — despache o `infra-cost-estimator`.** Pedido com rótulos neutros, recurso a
   recurso, com **região e horas/mês**, nos dois cenários; recursos removidos entram como linhas
   negativas. Despacho nomeando os parâmetros:

   ```
   Agent(subagent_type: "infra-cost-estimator", model: "sonnet")
   ```

   O resultado vai na seção 6 como **"esta fatia adiciona/remove ~US$ X — Y /mês"**, com fonte e
   data, e com o **novo total** ao lado do total vigente do ADR. `⚠ PERGUNTA` devolvida é sua para
   resolver, não para ignorar. Se a fatia muda o dono de uma linha de custo (de uma fatura para
   outra), diga explicitamente: o total da AWS cai, o total do sistema não necessariamente.

3. **Quais trade-offs decidir** — como sparring partner: para cada decisão genuína (onde vive o
   segredo, permissões do papel, mecanismo de desligamento, região), traga opções, exponha
   trade-offs **com preço**, recomende. O resíduo vira entrada no log de decisões do CHG (mini-ADR).
   Ambiguidades 5b todas endereçadas; a que sobrar sem decisão **bloqueia** a construção.

4. **Plano de build (seção 7):** calibragem (ver E2); **quais sub-fases da fase 3** a fatia exige e
   em que ordem; **quem aplica o quê** (o bootstrap é do humano, por default — nomeie quem e com
   qual perfil); o **footprint previsto** (recursos a criar/alterar/remover, nomeados; arquivos de
   Terraform e pipeline tocados; parâmetros/segredos a preencher fora do repo), para a
   aterrissagem só confirmar.

5. **CHECKPOINT DURO — apresente e PARE.** Status do CHG → `em análise de impacto`, checkpoint
   `pendente`. O usuário pode:
   - **"segue"** → registre a aprovação no CHG e vá para a E2;
   - **ajustar** decisões → incorpore e reapresente (inclusive o delta, se mudou);
   - **devolver o card ao refinamento** — lacuna de **produto** (teto não decidido, barreira de
     acesso sem decisão, de onde se faz deploy): anote no checkpoint do CHG, status →
     `em refinamento`, pare de vez. Não se remenda produto aqui.

   **Nunca aplique sem o "segue" explícito** — e o "segue" da análise **não** é a confirmação do
   `apply`: essa vem por sub-fase, na E2. Se a análise mostrar fatia grande demais para uma volta
   (mais de duas sub-fases da fase 3, ou mudança de regime), recomende quebrar no backlog em vez de
   inchar esta.

## E2 — Construção cirúrgica (após o "segue"; status → `em construção`)

**Calibre pelo peso da fatia** — o menor mecanismo que faz o trabalho com qualidade:

| Peso | Caminho |
|---|---|
| Trivial (retenção, tag, lifecycle, limiar de alarme, uma permissão) | edite o módulo → verde de infra com `infracost diff` → plan na íntegra → confirmação → `apply` → smoke do critério |
| Média (recurso novo numa camada existente, segredo novo, mudança de pipeline) | uma sub-fase da fase 3, escopada ao módulo, com o ciclo inteiro |
| Substancial (primeira ida a produção, mudança de regime, troca de provedor) | as sub-fases da fase 3 que a fatia exige, em sequência, **checkpoint por sub-fase** — o card pode parar entre elas |

Registre a calibragem no build-log — é a lição da próxima fatia.

- **Verde de infra, sempre:** `fmt -check` + `validate` + **`trivy config`** + `plan` na íntegra +
  **`infracost diff`** contra o estado anterior, comparado com o delta prometido na E1. Divergência
  relevante (recurso fora do footprint previsto, ou linha acima de 20% / US$ 1 do delta) para no
  checkpoint da sub-fase, com as três saídas da fase 3 (corrigir o Terraform, corrigir a análise,
  aceitar com registro).
- **Trivy na fatia:** achado HIGH/CRITICAL **que a fatia introduziu** segue as três saídas do ciclo
  da fase 3. Achado em recurso que a fatia não tocou não se conserta aqui: vira item de inbox. Na
  primeira fatia de um projeto que nunca rodou o Trivy, o passivo inteiro aparece de uma vez —
  apresente a lista na E1 e decida com o usuário o que entra na fatia e o que vai para o inbox.
  Fatia que toca o pipeline de um projeto que constrói imagem confere se ele já tem os passos de
  varredura da 3.4 (`Dockerfile` e imagem); se não tem, é achado da E1, com a mesma decisão.
- **`apply` por sub-fase, com confirmação nomeada.** Bootstrap e qualquer `apply` com credencial
  elevada seguem a exceção da 3.0: a skill escreve e apresenta; o humano aplica, e o build-log diz
  quem e quando.
- **Segredos:** o valor nunca passa pelo Terraform, pelo pipeline, pelo chat nem pelo build-log.
  O parâmetro nasce vazio no Terraform; o humano o preenche pelo CLI; o build-log registra o nome e a
  data.
- **Smoke = o critério de aceite.** Cada critério observável do CHG é provado uma vez, com o
  comando ou a tela, antes de passar à sub-fase seguinte (papel assumido pelo pipeline? execute o
  workflow; réplica restaura? restaure; regime desliga? espere e meça).
- **Preservação:** ao fim, `terraform plan` vazio em **todos** os ambientes, e o que a fatia não
  tocou continua respondendo como antes (o smoke da fase 3 correspondente).
- **Tipo remoção:** a E1 vira análise reversa — footprint da fatia original (seção 9 do CHG dela)
  → dependentes no state (`terraform state list`, referências entre módulos) → limpo (destroy do
  conjunto) ou entrelaçado (remoção forward, recurso a recurso). Dado em recurso a destruir é
  **exportado e verificado** antes; `destroy` com confirmação dupla; o piso da conta depois da
  remoção vai no relatório.

## E3 — Evoluir os artefatos + relatório de entrega

O modelo vivo é atualizado **por quem construiu**, agora:

1. **Editar** (não regenerar):
   - `docs/infra/02-topology.md` — a decisão revisada (`D-*`), a conta reestimada (a linha que mudou,
     com o número do `infracost diff` e a data), gatilhos novos ou vencidos, riscos aceitos que
     mudaram, e — se a fatia aplicou guard-rails — a seção "Guard-rails";
   - `docs/infra/01-operational-profile.md` — só se uma **premissa** mudou (janela, volume, destino
     externo, restrição);
   - `docs/infra/03-build-log.md` — seção da fatia (modo evolução): calibragem, sub-fases rodadas,
     plans aplicados e por quem, Infracost × delta prometido, smokes, decisões, divergências.
2. **Histórico de revisões:** em cada artefato tocado, `{{data}} · CHG-NNN · o que mudou · por quê`.
   Se o artefato ainda não tem a seção, crie-a no rodapé.
3. **Destilar, promover, rotear — etapa terminal, não opcional.**
   - **Destilar:** `docs/infra/04-convencoes-de-infra.md` (crie se não existir) — o que a fatia
     ensinou sobre **esta conta e esta topologia**: a convenção que nasceu de um erro de `apply`,
     o parâmetro que precisa existir antes da task, a cota que bloqueou. Cada item com o problema
     concreto. É entrada obrigatória do E0 da próxima fatia, porque a próxima roda em outro chat.
   - **Promover:** o que é genérico (classe de defeito, não arquivo do projeto) sobe para
     `docs/process/melhorias-de-processo.md`, com evidência.
   - **Rotear:** achado que exige trabalho futuro vira **item de inbox** em `docs/changes/`. Gatilho:
     escreveu "pendência", "dívida", "fica para depois"? É inbox, não build-log.
4. **Relatório de entrega** (no chat + apontado no CHG): diff resumido (Terraform, pipeline,
   Dockerfile); **footprint real** vs previsto, com os identificadores dos recursos criados;
   **delta de custo real** (`infracost diff`) vs prometido; smokes por critério; `plan` vazio em
   todos os ambientes; o que foi preenchido fora do repo (nomes, não valores). Status do CHG →
   `construída`.
5. **PARE. Sem commit de entrega.** Diga, com todas as letras, que **há recursos aplicados na conta
   cujo código ainda não está versionado**, e que por isso a aterrissagem (aceite independente,
   auditoria, commit) é o próximo passo e não deve esperar — a janela entre `apply` e commit é drift
   com data marcada.

## Regras

- As duas perguntas antes de qualquer HCL: *o que muda?* e *quanto por mês?* — escritas no CHG,
  aprovadas no checkpoint. Análise sem número não é análise de infra.
- Preço de fonte viva com data, pelo agent cego; preço herdado do ADR é volume, não preço.
- Escopo é a fatia. O regime de disponibilidade da fatia é código provado, não intenção.
- Artefato dessincronizado no fim da E3 é entrega incompleta — a aterrissagem devolve.
- O aceite independente da `feature-loop` tem o que precisa: critérios observáveis, footprint
  nomeado e `plan` vazio como prova de preservação. Se o critério só é verificável com credencial,
  diga qual perfil de **leitura** o verificador deve usar.
