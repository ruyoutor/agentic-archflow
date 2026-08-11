# Fase 1 — Refinamento de produto (chapéu PO)

Transforma uma demanda crua numa **história pronta pra desenvolvimento**: problema, valor, critérios
de aceite, fatia mínima e — quando a fatia tem superfície de UI — o mockup de UX. **Não** abre código
de produto nem decide solução técnica — isso é trabalho da builder, na análise de impacto. O produto
desta fase é um `CHG-NNN` que uma builder consegue pegar e responder sozinha "o que precisa mudar?".

## Passos

1. **Capturar a demanda crua.** Na voz do usuário, sem traduzir pra solução. Registre no inbox do
   `backlog.md` se ainda não estiver.

2. **Classificar o tipo** — explicitamente, confirmando com o usuário (não inferir do enunciado):
   - **feature nova** — capacidade que não existe.
   - **mudança de comportamento** — a feature existe, a regra muda.
   - **remoção** — tirar algo (segue `phases/removal.md`).
   - **bug** — comportamento errado vs. o esperado.

   Caso de fronteira comum: "quero ver X de outro jeito / com um filtro" costuma ser **feature nova**
   (capacidade de visão nova), não mudança — confirme.

3. **Articular o job-to-be-done.** "Como {ator}, quero {capacidade}, para {resultado}." O *para* é o
   que importa — é o valor. Se não está claro por que dói hoje, pergunte antes de seguir.

4. **Escrever o contexto de produto.** O que o usuário do produto vive hoje, o que muda pra ele com
   a mudança, e o objetivo em uma frase. É o que dá à builder o *porquê* sem ela precisar adivinhar.
   Product-only: nenhum nome de endpoint, campo, agregado ou componente aqui.

5. **Definir o valor / hipótese.** Que decisão fica melhor, que dor some. Para projeto pessoal, basta
   uma frase honesta — não force métrica.

6. **Escrever o critério de aceite testável.** Em forma "dado/quando/então", observável. **Sempre**
   incluir um critério de *preservação*: o que NÃO pode mudar (o comportamento existente que continua
   funcionando). É com esses critérios que o `feature-loop-acceptance-verifier` vai trabalhar na
   aterrissagem — critério vago hoje é aceite inverificável depois.

7. **Fatiar.** A fatia é o menor vertical que entrega valor de verdade. Se não cabe numa volta, a
   demanda é um **épico**: liste as histórias sequenciais no backlog e marque qual é esta. Evite fatia
   que só entrega "metade da camada" (ex.: só backend sem nada observável).

   > **Refactor habilitador não é fatia própria.** Quando a mudança pede antes um ponto de extensão,
   > uma generalização ou uma limpeza, isso entra como **etapa faseada no plano de build** (seção 7)
   > da fatia que o justifica, com gate entre as etapas — não vira card separado. Motivo: ponto de
   > extensão sem segunda implementação é **generalidade especulativa**, e é a segunda implementação
   > que prova a forma do ponto de extensão.
   > **Exceção:** vira fatia própria quando a segunda implementação é genuinamente incerta **e** o
   > refactor tem valor autônomo (ex.: destrava um teste hoje impossível).
   > Corolário: a taxonomia continua com quatro tipos — trabalho puramente habilitador é **absorvido
   > pela fatia que o justifica**, não ganha tipo próprio.

7b. **Viabilidade econômica/operacional** — só quando a mudança introduz **custo recorrente** de
    operação (serviço pago, infra nova, quota, chamada de modelo). O gatilho é a existência do custo,
    não o tamanho da fatia; se não há custo recorrente, pule sem cerimônia.

    Modele **por cenário de uso real**, separando **desenvolvimento** de **produção** — são volumes
    diferentes, e ignorar isso esconde a decisão. Nota de calibração: a conclusão útil quase nunca é
    o número absoluto, é **qual cenário domina**. Foi o desenvolvimento dominar a produção em ~10×
    que produziu a decisão que ninguém tinha visto.

    Custo recorrente é **insumo de decisão de produto** ("queremos, e quando?"), por isso mora aqui —
    e não vira desenho técnico: *como* baratear é da builder.

8. **Separar as ambiguidades em três montes** (seção 5 do spec):
   - **De produto** ("é esse o corte certo?", "o que o usuário espera ver quando X?") — deliberadas
     **aqui**, como sparring partner: traga opções, exponha trade-offs, recomende. O resíduo vira
     entrada no log de decisões do CHG (pergunta → opções pesadas → decisão → porquê).
   - **Técnicas** ("o que entra no cálculo quando filtro X?", "isso muda invariante?", "onde vive
     esse estado?") — **não decida e não chute**: registre-as explicitamente **para a builder
     responder** na análise de impacto, com o código à mão. Listá-las bem é metade do trabalho da
     triagem.
   - **De domínio/matéria** ("esse conceito existe na área?", "um ciclo de treino deveria ter fim?",
     "entre A e B, o que a literatura diz?") — **NÃO são da builder.** A builder tem o código à mão,
     não o conhecimento do assunto; despachá-las para ela é pedir chute com outro chapéu. Se o
     projeto tiver um **agent especialista de domínio** (ver passo 8b), despache. Se não tiver,
     registre na 5b como hoje e **marque que é dúvida de matéria, não de engenharia** — para não
     induzir a builder a inventar.

   > **Como distinguir domínio de técnica, quando não estiver óbvio:** pergunte-se se a resposta
   > mudaria caso o sistema fosse escrito em outra linguagem, ou não existisse. Se mudaria, é
   > técnica. Se a resposta seria a mesma para qualquer software do ramo — ou para nenhum software —
   > é domínio.

   **E o que não é ambiguidade: os insumos técnicos (seção 5c).** O refinamento levanta **fatos**
   sobre o mundo externo que a builder vai precisar e que já estão respondidos — "a API rejeita o
   parâmetro X", "esse endpoint não existe naquele provedor", "o mínimo cacheável é N tokens". Não
   são perguntas, e empurrá-los para a 5b faz a builder gastar tempo "respondendo" o que já estava
   respondido. Registre na **5c** com a fonte.

   > **Fronteira que impede o PO de invadir a builder — vale reler antes de escrever na 5c:** a 5c
   > registra **restrição observável do mundo externo; nunca decisão de design**. *"A API rejeita
   > `temperature`"* é 5c. *"Então usamos `effort` no lugar"* é da builder, e escrever isso aqui é o
   > PO decidindo o como.

8b. **Consultar o especialista de domínio** (quando o passo 8 produziu ambiguidade de matéria **e**
    o projeto tem o agent). Despache passando: a pergunta com o trecho do CHG onde ela aparece, o
    caminho do corpus (`docs/references/`) e o glossário/mini-mundo. Ele devolve um parecer em
    `docs/references/pareceres/PAR-NNN-<slug>.md` com **veredito, mecanismo, citação rastreável,
    condição de inversão** e — crucialmente — **o que fica na mão do PO**.

    Três cuidados:
    - **O parecer não decide produto.** Se ele disser "o domínio não determina isso", isso vira
      ambiguidade **de produto** e volta ao passo 8, primeiro monte, para ser deliberada com o
      usuário. Converter paralisia em decisão consciente é o principal serviço do especialista.
    - **Referencie o parecer no CHG**, junto da ambiguidade que ele resolveu. O card fica auditável
      e a decisão, rastreável meses depois.
    - **Ambiguidade de domínio pode não caber nesta fatia.** Se a resposta revelar um gap de
      modelagem, isso é achado — vai para o inbox ou vira card próprio, não incha a fatia corrente.

9. **Mockup de UX (quando a fatia tem superfície de UI).** Despache o agent **`ux-mockup-designer`**
   passando: caminho do CHG, `docs/ui/` (design system, specs, telas existentes), o contrato OpenAPI
   e **o meio** (ver abaixo).

   > **O meio é decisão sua, e o default é ASCII.** Peça o **modo renderizado** (HTML, aberto no
   > aparelho) só quando a ambiguidade de produto em deliberação for **ela própria visual** — duas
   > opções que diferem só em aparência, ou o usuário dizendo que precisa ver para escolher. "A
   > história tem UI" **não** é gatilho: todas têm. Passe o gatilho no prompt; o agent registra o meio
   > escolhido e o porquê no mockup.
   Ele devolve um mockup product-side em `docs/changes/mockups/CHG-NNN-<slug>.md` — wireframe, estados,
   copy, proveniência de dados e superfície testável sugerida — **rotulado construível/aspiracional**.
   Apense a referência na seção de mockup do CHG. Revise com o usuário: o mockup é a intenção de
   interface da história; a `ui-architect` o promove a spec de componente na análise de impacto.
   Fatia sem UI pula este passo sem cerimônia.

10. **Escrever o `CHG-NNN`** a partir do template, criar/atualizar o `backlog.md` (status
    `em refinamento`), apresentar, **pausar**.

## Modo lote (refino assíncrono — o PO trabalha o inbox sozinho)

Disparo: o usuário pede pra **triar o inbox em lote** (ou "refino assíncrono"). O objetivo é
transformar um inbox cheio de ideias cruas em histórias revisáveis **sem bloquear em cada uma** —
o usuário decide depois, em batch. Diferenças em relação ao modo padrão:

- **Processe item a item do inbox, sem pausar entre itens.** Os passos 1–7 e 9–10 valem iguais.
- **Passo 8 muda: recomendar sozinho, decidir nunca.** Pra cada ambiguidade de produto, em vez de
  deliberar no chat, registre no log de decisões as opções, os trade-offs e a **sua recomendação**,
  com aprovação marcada `recomendação pendente de aprovação`. A decisão continua do usuário — só que
  assíncrona (ver `phases/02-ready.md`). Ambiguidade técnica segue igual: listada na 5b pra builder.
- **Status final de cada item: `aguardando revisão`** (não `pronta para desenvolvimento` — sem
  aprovação humana não há DoR fechada).
- **Mockup de UX roda normalmente** (passo 9) — é product-side e revisável junto com a história.
- **Questione os cards parados.** Ao passar pelo inbox/board, item antigo merece "isso ainda vale?"
  — registre a data do refino no CHG; história envelhece quando o produto anda.
- **Feche o lote com um resumo:** N histórias refinadas, e por história as decisões pendentes de
  aprovação — é o que o usuário vai revisar em batch.

## Saída

- `docs/changes/CHG-NNN-<slug>.md` com seções 1–5 preenchidas (+ mockup, quando houver UI).
- `docs/changes/backlog.md` atualizado.
- No modo lote: um CHG por item do inbox, todos `aguardando revisão`, + o resumo do lote.

## Regras

- Não proponha solução técnica nem nomes de endpoint/campo/agregado. O *como* é da builder.
- Critério de aceite sem o item de preservação é incompleto — toda evolução protege o que já existe.
- Ambiguidade de produto se delibera aqui; ambiguidade técnica se registra pra builder. Nenhuma se chuta.
- O mockup é intenção de produto, não spec de implementação — quem o promove a spec é a `ui-architect`.
- Calibre a cerimônia pelo tamanho do projeto. O spec leve basta; campos de PM/PO pleno ficam vazios.
