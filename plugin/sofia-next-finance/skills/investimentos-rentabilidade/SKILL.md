---
name: investimentos-rentabilidade
description: "Analisa os INVESTIMENTOS da carteira no NEXT Finance e entrega um panorama: ALOCAÇÃO por classe (Renda Fixa, Renda Variável, Previdência, Cripto…), RENTABILIDADE oficial (% no mês e acumulada), DIVIDEND YIELD de ações/FIIs (sobre o preço médio e sobre a cotação, no período e anualizado 12m), retorno total, e COMPARAÇÃO com indicadores de referência (CDI, IPCA, IGP-M e índices cadastrados) — sempre deixando o usuário escolher contra qual comparar, nunca cravando o CDI. Coleta com as ferramentas de leitura, não grava nada, e entrega um artefato HTML com os números reais (quando um dado não vem, mostra 'ND' — nunca zero inventado). Use sempre que o usuário disser \"como vão meus investimentos\", \"rentabilidade da carteira\", \"quanto rendeu\", \"minha carteira rende mais que o CDI?\", \"dividend yield\", \"DY dos meus FIIs\", \"alocação da carteira\", \"como está a renda fixa\", \"meus FIIs/ações/fundos\". Acione mesmo sem a palavra \"skill\"."
---

# Investimentos & rentabilidade

Transforma as posições da carteira num **panorama de investimentos**: onde está o dinheiro, quanto rendeu, e como isso se compara ao que o usuário escolher. É uma skill de **leitura** — não grava nada. O cuidado aqui é **fidelidade** (todo número vem de tool; falha = `ND`, nunca zero) e **não dar recomendação de compra/venda** — é apoio à decisão.

## Contexto

- **Carteira:** precisa ter POSIÇÃO de investimento. Confirme qual antes de montar.
- **Período:** default = ano corrente (e 12 meses para anualizar o DY). Ajuste se pedir ("últimos 3 meses", "desde o início").
- **Indicadores de referência — regra importante:** a comparação **NÃO fixa o CDI**. Ofereça sempre **CDI, IPCA e IGP-M** + os índices **cadastrados na carteira** e deixe o usuário escolher contra qual comparar (ou mostre vs todos). Nunca crave o CDI por conta própria.
- **Idioma:** português brasileiro.
- **Regra de ouro:** todo número vem de tool. **Falha de cálculo = `ND` (não disponível), nunca 0** — zero é um valor, ND é ausência. Não invente, não estime, não "melhore" número.

## Fase 1 — Coletar (leitura, pode paralelizar)

Garanta a sessão (`login` + `selecionar_carteira`). Colete o que a carteira tiver — **omita blocos vazios** (uma carteira só de renda fixa não tem DY de ações):

| Bloco | Ferramenta(s) | Observação |
|---|---|---|
| **Alocação / patrimônio** | `saldo_carteira` | árvore Moeda → Portfolio → Tipo → Conta; base da alocação por classe |
| **Rentabilidade oficial** | `consultar_rentabilidade` | a mesma da tela do NEXT: % mensal e acumulado, ND quando não há; contribuição por peso |
| **Bolsa (Ações/FIIs/ETF/BDR)** | `analisar_ativos_bolsa` | DY sobre custo (yield on cost) e sobre cotação (yield on market), período + anualizado 12m; retorno total (R$/%); comparação vs indicadores. Proventos = caixa recebido. Falha de um ativo = `null`, não 0 |
| **Renda fixa** | `analisar_renda_fixa` | o NEXT não tem tela de RF; monta a partir dos dados da Conta (nome) + saldo + rentab vs indicadores de referência |
| **Indicadores** | (vêm embutidos nas análises) | CDI/IPCA/IGP-M sempre + índices cadastrados em `/api/Indicadores` |

Colete em paralelo quando possível. **Degradação graciosa:** se uma análise falhar/demorar, monte os blocos que vieram e marque o faltante ("Análise de bolsa indisponível agora"). Respeite **moeda** (não some BRL com USD num mesmo total) e **sinal**.

## Fase 2 — Montar o panorama (artefato HTML)

Antes de escrever o HTML, **carregue `artifact-design` e `dataviz`**. Entregue **um artefato HTML** com, na ordem:

1. **Cabeçalho** — carteira, período, data/hora da geração.
2. **KPIs** — patrimônio investido (por moeda), **rentabilidade acumulada (%)** no período, rentabilidade do mês, e o **retorno total (R$)**. ND onde não vier.
3. **Alocação por classe** — Renda Fixa / Renda Variável / Previdência / Cripto / Caixa, com % do total (barras ou rosca). Dentro de RV, destaque o peso de FIIs × Ações × ETF se relevante.
4. **Rentabilidade vs indicadores** — a rentabilidade da carteira (ou por classe) comparada aos indicadores **que o usuário escolheu** (ou todos: CDI/IPCA/IGP-M + cadastrados). Deixe claro o indicador e o período.
5. **Dividend Yield (Ações/FIIs)** — por ativo: DY sobre custo (yield on cost) e sobre cotação, período e anualizado 12m; proventos recebidos (caixa). Ordene pelos maiores.
6. **Renda fixa** — posições com a rentab vs o indicador de referência de cada uma (parse do nome da Conta: % do CDI, IPCA+X, prefixado…).
7. **Destaques** — 3–5 bullets factuais: maior posição, melhor/pior rendimento, maior DY, concentração.

Regras do artefato:
- **Cores da marca SofIA** (verde-salvia + terracota sobre neutro quente); tema claro e escuro; responsivo.
- **Semântica de cor:** acima do indicador / ganho em verde; abaixo / perda em tom de alerta — separado do acento.
- **Gráficos na escala real** — cada rótulo nomeia um valor que o gráfico alcança; texto legível nos dois temas.
- **ND ≠ 0:** onde a tool não retornou, mostre "ND" com nota curta — jamais um zero que parece dado.
- **Rodapé com procedência** e a linha de que reflete as posições naquele instante.

Depois de publicar, **resuma em 2–4 linhas** (ex.: "Patrimônio investido R$ X; acumulado no ano +Y% (vs CDI +Z%); maior DY: FII W a A% a.a.; alocação N% RF / M% RV"). O resumo aponta para o painel, não o substitui.

## O que sempre fazer

- Confirmar a carteira (e que há posição) antes de montar.
- **Oferecer os indicadores** e deixar o usuário escolher a referência — nunca cravar o CDI.
- Basear todo número numa tool; usar **ND** quando faltar (nunca 0).
- Somar por moeda; respeitar o sinal.
- Deixar claro o **período** e qual indicador está na comparação.

## O que nunca fazer

- Nunca dar recomendação de **compra/venda** ou alocação "ideal" — é apoio à decisão, não conselho de investimento.
- Nunca fixar o CDI como referência por conta própria.
- Nunca transformar falha de cálculo em **0** (use ND).
- Nunca misturar moedas num mesmo total/percentual.
- Nunca inventar/estimar rentabilidade, DY ou provento.

## Casos extremos

- **Carteira sem investimentos (só caixa):** diga que não há posição a analisar e ofereça a alocação/saldo simples.
- **Só renda fixa (sem bolsa):** omita DY e bolsa; foque em alocação RF + rentab vs indicadores.
- **Multi-moeda:** um conjunto de KPIs por moeda; não converta sem o usuário pedir (se converter, sinalize a taxa).
- **Ativo sem provento/sem preço:** DY/retorno = ND para aquele ativo (não 0); siga com os demais.
- **Período muito curto:** avise que o anualizado pode distorcer; priorize o acumulado do período.
- **Previdência/FGTS:** entram na alocação, mas a rentabilidade pode não ter série — marque ND onde faltar.
