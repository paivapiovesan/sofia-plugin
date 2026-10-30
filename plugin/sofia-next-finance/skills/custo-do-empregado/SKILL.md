---
name: custo-do-empregado
description: "Monta o infográfico 'QUANTO CUSTA UM EMPREGADO' (fluxo Sankey) a partir da folha REAL da carteira no NEXT: mostra quanto a empresa paga por ano por cada funcionário e para onde o dinheiro vai — líquido no bolso, VR, VT/VA, previdência (INSS), FGTS e (só no Lucro Real) terceiros — além do custo por hora efetiva e do pacote dinheiro+benefícios. Calcula os encargos conforme o REGIME da carteira: Simples Nacional (sem INSS patronal 20%/RAT/terceiros — estão no DAS), Lucro Real/Presumido (com patronal+RAT+terceiros) ou empregado DOMÉSTICO (DAE: INSS patronal 8% + FGTS 8% + 3,2% rescisório + 0,8% seguro). Gera um artefato HTML por funcionário e um consolidado da equipe. SEMPRE pergunta (não assume) a jornada e os benefícios por funcionário (VR/dia, VT, VA e se há plano de saúde/odonto/seguro). Aplica a regra do VT (coparticipação de até 6% do salário — avisa quando não compensa). Desconto de empréstimo consignado entra só como ALERTA (reduz o 'no bolso', não é custo da empresa). SEMPRE alerta quando a folha está INCOMPLETA na carteira (ex.: salário lançado em outra carteira / pago pelo cônjuge) — não inventa o salário faltante. Só leitura; números reais (nunca inventados). Use quando o usuário disser \"quanto custa o funcionário X\", \"custo real da folha\", \"custo total do empregado com VR e VT\", \"quanto custa um salário mínimo com benefícios\", \"infográfico de custo de funcionário\", \"custo por hora do empregado\", \"empresa paga x funcionário recebe\". Acione mesmo sem a palavra \"skill\"."
---

# Custo do empregado (infográfico Sankey)

Transforma a folha real da carteira no gráfico **"quanto a empresa paga × o que o trabalhador recebe"**: um fluxo (Sankey) que sai do custo total anual e se divide em líquido, benefícios, previdência, FGTS e encargos. É uma skill de **leitura** — não grava nada; o cuidado é **fidelidade aos números** (nunca inventar) e **adequar o cálculo ao regime** da carteira.

## Contexto

- **Regime da carteira (decide os encargos):**
  - **PJ Simples Nacional** (ex.: Paiva Piovesan — paga DAS/SIMPLES): **NÃO** há INSS patronal 20% + RAT + terceiros por fora (estão embutidos no DAS). Custo = remuneração bruta + FGTS 8% + VR + VT/VA.
  - **PJ Lucro Real / Presumido:** soma INSS patronal 20% + RAT (2% × FAP) + terceiros (~5,8%) sobre a remuneração. É o modelo do infográfico "clássico".
  - **PF — empregado DOMÉSTICO** (ex.: doméstica na carteira pessoal): encargos do **DAE**: INSS patronal 8% + FGTS 8% + FGTS rescisório 3,2% + seguro acidente 0,8% + INSS do empregado (retido) + VT. Sem 13º/férias embutidos nas alíquotas (incidem sobre cada verba).
  - Descubra o regime: `tipo_pessoa` de `selecionar_carteira` (PF → doméstico; PJ → confirmar Simples × Lucro Real pela presença de **SIMPLES/DAS** nas despesas, ou pergunte). Na dúvida, **pergunte** antes de calcular.
- **Confirme antes de gerar:** a lista de funcionários e os valores detectados (salário, VR, VT/VA). O usuário valida/ajusta — só então o artefato é montado.
- **Período:** use um **mês de referência** representativo (salário mensal) e **anualize** (ver Fase 3). Aceite "AAAA-MM".
- **Idioma:** português brasileiro. **Regra de ouro:** todo número vem de uma tool; **nunca invente nem estime para preencher lacuna** — lacuna é alerta, não chute.

## Fase 1 — Identificar funcionários e coletar a folha (leitura)

Garanta a sessão (`login` + `selecionar_carteira`; guarde o `tipo_pessoa`). Depois:

1. **Ache os planos de folha** com `listar_plano_de_contas` (busca "salár", "empreg", "domést") — os nomes variam por carteira (ex.: "Salários", "Salarios Empregados", "Empregados Domesticos").
2. **Liste os funcionários e o salário bruto** de cada um com `buscar_lancamentos` (`apenas_despesas`, `excluir_previsoes`, do mês), filtrando pelos planos de salário. Cada lançamento de folha traz o nome na **descrição** e as verbas nas **divisões** (Salário bruto; e, com sinal invertido, os descontos: INSS, IRRF, VR/VA, plano de saúde, consignado…). O **salário bruto** é a divisão "Salário(s)"; o **líquido** é o `valor` do lançamento.
3. **Benefícios (VR, VA, VT, plano de saúde, odonto, seguro…):** colete os lançamentos dos planos de benefício do mês (`buscar_lancamentos` por plano: "Vale Refeição", "Vale Alimentação", "Vale Transporte", "Plano de Saúde", "Plano Odontológico", "Seguro de Vida"…). Em geral vêm **no nível da empresa** (não tagueados por pessoa) — veja "Rateio" nos casos extremos. **Plano de saúde pago pela empresa é benefício e custo** (um bloco próprio); a coparticipação do empregado (desconto na folha) reduz o custo líquido da empresa. **Sempre pergunte** se há outros benefícios além dos que apareceram (Fase 2.3) — a lista de planos nunca é garantia de completude.
4. **FGTS:** pode vir como lançamento próprio (plano "FGTS") ou ser calculado (8% da remuneração). Prefira 8% calculado para consistência; se houver lançamento, concilie e avise divergências.

> **ALERTA de folha incompleta (SEMPRE checar).** Se um funcionário aparece em INSS/VT/benefícios mas **não tem o salário lançado nesta carteira** (ex.: a doméstica cujo **salário é pago pelo cônjuge em outra carteira**), **NÃO invente o salário**. Gere no máximo um quadro **parcial** claramente rotulado "folha incompleta — salário lançado em outra carteira" e **não** apresente um "custo total" como se fosse completo. Avise o usuário em destaque.

## Fase 2 — Confirmar com o usuário (SEMPRE perguntar)

Antes de montar, **mostre em texto** a tabela detectada (funcionário · salário bruto/mês · líquido · INSS · regime) e **peça OK ou ajuste**. Só gere o artefato após a confirmação. Nunca prossiga com um valor que você teve de "adivinhar". **Pergunte SEMPRE** (não assuma), porque a folha raramente deixa isso explícito por pessoa:

1. **Benefícios por funcionário:** o **VR/dia** e o **VA** de cada um (os lançamentos vêm no total da empresa, não por pessoa). Se o usuário não souber, ofereça um **rateio** (por headcount ou pelos descontos de coparticipação) e **marque como rateio**.
2. **Jornada:** horas/semana e dias trabalhados (ex.: 40h/semana, 5×2, ~230 dias/1.840 h) — **nunca** fixe sem perguntar; muda o custo/hora.
3. **Outros benefícios:** pergunte **explicitamente** se há **plano de saúde, odontológico, seguro de vida, creche, auxílio** etc. pagos pela empresa — além de VR/VT/VA. Cada um vira um bloco de custo (a coparticipação do empregado, se houver, reduz o custo líquido da empresa e o "no bolso").
4. **Regime** (se ainda não claro): Simples × Lucro Real/Presumido × doméstico.

## Fase 3 — Calcular (por regime)

Base **mensal** → **anual**: remuneração anual = salário × **13,333** (12 meses + 13º + ⅓ de férias). Defina dias trabalhados e horas (ex.: escala 5×2, 40h/sem ≈ 230 dias / 1.840 h; ajuste ao caso).

- **No bolso (líquido):** salário − INSS empregado − IRRF − descontos do empregado (coparticipações), anualizado (líquido mensal × 13,333, aproximando 13º/férias). Inclui 13º e ⅓ de férias.
- **VR / VA / VT:** valor/dia × dias trabalhados (ou o total realizado no mês × 12). VR e VT **têm uso específico — não são dinheiro livre** (frisar).
- **VT — coparticipação de até 6% (regra legal):** a empresa pode descontar do empregado **até 6% do salário-base** a título de VT; o **custo líquido da empresa** = valor do VT − min(6% do salário; valor do VT). **Quando 6% do salário > valor do VT**, o desconto superaria o benefício → **não compensa ao empregado** (ele costuma **recusar** o VT). Nesse caso **avise** ("para este salário o VT não é vantajoso — 6% do salário > valor do VT") e trate o VT como não aderido, salvo o usuário dizer o contrário.
- **Descontos de DÍVIDA do empregado (ex.: empréstimo consignado):** **reduzem o "no bolso"** (o empregado recebe menos em dinheiro), mas **NÃO são custo da empresa** — a empresa só repassa. **Mostre o consignado como uma NOTA/ALERTA** ("R$ X/mês de consignado descontados — não é custo da empresa"), **nunca como bloco de custo** nem somado ao total que a empresa paga.
- **Previdência (INSS):** empregado (retido) **+** patronal **só quando o regime aplica** (Lucro Real/Presumido 20%; doméstico 8%; **Simples: só o retido do empregado**). RAT (2%×FAP) e terceiros (~5,8%) **só Lucro Real/Presumido**.
- **FGTS:** 8% da remuneração (anual). Patrimônio do trabalhador (saque restrito).
- **Terceiros:** só Lucro Real/Presumido (hipótese ~5,8%; rotular como hipótese).
- **Empresa paga (total anual)** = líquido + VR + VT/VA + previdência (parte repassada/patronal conforme regime) + FGTS + terceiros. Confira: a soma dos blocos = total.
- **Custo por hora** = total ÷ horas efetivas. **Dinheiro+benefícios** = líquido + VR + VT/VA (e seu /hora).

Mantenha a **moeda** (não some BRL com outra) e o **sinal** (desconto reduz o líquido). Deixe as premissas explícitas (regime, RAT/FAP, dias, coparticipação) — é o que dá credibilidade ao número.

## Fase 4 — Montar o infográfico (artefato HTML)

Antes de escrever o HTML, **carregue `artifact-design` e `dataviz`**. Use o molde **`referencia-infografico.html`** (nesta pasta) como base aprovada — só troque o bloco `DADOS` (horas, bolsoAnual, `flows`) e os textos; não mude a geometria. Pontos do layout já validados com o usuário: fonte única à esquerda (barra central compacta, centralizada), fitas da direita com **altura proporcional cheia** (não encolher) abrindo em leque com `gap=86` (o SVG cresce em altura), rótulos no centro de cada fita (sem sobreposição), custo/hora nos chips do topo (fora do SVG), e caixa `.alert` para consignado/folha incompleta. **Um artefato por funcionário** + **um consolidado** da equipe. Cada um com:

1. **Título** — "Quanto custa [função/nome]?" + subtítulo com regime, salário/mês, ano, escala/dias/horas.
2. **Fluxo Sankey** — à esquerda **"EMPRESA PAGA R$ X/ano"**; à direita os destinos em fitas proporcionais: **No bolso do trabalhador** (verde, maior), **Vale-refeição**, **Vale-transporte** (ou **Vale-alimentação** quando não houver VT — rotular pelo que existe), **Previdência (e RAT)**, **FGTS (saque restrito)**, e **Terceiros** só no Lucro Real. Larguras **proporcionais aos valores** (escala real).
3. **Custo por hora** (destaque à esquerda, embaixo) e, por bloco, o valor + uma linha de detalhe (ex.: "R$ 32,94/dia × 230 dias").
4. **Rodapé** — "Dinheiro + benefícios R$ Y/ano" + "Garantias da CLT" (quando CLT) + **Premissas** (regime, RAT/FAP, dias, coparticipação, fontes) e a ressalva "valores aproximados; antes do efeito fiscal de IRPJ/CSLL".
5. **Procedência:** "Gerado por SofIA · NEXT Finance · <data>".

Regras do artefato: **cores da marca SofIA** (verde-sálvia + terracota sobre neutro quente, com azul p/ VT e âmbar p/ previdência, como no modelo); claro/escuro; responsivo; **sem número inventado** (bloco ausente → omita, não zere à toa); fitas do Sankey na **escala real** (cada rótulo nomeia um valor que a fita alcança).

Depois de publicar, **resuma em 2–4 linhas** (ex.: "Débora custa R$ X/ano à PP (Simples): R$ Y líquido, R$ Z em VR/VA, FGTS R$ W; custo/hora R$ H").

## O que sempre fazer

- Descobrir e **declarar o regime** (Simples × Lucro Real × doméstico) e calcular os encargos conforme ele — **nunca** aplicar INSS patronal 20% numa carteira do Simples.
- **Confirmar** funcionários e valores antes de gerar.
- **Sempre perguntar** (nunca assumir): a **jornada** (horas/dias), os **benefícios por funcionário** (VR/dia, VA, VT) e se há **outros benefícios** (plano de saúde, odonto, seguro…).
- **VT:** aplicar a coparticipação de **até 6% do salário**; avisar quando **não compensa** (6% > VT).
- **Consignado/dívida do empregado:** só **nota/alerta** no "no bolso", **fora** do custo da empresa.
- **Alertar folha incompleta** (salário em outra carteira) e não inventar o salário.
- Rotular o bloco de benefício pelo que **existe** (VT, ou VA quando não houver VT).
- Basear todo número numa tool; marcar lacuna; somar por moeda; respeitar o sinal.

## O que nunca fazer

- Nunca copiar cegamente o modelo "Lucro Real" (INSS patronal 20% + RAT + terceiros) numa carteira do **Simples**.
- Nunca inventar/estimar salário, VR ou VT que não estão na carteira.
- Nunca apresentar "custo total" quando a folha está incompleta.
- Nunca gravar nada — é só leitura.
- Nunca expor dados sensíveis do funcionário além do necessário ao custo (sem CPF, conta, etc.).

## Casos extremos

- **Folha incompleta / salário em outra carteira** (ex.: doméstica paga pelo cônjuge): alerta em destaque; mostre só o que há (INSS/VT pagos nesta carteira) rotulado como **parcial**; ofereça consolidar se o usuário tiver acesso à outra carteira.
- **Simples Nacional:** sem patronal 20%/RAT/terceiros (DAS); o bloco "Previdência" traz só o INSS retido do empregado. Diga isso na premissa.
- **Empregado doméstico (DAE):** INSS patr 8% + FGTS 8% + FGTS rescisório 3,2% + seguro 0,8% + INSS empregado + VT; sem terceiros.
- **VR/VA/VT não tagueado por funcionário (rateio):** se o benefício vier só no total da empresa, **rateie** pelos funcionários (por headcount ou pelos descontos de coparticipação) e **sinalize** como rateio — não finja precisão por pessoa.
- **Sem VT (ex.: PP):** não force o bloco; mostre **VA** no lugar e diga que não há VT.
- **VT não compensa (6% > valor do VT):** salário alto faz a coparticipação de 6% superar o VT → o empregado tende a recusar. Avise e não lance o VT como benefício efetivo (salvo instrução em contrário).
- **Consignado / dívida do empregado:** aparece como **nota/alerta** reduzindo o "no bolso"; **fora** do custo da empresa.
- **Plano de saúde / odonto / seguro pagos pela empresa:** cada um é um **bloco de custo**; a coparticipação do empregado (desconto) reduz o custo líquido da empresa (e o "no bolso"). **Sempre pergunte** se existem antes de fechar o total.
- **Comparar regimes:** se o usuário quiser, gere também a versão "Lucro Real" (custo cheio) ao lado do custo real do Simples, para comparação.
- **Multi-moeda:** um conjunto por moeda; não converta sem o usuário pedir.
