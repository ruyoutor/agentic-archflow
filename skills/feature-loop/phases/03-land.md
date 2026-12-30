# Fase 3 — Aterrissagem (chapéu PO — verifica e comita, não constrói)

Fecha a fatia: o que a builder entregou (`construída`, sem commit de entrega) vira mudança entregue, com o
modelo vivo auditado, o rastro completo e o **footprint** que torna a remoção futura barata. O PO
verifica e comita — **não conserta código**: lacuna encontrada aqui volta pra builder.

## Entrada

- `CHG-NNN` com seções 6–7 preenchidas pela builder (análise aprovada no checkpoint) e o relatório
  de entrega dela (diff, footprint real, resultados de teste, revisões rodadas).

## Passos

1. **Build/test verde.** Rode a suíte **completa** do projeto você mesmo (não confie só no relatório).
   Vermelho → volta pra builder com o sinal; não aterrisse no vermelho.

2. **Auditar a sincronização do modelo vivo.** A builder evoluiu os próprios artefatos (é a fase E3
   dela); aqui se **confere**, não se escreve:
   - `docs/ddd/02-tactical.md` — reflete agregado/VO/invariante mudado? Entrada no histórico de revisões com o CHG?
   - `docs/ddd/03-architecture.md` — ADR criado/revisado registrado?
   - `docs/api/openapi.yaml` — contrato bate com o código?
   - `docs/ui/03-design-system.md` + specs — componente/tela tocado refletido?
   - Build-log da builder — seção da fatia presente?
   Artefato dessincronizado é entrega incompleta da builder — devolva pra ela fechar. A feature-loop
   só edita `docs/changes/`.

2b. **Conferir os commits de congelamento.** A builder entrega sem commitar **a entrega**, mas tem
   uma exceção nomeada: pode commitar o **spec/contratos** antes de despachar os agents (é o
   congelamento do contrato de convergência, e o hash é o registro da versão). Rode
   `git log --oneline <base>..HEAD` e `git show --stat` em cada commit pré-existente da fatia:
   - só podem tocar **artefato** (`docs/`), salvo o commit do **golden temporário** (passo 2c), que só
     toca teste e `testdata/tmp-chg-NNN/` — **código de produção num commit de congelamento é
     violação da separação de deveres**, e a fatia volta pra builder;
   - o par "congela spec" → "correções expostas pela construção" é o histórico esperado, e o segundo
     commit é leitura útil: é o que a construção ensinou ao spec.

2c. **Conferir o golden temporário.** A builder responde na seção 6 se a preservação precisava de um
   (critério em `ddd-architect/phases/evolution.md`, E1). Só para fatia que passou pela `ddd-architect`:
   - resposta ausente → volta pra builder;
   - **sobrou golden na árvore** → volta pra builder apagar. Tem de sair vazio (busca no disco, porque
     a remoção ainda não foi commitada e `git ls-files` listaria o arquivo apagado):
     `find . -iname '*tmp[-_]chg[-_]*' -not -path '*/node_modules/*' -not -path './.git/*'`;
   - se existiu, o CHG traz o hash do commit dele. Passe o hash ao verificador de aceite (passo 5), que
     pode lê-lo com `git show`. Merge com squash descarta esse commit: use merge commit ou fast-forward.

3. **Registrar o footprint (seção 9 do CHG).** Consolide, do relatório da builder + do diff **da fatia
   inteira** (`git diff <base>...HEAD` mais o working tree — não só `git diff`, que perderia o que já
   foi congelado em commit):
   código adicionado/alterado, campos/endpoints de contrato (aditivo ou breaking), dados/migração,
   dependências externas, e o **risco de entrelaçamento**. É o que o protocolo de remoção lê depois
   pra decidir entre revert limpo e remoção cirúrgica. Capriche — o "eu do futuro" agradece.

4. **Conferir a revisão de defeito de código.** O relatório da builder deve mostrar `review-go` /
   `code-review` rodados nos checkpoints dela. Se a mudança é significativa e não foi coberta, rode
   `code-review` agora. Achados que exigem mudança de código **voltam pra builder** (retrabalho na
   fase E2 dela); achados aceitos-como-estão ficam documentados com justificativa no CHG.

4b. **Conferir o enxugamento dos testes.** O build-log da fatia traz os casos antes e depois do corte e as
   linhas de teste e de produção adicionadas (regra na E2 do modo evolução de cada builder). Ausente, ou
   com repetição evidente nos casos novos → volta pra builder. Corte nunca remove prova de critério de
   aceite.

5. **Aceite independente (separação de deveres).** Despache o agent **`feature-loop-acceptance-verifier`**
   — contexto fresco, cego ao raciocínio do build, **read-only**. Passe o caminho do `CHG-NNN` e os
   arquivos tocados; ele valida cada critério de aceite (seção 3), incluindo **preservação**, com
   evidência `file:line`, e devolve PASS/FAIL/CONCERN + lacunas. **O orquestrador adjudica** o parecer
   (o verificador pode errar — cheque contra o código antes de aceitar um FAIL ou descartar um PASS).
   Lacuna real confirmada volta pra builder.

6. **Commit referenciando o ID.** `<tipo>: <descrição> (CHG-NNN)`. Atômico — **atômico por natureza,
   não por contagem**: a fatia pode chegar aqui com os commits de congelamento de spec já feitos pela
   builder (passo 2b), e o que você comita é a **entrega** (código + artefatos evoluídos). Todos os
   commits da fatia carregam o `CHG-NNN`. **O humano é a autoridade de merge** — confirme antes de
   commit/push/PR (regra global). O agente nunca se auto-autoriza ação externa.

7. **Verificação ao vivo.** Suba o app e observe o critério de aceite acontecendo de verdade (não só
   teste verde). Registre o que viu na seção 8.

8. **Atualizar o registro.** Mova o CHG pra "Entregues" no `backlog.md`; status → `entregue`; preencha
   a seção 8 (rastros: artefatos, commit, verificação).

## Saída

- Mudança entregue, build/test verde, app verificado.
- `CHG-NNN` com seções 8 (rastros) e 9 (footprint) preenchidas; status `entregue`.
- Modelo vivo auditado e `backlog.md` sincronizado.

## Regras

- **Aterrissagem não conserta.** Qualquer lacuna (teste vermelho, artefato dessincronizado, achado de
  review, FAIL de aceite) volta pra builder — o PO não abre código nem "dá um jeitinho".
- Sem footprint, não há entrega. É o que diferencia uma feature removível de uma irreversível.
- Verificação ao vivo é obrigatória — teste verde não é a mesma coisa que feature funcionando.
- Artefato vivo dessincronizado não passa — a próxima fatia lê dele.
