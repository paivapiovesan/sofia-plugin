---
name: comparador-regime-tributario
description: "Compara os REGIMES TRIBUTÁRIOS de uma empresa — Simples Nacional, Simples com CBS/IBS por fora, Lucro Presumido e Lucro Real — mostrando QUANTO ELA PAGA HOJE e QUANTO PAGARIA em cada regime, com a carga efetiva (%) e uma recomendação com ressalvas. Trata DOIS cenários da reforma: o ano corrente (transição, PIS/COFINS/ICMS/ISS ainda vigentes + CBS/IBS de teste) e o regime-alvo pleno (IVA dual CBS+IBS pós-transição). Puxa o que der da carteira no NEXT (faturamento/RBT12 dos documentos emitidos, folha e pró-labore para o Fator R, despesas para o Lucro Real, DAS/imposto atual) e deixa o usuário AJUSTAR/completar o que faltar (ISS do município, % de despesas com crédito, alíquotas). Entrega um artefato HTML comparativo. É APOIO À DECISÃO com premissas explícitas — NÃO substitui o contador; a escolha real depende de CNAE, Fator R, créditos e ISS/ICMS locais. Use quando o usuário disser \"qual o melhor regime\", \"vale a pena mudar de regime\", \"quanto eu pagaria no lucro presumido/real\", \"simular Simples × Presumido × Real\", \"impacto da reforma tributária\", \"CBS e IBS por fora\", \"minha empresa deveria sair do Simples\". Acione mesmo sem a palavra \"skill\"."
---

# Comparador de regime tributário

Mostra, lado a lado, **quanto a empresa paga hoje** e **quanto pagaria** em cada regime (Simples, Simples+CBS/IBS por fora, Lucro Presumido, Lucro Real), com a **carga efetiva (%)** sobre o faturamento e uma recomendação. É **leitura/simulação** — não grava nada, não é parecer contábil.

> **AVISO (sempre exibir).** Esta é uma **ferramenta de apoio à decisão com premissas explícitas**, não substitui o contador. A escolha real depende de **CNAE, Fator R, créditos de PIS/COFINS/ICMS, ISS municipal, substituição tributária, benefícios setoriais** e das regras vigentes. A **reforma (CBS/IBS)** está em **transição (2026→2033)** e suas alíquotas de referência ainda dependem de lei complementar/resolução — trate os números como estimativa. **Valide com seu contador antes de mudar de regime.**

## Contexto

- **Regime atual:** descubra (presença de **SIMPLES/DAS** nas despesas → Simples; IRPJ/CSLL/PIS/COFINS separados → Presumido/Real) e **confirme** com o usuário.
- **Atividade / Anexo:** serviços caem no **Anexo III** (se **Fator R ≥ 28%**) ou **Anexo V** (se < 28%); comércio = Anexo I; indústria = Anexo II. Pergunte o ramo/CNAE se não estiver claro — muda tudo.
- **Período:** use **12 meses** (RBT12 e Fator R precisam de 12m). Anualize o que vier mensal.
- **Idioma:** português brasileiro. **Regra de ouro:** todo número vem de uma tool ou do usuário; **nunca invente**; alíquota/premissa sempre rotulada como tal.

## Fase 1 — Coletar (híbrido: puxa o que der, pede o resto)

Garanta a sessão (`login` + `selecionar_carteira`). Colete e, para cada item que não vier limpo, **peça ao usuário**:

| Dado | Como obter | Serve para |
|---|---|---|
| **Faturamento / RBT12** | `listar_documentos_emitidos` (resumo, 12 meses) — total e por mês | base de tudo; RBT12 do Simples; base do Presumido |
| **Folha + pró-labore** | `buscar_lancamentos` nos planos de salário/pró-labore (12m) | **Fator R** (folha/RBT12) → Anexo III × V; e custo no Lucro Real |
| **Despesas dedutíveis** | `buscar_lancamentos` (apenas_despesas, 12m, por plano) | lucro no **Lucro Real**; e quais geram **crédito** de PIS/COFINS/IBS |
| **Imposto atual pago** | `buscar_lancamentos` nos planos SIMPLES/DAS, IRPJ, CSLL, PIS, COFINS, ISS (12m) | o "quanto paga hoje" (âncora da comparação) |
| **ISS do município** | **perguntar** (2% a 5%) | Presumido/Real e IBS (parcela municipal) |
| **% de despesas com crédito** | **perguntar** (quanto das despesas gera crédito de PIS/COFINS no Real / de IBS-CBS) | não-cumulatividade (Real e reforma plena) |

**Degradação graciosa:** o que não vier, marque como campo a preencher e siga. Respeite moeda e sinal.

## Fase 2 — Confirmar premissas (SEMPRE)

Antes de calcular, **mostre e confirme**: regime atual, **Anexo e Fator R** (com o cálculo), ISS%, faturamento/RBT12, folha, despesas com crédito, e as **alíquotas** usadas (abaixo). Deixe o usuário ajustar. Nunca prossiga com um número "adivinhado".

## Fase 3 — Calcular cada regime (premissas — validar)

Base **anual** (12m). Faturamento = **RB** (receita bruta). Todas as alíquotas abaixo são **padrão/estimadas** — exiba-as e permita trocar.

### a) Simples Nacional
- **Fator R** = (folha + pró-labore + FGTS + encargos) 12m ÷ RBT12. ≥ 28% → **Anexo III**; < 28% → **Anexo V**.
- **Alíquota efetiva** = (RBT12 × alíquota_nominal_da_faixa − parcela_a_deduzir) ÷ RBT12. DAS = alíquota efetiva × RB.
- Faixas (nominal / dedução): **Anexo III** — até 180k 6%/0; 180–360k 11,2%/9.360; 360–720k 13,5%/17.640; 720k–1,8M 16%/35.640; 1,8–3,6M 21%/125.640; 3,6–4,8M 33%/648.000. **Anexo V** — começa em 15,5% e vai a 30,5% (use as faixas vigentes). (Confirme as tabelas do ano.)
- O DAS **unifica** IRPJ, CSLL, PIS, COFINS, CPP (patronal), ISS/ICMS.

### b) Simples + CBS/IBS "por fora"
- A partir da reforma, o optante do Simples pode **recolher CBS/IBS por fora** do DAS (regime regular desses tributos) para **gerar crédito** ao cliente B2B. O DAS perde a parcela de PIS/COFINS/ICMS/ISS; a empresa recolhe **CBS + IBS** separados (com direito a créditos das compras).
- **Trade-off:** carga tende a **subir** vs Simples puro, mas o **cliente PJ ganha crédito** (pode valer a pena para vender a empresas no regime regular). Explique o trade-off; não é só "mais imposto".

### c) Lucro Presumido (serviços)
- **IRPJ** = 15% × (32% × RB) **+** adicional 10% sobre o que exceder **R$ 20.000/mês de base presumida** (240k/ano).
- **CSLL** = 9% × (32% × RB).
- **PIS/COFINS cumulativo** = **3,65%** × RB (sem créditos).
- **ISS** = alíquota municipal (2–5%) × RB.
- (Base presumida 32% é de serviços; comércio/indústria usam 8%/12% IRPJ e 12% CSLL — ajuste ao ramo.)

### d) Lucro Real
- **Lucro** = RB − despesas dedutíveis (folha, custos, etc.). Se **prejuízo**, IRPJ/CSLL = 0 (compensação futura).
- **IRPJ** = 15% × lucro **+** 10% sobre o que exceder 240k/ano. **CSLL** = 9% × lucro.
- **PIS/COFINS não-cumulativo** = **9,25%** × RB **−** 9,25% × (despesas que geram crédito).
- **ISS** = municipal × RB.

### e) Cenários da reforma (CBS/IBS) — aplicar sobre TODOS os regimes
- **Cenário 1 — ano corrente (transição):** mantém PIS/COFINS/ICMS/ISS vigentes **+** CBS/IBS de **teste** (ex.: 2026 ≈ CBS 0,9% / IBS 0,1%, compensáveis → impacto adicional ~0). Na prática ≈ sistema atual.
- **Cenário 2 — regime-alvo pleno (pós-transição):** **CBS + IBS** substituem **PIS/COFINS (CBS)** e **ICMS/ISS (IBS)**. Premissa de alíquota de referência: **CBS ~8,8% + IBS ~17,7% ≈ 26,5%** (IVA dual) sobre o valor agregado, **não-cumulativo pleno** (crédito amplo das compras). IRPJ/CSLL **permanecem**. O Simples segue existindo, com a opção "CBS/IBS por fora" (item b).
  - Em regimes **não-cumulativos** (Real/regular), o imposto incide sobre o **valor agregado** (RB − compras com crédito), não sobre o faturamento cheio — por isso para serviços com pouca compra a carga sobe.
- Rotule as duas colunas/cenários claramente; **alíquotas da reforma são premissa** (lei complementar pode mudar).

### Resultado por regime
Para cada regime e cenário: **imposto total/ano**, **carga efetiva** (imposto ÷ faturamento), e a **diferença vs o que paga hoje** (economia/custo). Some por tributo quando útil (um empilhado).

## Fase 4 — Relatório (artefato HTML)

Antes do HTML, **carregue `artifact-design` e `dataviz`**. Entregue **um artefato** com:

1. **Cabeçalho** — empresa, atividade/Anexo, Fator R, faturamento 12m, regime atual, data.
2. **Cartão "hoje"** — regime atual e **carga efetiva atual** (âncora).
3. **Comparativo dos regimes** — Simples · Simples+CBS/IBS por fora · Lucro Presumido · Lucro Real, em **barras** de carga efetiva (%), e uma **tabela** (no texto) com imposto/ano e Δ vs hoje. **Duas visões:** cenário **ano corrente** e **regime-alvo pleno** (abas/colunas ou dois blocos).
4. **Decomposição por tributo** (empilhado) do regime recomendado e do atual — onde está o peso.
5. **Recomendação com ressalvas** — o regime de **menor carga** no horizonte escolhido, **mas** listando os "depende de" (Fator R no limite, créditos reais, ISS local, perfil de clientes B2B para o CBS/IBS por fora, obrigações acessórias do Real).
6. **Rodapé** — premissas (alíquotas usadas, ano, ISS%, Fator R) + o **aviso** de que não substitui o contador.

Cores da marca SofIA; claro/escuro; responsivo; **sem número inventado** (campo sem dado → "—" com nota). Depois, **resuma em 2–4 linhas** (ex.: "Hoje no Simples paga R$ X (carga Y%). No Presumido pagaria R$ Z; no Real R$ W. Menor carga no cenário atual: Simples; no regime-alvo pleno: ___. Atenção ao Fator R e aos créditos.").

## O que sempre fazer
- Exibir o **aviso** (não substitui contador) e rotular toda alíquota como **premissa**.
- Descobrir e confirmar **regime atual, Anexo, Fator R, ISS%**.
- Mostrar **os dois cenários** da reforma (atual + alvo pleno), separados.
- Ancorar tudo no **"quanto paga hoje"** (dado real da carteira).
- Basear todo número numa tool ou no usuário; marcar lacuna.

## O que nunca fazer
- Nunca apresentar como **parecer tributário definitivo** nem omitir que a reforma é premissa em transição.
- Nunca aplicar INSS patronal 20% dentro do Simples (está no DAS), nem esquecer que no Presumido/Real a CPP (20%) **entra** por fora.
- Nunca inventar alíquota, faturamento, folha ou ISS — pergunte.
- Nunca ignorar o **Fator R** ao escolher o Anexo do Simples.
- Nunca gravar nada — é só leitura.

## Casos extremos
- **Fator R no limite (perto de 28%):** mostre os **dois anexos** (III e V) e o quanto um pequeno pró-labore a mais muda o DAS.
- **Prejuízo no Lucro Real:** IRPJ/CSLL = 0; destaque que o Real pode ganhar do Presumido quando a margem é baixa.
- **Serviço com poucas compras:** na não-cumulatividade (Real/reforma plena) a carga sobe (pouco crédito) — alerte.
- **Clientes B2B × B2C:** "CBS/IBS por fora" no Simples só compensa se os clientes forem **PJ que aproveitam crédito**; para B2C, raramente vale.
- **Faixa de transição do Simples (perto de R$ 4,8M):** avise sobre sublimite de ICMS/ISS e a proximidade do desenquadramento.
- **Dados de menos de 12 meses:** avise que RBT12/Fator R ficam estimados (anualização) e podem distorcer a faixa.
- **Multi-atividade / CNAEs mistos:** o Simples segrega receitas por anexo; sinalize que a conta fica por atividade.
