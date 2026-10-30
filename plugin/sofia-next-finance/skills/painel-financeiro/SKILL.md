---
name: painel-financeiro
description: "Monta um PAINEL/DASHBOARD financeiro visual da carteira no NEXT Finance a partir dos dados reais: patrimônio e saldos, FLUXO DE CAIXA consolidado projetado (saldo dia a dia, com a contribuição de cada conta), inadimplência por aging, despesas por categoria, previsto × realizado do mês, faturamento e, quando houver, investimentos e rentabilidade. Coleta com as ferramentas de leitura, não grava nada, e entrega um artefato HTML limpo com os números reais (nunca inventados). Use sempre que o usuário disser \"monta um painel\", \"dashboard\", \"panorama\", \"resumo financeiro\", \"como está a carteira/o mês\", \"saúde financeira\", \"visão geral\", \"relatório do mês\", \"como estão minhas finanças\", \"vai sobrar/faltar dinheiro\", \"como fica o caixa\", ou qualquer pedido de uma visão consolidada. Acione mesmo sem a palavra \"skill\" ou \"dashboard\" — basta a intenção de ver o retrato financeiro."
---

# Painel financeiro

Transforma as consultas espalhadas do NEXT num **retrato visual único** da carteira, para o usuário entender a situação em segundos. É uma skill de **leitura**: não grava nada, não pede confirmação de gravação — o cuidado aqui é **fidelidade aos números** (nunca inventar) e deixar claro quando um dado não veio.

## Contexto

- **Carteira:** confirme qual carteira antes de montar. Se o usuário não disse e há mais de uma, pergunte (ou use a que ele já estava operando).
- **Período padrão:** mês corrente para o realizado/categorias; próximos **30 dias** para o fluxo de caixa a vencer. Ajuste se ele pedir ("últimos 3 meses", "o ano").
- **Idioma:** português brasileiro.
- **Regra de ouro:** todo número no painel vem de uma tool. **Nunca invente, arredonde para "parecer melhor", nem preencha lacuna com estimativa.** Se um dado não veio, o bloco mostra "—" com uma nota.

## Fase 1 — Coletar os dados (leitura, pode paralelizar)

Garanta a sessão (`login` + `selecionar_carteira`) e colete o que for relevante. Nem toda carteira tem tudo (uma pessoal pode não ter faturamento nem investimentos) — colete o que existir e **omita os blocos vazios** em vez de mostrar zeros enganosos.

| Bloco do painel | Ferramenta(s) | Observação |
|---|---|---|
| **Patrimônio / saldos** | `saldo_carteira` | árvore Moeda → Portfolio → Tipo → Conta; total por moeda |
| **Fluxo de caixa (consolidado)** | `fluxo_de_caixa` | **principal.** Projeta o saldo consolidado dia a dia a partir do PADRÃO salvo do usuário; devolve `consolidado`, `por_conta`, `resumo` (saldo inicial/final, variação, `menor_saldo_projetado`, `fica_negativo`) e, quando houver, `alerta_cartao` |
| **A pagar / a receber (detalhe)** | `buscar_contas_a_pagar`, `buscar_contas_a_receber` | complementa o fluxo: tabela "a pagar por categoria (30d)" e "a receber (30d)"; separe vencido × a vencer |
| **Inadimplência** | `listar_inadimplentes` | agregado por cliente, com aging e dias de atraso |
| **Previsto × realizado (mês)** | `conferir_previsto_realizado` | cruza previsto/programado/realizado |
| **Despesas por categoria** | `resumo_categoria` (por plano) e/ou `resumo_centro_de_custo` | top categorias do período |
| **Faturamento** | `listar_documentos_emitidos` | só carteiras com Business; já vem agregado por mês/cliente/tipo |
| **Investimentos** | `consultar_rentabilidade`, `analisar_ativos_bolsa` | só se houver posição; rentabilidade oficial + DY |

Colete em paralelo quando possível. **Degradação graciosa:** se uma tool falhar (timeout/erro), não trave o painel — monte os blocos que vieram e marque o bloco faltante com uma nota curta ("Faturamento indisponível agora"). É melhor 80% do painel com um aviso do que nada.

Respeite **moeda** e **sinal**: some por moeda (não misture BRL/USD num mesmo total); valor negativo = saída/despesa.

## Fase 2 — Montar o painel (artefato HTML)

Antes de escrever o HTML, **carregue as skills `artifact-design` e `dataviz`** (o painel tem gráficos e KPIs). Entregue **um artefato HTML** com, na ordem:

1. **Cabeçalho** — nome da carteira, período, data/hora da geração.
2. **KPIs (tiles)** — patrimônio total (por moeda), saldo hoje, **saldo projetado (fim do período)**, **menor saldo projetado** (de `resumo.menor_saldo_projetado` — em VERMELHO se `fica_negativo`), inadimplência/faturamento. Use números grandes só onde eles são o ponto.
3. **Fluxo de caixa (consolidado)** — ver a especificação do gráfico logo abaixo. É o bloco de destaque.
4. **Inadimplência** — top clientes por valor vencido + faixas de aging (1–30 / 31–60 / 61–90 / 90+).
5. **Despesas por categoria** — top categorias do mês (barras horizontais).
6. **Previsto × realizado** — do mês, com a variância.
7. **Faturamento** (se Business) — por mês/cliente.
8. **Investimentos** (se houver) — rentabilidade vs. indicadores (CDI/IPCA/IGP-M) e DY.

### Gráfico de Fluxo de Caixa (especificação)

É o ponto forte do painel — reproduz a tela "Fluxo de Caixa" do NEXT a partir do retorno de `fluxo_de_caixa`. Um gráfico de linhas (eixo X = dias do período; eixo Y = R$, escala real com passo de 5k):

- **Uma linha por conta** (série `por_conta[].serie`), cada uma com sua cor; e a **linha "Fluxo Consolidado"** (`consolidado`) mais grossa, por cima.
- **Regra de cor do consolidado:** **verde quando o valor ≥ 0, vermelho quando < 0**, colorindo a linha **por trecho** e interpolando o ponto exato no cruzamento do eixo X (a troca de cor acontece onde o saldo zera, não no vértice). As linhas por conta mantêm cor fixa.
- **Tooltip por dia** (hover/toque): guia vertical + a contribuição de **cada conta** naquele dia e o **Fluxo Consolidado** (valor do consolidado pintado de verde/vermelho conforme o sinal).
- **Botão "Todas as contas / Só consolidado"** no topo do card: alterna entre ver as linhas por conta + consolidado ou **somente o consolidado** (legenda e tooltip se ajustam).
- **Abaixo do gráfico**, uma frase curta destacando o **menor saldo projetado** e, se `fica_negativo`, **quando** o caixa fica negativo (ex.: "mergulha para −R$ 17,5 mil em 20/10 e se recupera no fim do mês").
- **`alerta_cartao`:** se o retorno trouxer esse campo, exiba-o como um aviso (faixa de alerta) no card do fluxo e **repasse ao usuário** — significa que há cartão de crédito com fatura no período sem transferência de pagamento para as contas da análise (a saída desse cartão não está projetada).

Complemente com as tabelas **"a pagar por categoria (30d)"** e **"a receber (30d)"** (de `buscar_contas_a_pagar`/`buscar_contas_a_receber`), deixando claro que esses títulos já estão embutidos na linha do fluxo.

Regras do artefato:
- **Cores da marca SofIA** (verde-salvia + terracota sobre neutro quente); funciona em tema claro e escuro; layout responsável em telas estreitas.
- **Gráficos desenhados na escala real** — cada rótulo nomeia um valor que o gráfico alcança; texto do gráfico lê nos dois temas.
- **Semântica de cor** separada do acento: vencido/negativo em tom de alerta, positivo em verde — não como decoração.
- **Rodapé com a procedência**: "Gerado por SofIA · NEXT Finance · <data>" e uma linha dizendo que os valores refletem os dados da carteira naquele instante.
- **Sem dado sensível desnecessário** e **sem número inventado**: se um bloco não tem dado, ou o omita, ou mostre "—" com a nota do porquê.

Depois de publicar o artefato, **resuma em 2–4 linhas** os destaques (ex.: "Patrimônio R$ X; a pagar nos próximos 7 dias R$ Y, sendo Z vencido; maior despesa do mês: Categoria W"). O resumo aponta para o painel, não o substitui.

## O que sempre fazer

- Confirmar a carteira antes de montar.
- Usar `fluxo_de_caixa` como fonte do bloco de fluxo (carrega o PADRÃO do usuário); destacar o **menor saldo projetado** e repassar o `alerta_cartao` quando vier.
- Basear **todo** número numa tool; marcar lacuna quando faltar.
- Somar por moeda; respeitar o sinal do valor.
- Omitir blocos que não se aplicam à carteira (evita zeros enganosos).
- Ser transparente sobre a fase ("coletando saldos…", "montando o painel…").

## O que nunca fazer

- Nunca inventar, estimar ou "ajustar" um número para o painel ficar melhor.
- Nunca misturar moedas num mesmo total.
- Nunca gravar nada — esta skill é só leitura.
- Nunca apresentar projeção/sugestão como recomendação; é apoio à decisão.
- Nunca travar o painel inteiro porque uma consulta falhou — degrade com aviso.

## Casos extremos

- **Carteira pessoal sem Business:** omita Faturamento; foque em saldos, fluxo, categorias.
- **Sem investimentos:** omita o bloco de investimentos.
- **Multi-moeda:** um conjunto de KPIs por moeda (não converta sem o usuário pedir; se converter, sinalize a taxa usada).
- **Carteira vazia / recém-criada:** diga que há pouco dado e ofereça `diagnostico_carteira` para orientar os próximos passos, em vez de um painel vazio.
- **Período muito longo (o ano):** priorize tendências (por mês) em vez de listar item a item.
- **Backend lento:** se `conferir_previsto_realizado` ou análises de investimento demorarem, monte primeiro os blocos rápidos (saldos, fluxo) e acrescente os demais quando vierem, avisando. O `fluxo_de_caixa` também pode demorar (checagem de cartão via lançamentos) — se faltar, use `buscar_contas_a_pagar`/`buscar_contas_a_receber` como fallback do fluxo.
- **Fluxo sem padrão salvo:** se o usuário nunca configurou o padrão da tela Fluxo de Caixa, a tool usa um fallback de contas de movimento — sinalize que o recorte é automático e que ele pode salvar um padrão na tela.
