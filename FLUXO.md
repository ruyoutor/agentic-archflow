# Fluxo de trabalho — qualidade e economia de tokens

Para quem evolui um sistema com as skills deste repo, depois da v1. Para arrancar do zero, o guia é
o [`KICKOFF.md`](./KICKOFF.md). Este documento mostra como operar o regime permanente: o que roda em
cada sessão do Claude Code, o que você decide, e para onde os tokens vão.

A ideia central cabe numa frase: **cada raia roda numa sessão própria, e a sessão seguinte herda
apenas o card (`CHG-NNN`)**. O resto deste guia é consequência disso.

## O fluxo em uma figura

```mermaid
flowchart TD
    D(["Demanda nova ou item do inbox"]) --> S1

    S1["SESSÃO 1 · Refino<br/>feature-loop, fases 1 e 2<br/>sai: card com história, critérios e mockup"]
    S1 --> G1{{"PORTÃO 1<br/>você aprova a história"}}
    G1 --> E1

    subgraph B["SESSÃO 2 · Backend · ddd-architect"]
        E1["E0 e E1 · lê o modelo vivo<br/>e escreve a análise de impacto no card"]
        E1 --> G2{{"PORTÃO 2<br/>você dá o segue"}}
        G2 --> E2["E2 e E3 · contrato congelado,<br/>código e teste em paralelo,<br/>suíte inteira, artefatos evoluídos"]
    end

    E2 --> U["SESSÃO 3 · Front<br/>ui-architect, mesmo desenho<br/>com o seu segue no meio<br/>só quando a fatia tem interface"]
    U --> S4["SESSÃO 4 · Aterrissagem<br/>feature-loop, fase 3<br/>suíte, auditoria, aceite independente"]
    S4 --> G3{{"PORTÃO 3<br/>você autoriza commit e merge"}}
    G3 --> F(["Fatia entregue"])

    G2 -. "lacuna de produto:<br/>o card volta" .-> S1
    S4 -. "lacuna de construção:<br/>volta para quem construiu" .-> E2
    F -. "a cada punhado de fatias" .-> M["Manutenção<br/>re-triagem do inbox e colheita das convenções"]
```

Retângulo é uma sessão do Claude Code. Hexágono é uma decisão sua. Linha tracejada é retorno: voltar
o card é o mecanismo funcionando, e custa menos que construir sobre dúvida.

Fatia que toca infraestrutura passa pela `infra-architect` em modo evolução, no lugar ou antes do
backend, com o mesmo desenho (análise de impacto, seu "segue", construção).

## Uma sessão por raia

| Sessão | Skill | O que ela lê | O que ela delega | O que sai |
|---|---|---|---|---|
| 1 · Refino | `feature-loop` | o board, os itens do inbox da área, trechos do modelo vivo | mockup de UX e parecer de domínio, a agents | card `pronta para desenvolvimento`, mockup, branch da fatia |
| 2 · Backend | `ddd-architect` | o card, estratégico, tático, ADRs, OpenAPI, convenções, o código da vizinhança | código e teste, a agents cegos entre si | código, testes, artefatos evoluídos, card `construída` |
| 3 · Front | `ui-architect` | o card e o mockup, a OpenAPI real, design system, convenções, os specs das telas tocadas | código e teste de componente, a agents cegos entre si | componentes, testes, specs, card `construída` |
| 4 · Aterrissagem | `feature-loop` | o card e o diff da fatia | o aceite, a um agent que não viu a construção | commit, card `entregue`, board atualizado |

Os prompts de abertura de cada sessão estão no [`README.md`](./README.md), em "Evoluir um projeto
existente".

**Por que sessão nova, e não continuar na mesma.** Cada raia precisa de uma leitura diferente, e o
que a raia anterior leu vira peso morto na seguinte. As skills já escrevem no card tudo o que a
próxima raia precisa; o que ficou só no chat não era para passar adiante. Há também um motivo de
qualidade: quem aterrissa não deve carregar o raciocínio de quem construiu.

## Os três portões

O fluxo tem três momentos em que nada anda sem você. São poucos de propósito, então vale gastar
atenção neles.

1. **A história.** Confira se os critérios de aceite são verificáveis, se há critério de
   preservação, e se a fatia é a menor que entrega valor. Card grande demais se resolve aqui,
   quebrando em duas fatias; depois fica caro.
2. **O "segue".** A análise de impacto diz o que muda, o que não muda e quais trade-offs foram
   decididos. Leia a lista do que **não** muda com o mesmo cuidado do resto: é ela que protege o que
   já funciona. Decisão que você não entendeu não recebe "segue".
3. **Commit e merge.** O aceite independente já rodou e a aplicação foi verificada ao vivo. Você
   confere o parecer do aceite e o footprint, e autoriza.

## Para onde vão os tokens

Quatro parcelas, da mais fácil de esquecer à mais visível.

| Parcela | O que é | O que a controla |
|---|---|---|
| Abertura | tudo que entra antes da sua primeira mensagem: ferramentas, conectores, skills, agents, memória | a configuração do ambiente, por projeto |
| Leitura obrigatória | o que a skill manda ler ao começar a raia | o tamanho dos artefatos e a regra de leitura da skill |
| Registros | board, inbox, build-log, convenções, cards | se o que já venceu sai do arquivo vivo |
| Trabalho | código lido, saída de teste, idas e vindas | o tamanho da fatia |

> **Caso medido** (um projeto com cinco meses de fatias, dezembro de 2026; tokens estimados por
> bytes ÷ 4):
> - A abertura consumia 103 mil tokens de uma janela de 400 mil, com cerca de 60 servidores MCP e
>   107 skills carregados. O projeto em si respondia por 3,8 mil.
> - Os dois build-logs somavam 253 KB e eram lidos inteiros a cada fatia. Com leitura dirigida, a
>   leitura fixa do backend caiu de cerca de 115 mil para 80 mil tokens.
> - O board tinha 40,7 KB, 70% de narrativa vencida. Separado do histórico, ficou com 12 KB.
> - O inbox tinha 207 KB e 227 itens, 14 deles com marca de destino: item triado não saía do
>   arquivo.
> - Os dois maiores cards passavam de 98 KB, mais do que cabe numa leitura só.

## Regras de economia

1. **Ambiente enxuto por projeto.** Desligue no projeto os plugins e conectores que ele não usa:
   `enabledPlugins` com `false` em `.claude/settings.local.json`, e o comando `/mcp` para os
   servidores. Confira o resultado com `/context` numa sessão nova. É o único ajuste que vale para
   todas as sessões de uma vez.
2. **Sessão nova a cada raia.** O card é a passagem de bastão.
3. **Modelo por sessão.** Use o modelo mais forte que você tem onde há análise de impacto e
   trade-off (sessões 2 e 3). Refino e aterrissagem rodam bem um degrau abaixo. Escolha ao abrir a
   sessão: trocar no meio descarta o cache e repaga o contexto inteiro.
4. **Modelo por agent.** Os agents declaram o modelo no próprio arquivo: os geradores de código e
   teste em Sonnet, porque trabalham sobre contrato congelado e a convergência entre os dois é a
   rede; o aceite em Opus, porque é julgamento. O parâmetro `model` na chamada sobrepõe o do
   arquivo.
5. **Leitura dirigida.** Do build-log, as seções das fatias vizinhas e a última. Dos specs de tela,
   os das telas tocadas. Do inbox, os itens da área da história. As convenções (`05`) são lidas
   inteiras, sempre: é nelas que mora o que as fatias anteriores pagaram para aprender.
6. **Registro vivo separado do histórico.** O board guarda a fila e o que está em andamento; a
   narrativa das priorizações passadas vai para um arquivo de histórico. Hoje isso é manual.
7. **Fatia pequena.** É a regra que mais pesa, e pesa nos dois sentidos: fatia grande gasta mais em
   todas as raias e reprova mais no aceite.
8. **Checkpoint respondido logo.** Sessão parada além da validade do cache repaga o contexto inteiro
   ao voltar. Se for demorar, tudo bem: o card guarda o estado, e uma sessão nova retoma dele.

## O que não se corta

Economia de tokens que tira um destes itens sai mais cara na fatia seguinte.

- O checkpoint da análise de impacto, antes de qualquer código.
- O contrato congelado e os dois agents cegos entre si, um escrevendo o código e outro o teste.
- A suíte inteira, e não só os testes da fatia.
- O aceite por um agent que não participou da construção.
- A verificação ao vivo: teste verde não é o mesmo que a feature funcionando.
- A destilação no `05` ao fechar a fatia. É ela que permite não reler o build-log.

## Sinais de alerta

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `/context` acima de um quarto da janela antes da primeira mensagem | ambiente carregado demais | regra 1 |
| Mais da metade da janela usada antes de a construção começar | leitura obrigatória inchada, ou card grande | regras 5 e 6; conferir o tamanho do card |
| O card não cabe numa leitura (cerca de 25 mil tokens, perto de 100 KB) | fatia grande, ou diário de construção escrito no card | quebrar a fatia; o diário vai para o build-log |
| O aceite reprova duas vezes na mesma fatia | critérios vagos, ou fatia larga | devolver ao refino |
| O inbox cresce e nada sai dele | item triado não é marcado nem arquivado | re-triagem em lote |
| A sessão compactou o contexto no meio da construção | fatia grande demais para uma sessão | fechar no próximo checkpoint e retomar pelo card |

## Manutenção

De tempos em tempos, fora do fluxo de uma fatia:

- **Re-triar o inbox em lote** pela `feature-loop`, e tirar do arquivo o que já teve destino.
- **Colher as convenções**: o que subiu para a skill sai do `05` do projeto e do
  `melhorias-de-processo.md`, com a referência de onde foi aplicado. O caminho está no
  [`README.md`](./README.md), em "Como estas skills evoluem".
- **Conferir a abertura** com `/context`, porque conectores e plugins novos entram sem avisar.
