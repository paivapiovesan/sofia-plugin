---
name: fechamento-mensal
description: "Fecha o MÊS da carteira no NEXT Finance e entrega um RELATÓRIO GERENCIAL do que REALMENTE aconteceu (só realizado): resultado do mês (receitas realizadas − despesas INCORRIDAS), despesas incorridas por categoria/plano de contas, fluxo de caixa do mês (entrou × saiu), inadimplência do período e, em carteiras com Business, FATURADO × RECEBIDO (eficiência de cobrança). Adapta o formato a PF ou PJ automaticamente (pelo tipo_pessoa da carteira): em PJ fala faturamento/margem/top clientes/faturado×recebido; em PF fala receitas por fonte/superávit/taxa de sobra (sem clientes). Diferente do painel-financeiro (retrato de AGORA + projeção à frente), aqui o olhar é RETROSPECTIVO. NÃO usa previsto/orçamento/Despesas Periódicas — isso é planejamento, não entra num mês já fechado. Coleta com as ferramentas de leitura, não grava nada, e entrega um artefato HTML com os números reais (nunca inventados). Use sempre que o usuário disser \"fechamento do mês\", \"fecha outubro/setembro\", \"relatório mensal\", \"como fechou o mês\", \"resultado do mês\", \"DRE do mês\", \"demonstrativo do mês\", \"quanto gastei no mês\", \"faturei x recebi\", \"relatório gerencial\". Acione mesmo sem a palavra \"skill\"."
---

# Fechamento mensal

Entrega o **retrato de um mês fechado**: o que entrou, o que saiu, o resultado, e se bateu o previsto. É uma skill de **leitura** — não grava nada; o cuidado é **fidelidade aos números** (nunca inventar) e deixar claro quando um dado não veio. Complementa o `painel-financeiro` (que olha o AGORA e projeta à frente) com o olhar **retrospectivo e de controle**.

## Contexto

- **Qual mês:** confirme. Default: o **mês anterior** (último mês fechado). Se o usuário disser "fecha outubro" ou "o mês passado", use esse. Aceite "AAAA-MM".
- **Carteira:** confirme antes de montar; use a que ele já estava operando se não disser.
- **PF ou PJ (decide o formato do relatório):** `selecionar_carteira` retorna **`tipo_pessoa`** — `"PJ"` (correntista com CNPJ, ex.: empresa) ou `"PF"` (CPF, ex.: pessoa). É o sinal **autoritativo** (vem do documento do correntista; o número nunca é exposto). Se vier **`null`** (ex.: conector hospedado), use o **fallback**: faturamento no período (`listar_documentos_emitidos` > 0) ou `PossuiBusiness` → trate como **PJ**; senão **PF**.
  - **PJ:** receita = **faturamento** (NFS-e/competência); **margem** = resultado ÷ faturamento; inclui **faturado × recebido**, **top clientes** e **inadimplência**.
  - **PF:** receita = **receitas realizadas por fonte** (salário, aluguéis, rendimentos…); **taxa de sobra** = superávit ÷ receita; **não** há faturado×recebido nem top clientes (omita). "Resultado" chama-se **superávit**.
- **Idioma:** português brasileiro.
- **Data da transação:** toda análise é **pela data da transação** (no cartão, a data da fatura) — não pela emissão. É assim que o NEXT calcula; mantenha a consistência.
- **Regra de ouro:** todo número vem de uma tool. **Nunca invente, arredonde para "parecer melhor", nem preencha lacuna com estimativa.** Dado que não veio = "—" com nota.

## Fase 1 — Coletar (leitura, pode paralelizar)

Garanta a sessão (`login` + `selecionar_carteira`). Defina o intervalo do mês (1º ao último dia). Colete o que existir — **omita blocos que não se aplicam** à carteira (uma PF pode não ter faturamento):

| Bloco | Ferramenta(s) | Observação |
|---|---|---|
| **Despesas INCORRIDAS por categoria** | `buscar_lancamentos` (`apenas_despesas=true`, `excluir_previsoes=true`, do mês) | use o `por_plano_de_contas` do retorno — é o realizado agrupado por plano; `totais.despesas` é o total |
| **Receitas realizadas** | `buscar_lancamentos` (`apenas_receitas=true`, `excluir_previsoes=true`, do mês) | o que de fato entrou no mês; base do RESULTADO junto com as despesas incorridas |
| **Faturamento (só PJ)** | `listar_documentos_emitidos` (`resumo_apenas=true`, data_inicio/fim do mês) | emitido no mês, por tipo/cliente/item; o `por_cliente_top` vira os **top clientes** |
| **Receitas por fonte (PF)** | o `por_plano_de_contas` do `buscar_lancamentos` (apenas_receitas) | em PF, agrupe a receita realizada por fonte (Salário, Aluguel PF/PJ, Rendimentos…) — substitui "top clientes" |
| **Recebido / inadimplência (só PJ)** | `buscar_contas_a_receber` + `listar_inadimplentes` | cruzar com o faturado → FATURADO × RECEBIDO e o que virou inadimplência. **Em PF, omita** |
| **Saldo/patrimônio** | `saldo_carteira` (data = último dia do mês) | foto do fim do mês |
| **Pendências** | `listar_conciliacoes` | conciliações abertas (lançamentos ainda não no fluxo) |

Colete em paralelo quando possível. **Degradação graciosa:** se uma tool falhar (timeout/erro), **não trave** o relatório — monte os blocos que vieram e marque o faltante com nota curta. Respeite **moeda** (não some BRL com USD) e **sinal** (negativo = saída).

> **Acumulado do ano (YTD), só para o primeiro painel.** Para a visão mês × ano, repita as duas consultas de totais (**despesas incorridas** e **receitas/faturamento**) com o período **1º de janeiro → fim do mês de referência**. Dicas: (1) `buscar_lancamentos` calcula os **agregados (`totais`, `por_plano_de_contas`) sobre TODO o conjunto filtrado, não só a página** — então para o YTD basta `limite=1` (traz os totais sem a lista gigante de lançamentos); (2) `listar_documentos_emitidos` do YTD já devolve o **total do ano E a quebra `por_mes`** numa única chamada — use o mês de referência de dentro dela e o total como YTD (não precisa de duas chamadas para faturamento). Os detalhamentos (categorias, top clientes, inadimplência) continuam **só do mês** — não traga YTD por categoria.

> **Mês fechado = SÓ REALIZADO.** O fechamento mostra o que **de fato aconteceu**: despesas INCORRIDAS e receitas realizadas. **NÃO** use `conferir_previsto_realizado` / Despesas Periódicas aqui — "Despesa Periódica" é um **planejamento** (para lançar automático em Contas a Pagar, sem redigitar todo mês) e **não entra** na análise de um mês já fechado; o "previsto" não é a despesa do mês. (Controle orçamentário / previsto × realizado é uma análise SEPARADA, de acompanhamento do mês corrente — não faz parte deste relatório.)
>
> **Despesa por plano vem das DIVISÕES.** Muitos lançamentos (folha, impostos, FGTS) têm o plano vazio no nível raiz mas preenchido nas **divisões**; o `por_plano_de_contas` do `buscar_lancamentos` já resolve isso e **não cria bucket "(sem plano)"**. Se mesmo assim aparecer despesa sem plano, trate como **pendência de cadastro** e **liste os itens** (o usuário vai querer corrigir) — não invente uma categoria.

## Fase 2 — Montar o relatório (artefato HTML)

Antes de escrever o HTML, **carregue `artifact-design` e `dataviz`**. Entregue **um artefato HTML** com, na ordem:

1. **Cabeçalho** — carteira, **mês de referência**, data/hora da geração.
2. **Resultado — mês × ano (KPIs)** — o **primeiro painel** traz DUAS colunas lado a lado: **Mês** (o mês de referência) e **Ano — YTD** (1º de janeiro até o fim do mês de referência, ex.: set → Jan–Set). Em cada coluna: Receita (**faturamento** em PJ / **receitas realizadas** em PF), **Despesas incorridas**, **Resultado** (em PJ "Resultado"; em **PF "Superávit"**; verde se positivo / vermelho se negativo) e **margem %** (em **PF, "taxa de sobra"** = superávit ÷ receita). Acrescente a **média mensal do ano** (÷ nº de meses) para contextualizar o mês contra a média. Esta visão mês × ano fica **só no primeiro painel** — os demais blocos continuam focados no mês. Números grandes só onde são o ponto.
3. **Despesas incorridas por categoria** — top planos de contas do mês (barras horizontais), com o % do total. Vem do `por_plano_de_contas` (realizado). Sem "(sem plano)"; se houver, listar como pendência.
4. **Receita do mês** — em **PJ**: **top clientes por faturamento** (com % do faturamento do mês). Em **PF**: **receitas por fonte** (Salário, Aluguéis, Rendimentos…, com % da receita do mês) — não há clientes.
5. **Fluxo do mês** — entrou × saiu (caixa) e o líquido; se útil, a evolução do saldo ao longo do mês.
6. **Faturado × recebido + inadimplência (só PJ)** — emitido no mês × efetivamente recebido, **quanto virou inadimplência** (eficiência de cobrança) e o aberto por faixa de aging. **Em PF, omita todo este bloco.**
7. **Destaques & pendências** — 3–5 bullets: maior despesa por categoria, maior fornecedor, conciliações abertas, títulos vencidos, e **lançamentos sem plano de contas** (se houver). Factual, sem opinião travestida de recomendação.

Regras do artefato:
- **Cores da marca SofIA** (verde-salvia + terracota sobre neutro quente); tema claro e escuro; responsivo em telas estreitas.
- **Semântica de cor:** resultado/variância positiva em verde, negativa/estouro em tom de alerta — separado do acento decorativo.
- **Gráficos na escala real** — cada rótulo nomeia um valor que o gráfico alcança; texto legível nos dois temas.
- **Rodapé com procedência:** "Gerado por SofIA · NEXT Finance · <data>" + linha dizendo que reflete os dados da carteira naquele fechamento.
- **Sem número inventado:** bloco sem dado → omita ou mostre "—" com a nota do porquê.

Depois de publicar, **resuma em 2–4 linhas** o fechamento (ex.: "Setembro: faturamento R$ X, despesas incorridas R$ Y, **resultado +R$ Z**; maior categoria: Serviços de Terceiros R$ W; faturado R$ A × recebido R$ B, R$ C em atraso"). O resumo aponta para o relatório, não o substitui.

## O que sempre fazer

- Confirmar o **mês** e a **carteira** antes de montar.
- No **primeiro painel**, mostrar **mês × ano (YTD)** lado a lado + a média mensal do ano; os demais blocos ficam só no mês.
- Calcular o **resultado** = receitas realizadas − despesas incorridas (deixando claro o critério: competência/faturado × caixa/recebido).
- Usar o `por_plano_de_contas` do `buscar_lancamentos` para as despesas por categoria (realizado, resolve divisões).
- Basear **todo** número numa tool; marcar lacuna quando faltar.
- Somar por moeda; respeitar o sinal.
- Omitir blocos que não se aplicam (PF sem faturamento → sem Faturado × recebido).

## O que nunca fazer

- Nunca inventar/estimar/"ajustar" número para o fechamento ficar melhor.
- Nunca misturar moedas num mesmo total.
- Nunca gravar nada — é só leitura.
- Nunca apresentar a leitura do mês como recomendação de investimento/decisão; é apoio à gestão.
- Nunca travar o relatório inteiro porque uma consulta falhou — degrade com aviso.

## Casos extremos

- **Mês corrente (ainda aberto):** avise que é **parcial** (até hoje) e rotule como "prévia do fechamento".
- **Carteira PF (`tipo_pessoa:"PF"`):** receita = receitas realizadas **por fonte**; "Resultado" vira **Superávit** e "margem" vira **taxa de sobra**; **omita** Faturado × recebido, top clientes e inadimplência. Mesmo uma PF pode ter aluguéis/CRX — mas não há NFS-e, então nada de faturamento.
- **`tipo_pessoa` veio `null`:** conector sem o documento da carteira (ex.: hospedado). Caia no fallback: faturamento no mês > 0 ou `PossuiBusiness` → PJ; senão PF. Nunca peça o CPF/CNPJ ao usuário só para classificar.
- **Pediram o previsto/orçamento:** explique que é outra análise (planejamento / acompanhamento do mês corrente) e ofereça fazê-la à parte — não a misture no fechamento do mês fechado.
- **Lançamentos sem plano de contas:** se o `por_plano_de_contas` trouxer "(sem plano)", **liste os itens** (descrição + valor) como pendência de cadastro para o usuário corrigir.
- **Conciliações abertas:** sinalize que o resultado pode mudar quando concluídas (lançamentos ainda fora do fluxo).
- **Comparar meses:** se pedir "x vs mês anterior", colete os dois e mostre a variação mês-a-mês nos KPIs.
- **Multi-moeda:** um conjunto de KPIs por moeda; não converta sem o usuário pedir (se converter, sinalize a taxa).
