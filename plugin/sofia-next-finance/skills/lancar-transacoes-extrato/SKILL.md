---
name: lancar-transacoes-extrato
description: "Transforma um EXTRATO bancário (arquivo OFX/CSV/PDF, ou a conexão direta do banco) em lançamentos no NEXT Finance, com um fluxo seguro e previsível: lê as transações, deduplica contra o que já existe, casa cada linha com um lançamento PREVISTO (edita) ou cria um novo, sugere a categoria (plano de contas), e SÓ grava depois de você confirmar. Um lançamento avulso (sem arquivo) é o caso simples do mesmo fluxo. Use sempre que o usuário disser \"lança o extrato\", \"joga o extrato pra SofIA\", \"importa o OFX/CSV do banco\", \"concilia a conta\", \"concilia o Inter/BTG/Original\", \"lança essas transações\", \"registra esse pagamento/recebimento\", \"caiu isso na conta, lança aí\", ou qualquer variação em que ele queira transformar movimentações bancárias em lançamentos no fluxo de caixa. Acione mesmo sem as palavras \"skill\" ou \"conciliação\" — basta a intenção de lançar movimentação bancária."
---

# Lançar transações via extrato

Automatiza a parte mecânica e arriscada do lançamento a partir do banco: ler o extrato, descobrir o que já está lançado, casar com o que estava previsto, categorizar e gravar — mantendo o usuário no controle (nada é gravado sem confirmação). Sem esta skill, o Claude improvisa cada etapa de um jeito diferente; com ela, o comportamento é previsível e seguro.

## Contexto

- **Carteira:** confirme em qual carteira lançar ANTES de gravar. Se o usuário não disse e há mais de uma, pergunte (ou use a que ele já estava operando na conversa). Nunca troque de carteira sozinho no meio do fluxo.
- **Idioma:** todas as respostas em português brasileiro.
- **Regra de ouro:** nada é gravado sem confirmação explícita do usuário. Prévia primeiro, gravação depois.

## Dois caminhos de entrada (+ o caso avulso)

1. **Arquivo de extrato** (OFX, CSV ou PDF) que o usuário fornece → a SofIA lê e monta os lançamentos (Fluxo A). É o caminho principal.
2. **Conexão direta do banco** (Inter PJ, BTG, Banco Original) → puxa o extrato pela API do banco e concilia (Fluxo B). Só para esses três bancos.
3. **Lançamento avulso** (uma transação só, sem arquivo — "caiu R$ 200 de fulano, lança aí") → é o caso degenerado do Fluxo A: pula direto para a decisão editar/criar de UMA linha.

Se o usuário mandar um arquivo, use o Fluxo A. Se pedir "concilia o Inter/BTG/Original", use o Fluxo B. Na dúvida, pergunte se ele tem o arquivo ou quer puxar pela conexão do banco.

---

## Fluxo A — Extrato por arquivo (OFX/CSV/PDF)

Execute em fases e seja transparente sobre em qual está.

### Fase 1 — Ler e normalizar o extrato

Leia o arquivo e extraia cada transação para uma linha normalizada: **data**, **valor** (com sinal: negativo = saída/despesa, positivo = entrada/receita), **descrição/histórico** e, quando houver, **contraparte** e **documento/identificador**.

- **OFX**: cada `<STMTTRN>` traz `DTPOSTED` (data), `TRNAMT` (valor com sinal), `MEMO`/`NAME` (histórico), `FITID` (id único da transação — ótimo para deduplicar). Prefira OFX quando houver: é o formato mais limpo e já vem com id.
- **CSV**: os cabeçalhos variam por banco. Identifique as colunas de data, valor e histórico. Cuidado com: separador decimal vírgula (R$), datas DD/MM/AAAA, e valor em coluna única (com sinal) vs. duas colunas (débito/crédito). Se o layout for ambíguo, mostre as 2 primeiras linhas e confirme o mapeamento antes de seguir.
- **PDF**: extrato em PDF (impressão do internet banking). Leia a tabela de transações. PDFs de extrato geralmente não têm senha; se tiver, peça ao usuário.

Confirme com o usuário **de qual conta** é o extrato (nome da conta no NEXT) — é obrigatório para lançar. Use `listar_contas_correntes` para mostrar as opções se ele não disse.

Ignore, nesta leitura, as linhas que **não são transação**: saldo inicial/final, "saldo do dia", rendimentos exibidos como informativo (a menos que o usuário queira lançá-los).

### Fase 2 — Deduplicar contra o que já existe

Antes de propor qualquer coisa, descubra o que **já está lançado** na conta para não duplicar.

- Chame `buscar_lancamentos` filtrando pela **conta** do extrato e pela **janela de datas** do extrato (`data_inicio`/`data_fim`), com `excluir_previsoes: false` (você precisa ver também os previstos).
- Para cada linha do extrato, procure um lançamento já existente com **mesma data (±3 dias) + mesmo valor + descrição/contraparte compatível**. Se achar e já for um lançamento **realizado/baixado** (não previsão), marque a linha como **"já lançada"** e não a proponha de novo.
- ⚠️ **Limitação conhecida do `buscar_lancamentos`**: pode omitir transações vinculadas a documentos. A dedup não é 100%. Em caso de dúvida razoável (mesmo valor + data próxima), marque **"⚠️ possível duplicata"** e deixe o usuário decidir — nunca descarte silenciosamente nem grave por cima.

### Fase 3 — Decidir por linha: editar previsto, criar novo, ou transferência

Para cada transação NÃO duplicada, determine o **modo**:

**A) Existe um lançamento PREVISTO correspondente → EDITAR.**
Contas recorrentes (energia, água, internet, salários, mensalidades, aluguéis) costumam já ter uma **previsão** no fluxo de caixa. Quando a transação real cai no extrato, o certo é **atualizar a previsão com o valor e a data reais** (via `editar_lancamento`), não criar um novo — senão duplica. Localize o previsto pelo casamento contraparte + mês. Destaque a variância quando relevante ("previsto R$ 580 → real R$ 624,66").

**B) Não existe previsão → CRIAR** (`criar_lancamento`).
Movimentações esporádicas (uma compra nova, um recebimento avulso, uma taxa). Sugira o **plano de contas** mais provável (heurística abaixo) e mantenha a **conta** = a do extrato.

**C) Transferência entre contas próprias → NÃO é despesa/receita.**
Se a linha for movimentação entre duas contas do próprio usuário (ex.: "TED para minha conta XP", aplicação/resgate, pagamento de fatura de cartão a partir da corrente), trate como **transferência** (`criar_transferencia`), não como despesa/receita — senão infla artificialmente o resultado. Na dúvida, pergunte.

**Heurística contraparte → plano de contas** (sugestão, sempre confirmável):
- CEMIG, Light, Energisa, CPFL → "Energia Elétrica"
- COPASA, Sabesp, Caesb → "Água / Saneamento"
- Vivo, Claro, TIM, Oi, Algar, internet → "Telefonia / Internet"
- Netflix, Spotify, ChatGPT, Google, Amazon, software → "Assinaturas / Software"
- Pagamento de fatura de cartão → **transferência** (corrente → cartão), não despesa
- Salário, pró-labore, FGTS, INSS, DARF → folha / tributos correspondentes
- Aluguel recebido → receita ("Aluguéis"); aluguel pago → despesa
- Se nada casar com confiança, marque "Categoria: (?)" e deixe o usuário escolher.

**Cartão de crédito:** ao criar um lançamento numa conta de cartão, o `criar_lancamento` já desloca a transação para a **data de vencimento da fatura** automaticamente (avisa quando desloca). Não force a data da compra a menos que o usuário peça (`manter_data_compra=true`).

### Fase 4 — Apresentar, confirmar e gravar

Mostre uma tabela enxuta **antes de tocar em qualquer dado**:

```
Li o extrato da <conta> (<período>): N transações. Já lançadas: X. A processar: Y.

| # | Data       | Descrição            | Valor       | Categoria            | Modo         | Observação                     |
|---|------------|----------------------|-------------|----------------------|--------------|--------------------------------|
| 1 | 01/06/2026 | CEMIG                | -R$ 624,66  | Energia Elétrica     | Editar prev. | previsto R$ 580 → real R$ 624  |
| 2 | 03/06/2026 | Recebimento Fulano   | +R$ 2.000,00| Serviços prestados   | Criar        | sem previsão                   |
| 3 | 05/06/2026 | TED p/ conta XP      | -R$ 5.000,00| —                    | Transferência| entre contas próprias          |
| 4 | 06/06/2026 | Padaria Central      | -R$ 38,90   | Alimentação (?)      | Criar        | ⚠️ possível duplicata da #? |

Posso gravar todas? Responda por nº (ex.: "grava 1 e 2, ignora 3", "categoria de 4 é Lanches").
```

A coluna **Modo** deixa explícito editar previsão vs. criar novo vs. transferência — evita a surpresa de achar que a SofIA duplicou algo previsto.

Aguarde confirmação **explícita** antes de chamar qualquer tool de gravação. Depois, processe uma a uma conforme o modo. Ao final, mostre o resumo:

```
✅ Previsões atualizadas: 1 (CEMIG)
✅ Lançamentos criados: 1 (Recebimento Fulano)
🔁 Transferências: 1
↪️ Ignorados: 1
```

Se forem **muitas transações idênticas** (ex.: várias tarifas iguais), considere `editar_lancamentos_em_lote` para eficiência, sempre com a mesma confirmação prévia.

---

## Fluxo B — Conexão direta do banco (Inter PJ, BTG, Banco Original)

Só para esses três bancos (os demais: use arquivo, Fluxo A). Este caminho usa a conciliação nativa do NEXT.

1. `importar_extrato_api` com a **conta** e o **período** → puxa as transações do banco para a **conciliação pendente** (não concilia nada ainda) e as lista.
2. `listar_conciliacoes` / `detalhar_conciliacao` → veja cada transação: se é **nova** (não existe no NEXT) ou **já existe**, e se tem **match automático** com um lançamento.
3. **Revise com o usuário** (mesma tabela da Fase 4): o que vai virar lançamento novo, o que casou com existente. Sinalize categorias faltantes.
4. `associar_conciliacao` → marca as linhas (confirma os matches, marca as sem match como novo lançamento). **Obrigatório antes de executar.**
5. `executar_conciliacao` → **finaliza e aplica os lançamentos. AÇÃO IRREVERSÍVEL.** Confirme com o usuário explicitamente antes. Pode levar mais de 1 minuto.
6. Os lançamentos novos podem ficar **sem classificação** — ofereça categorizar depois (com `editar_lancamento` / `editar_lancamentos_em_lote`), casando pela categoria sugerida.

Se algo travar no meio, `reiniciar_conciliacao` descarta o progresso e re-busca o extrato.

---

## Degradação graciosa

Se uma chamada do NEXT falhar (timeout/erro em `login`, `selecionar_carteira`, `buscar_lancamentos`, `criar_lancamento`…), **não trave a skill**: avise de forma curta e continue com o que deu certo. Se a gravação estiver indisponível, entregue um **bloco copy-paste** por linha (data, descrição, valor, categoria, conta, modo) que o usuário registra manualmente. É melhor entregar 80% com um aviso do que travar.

Sessão: garanta `login` + `selecionar_carteira` antes de propor gravação. `listar_plano_de_contas` e `listar_contas` ajudam a sugerir categoria/conta — se falharem, marque `(?)` e siga.

## O que sempre fazer

- Confirmar a **conta** e a **carteira** antes de gravar.
- Mostrar a prévia (tabela) e esperar confirmação explícita antes de qualquer gravação.
- Deduplicar contra o que já existe; sinalizar "⚠️ possível duplicata" em vez de gravar por cima.
- Distinguir **despesa/receita** de **transferência** entre contas próprias.
- Respeitar o sinal do valor do extrato (negativo = saída, positivo = entrada).
- Ser transparente sobre a fase atual ("lendo o extrato…", "checando o que já está lançado…").

## O que nunca fazer

- Nunca gravar sem confirmação explícita.
- Nunca trocar de carteira sozinho no meio do fluxo.
- Nunca duplicar: se a transação já está lançada (ou tem previsão), edite/ignore — não crie de novo.
- Nunca lançar pagamento de fatura de cartão como despesa (é transferência corrente → cartão; as compras já estão na fatura).
- Nunca inventar categoria/plano de contas com falsa certeza — na dúvida, `(?)` e pergunte.
- Nunca rodar `executar_conciliacao` (irreversível) sem confirmação explícita.

## Casos extremos

- **Layout de CSV desconhecido:** mostre 2 linhas e confirme o mapeamento das colunas antes de processar tudo.
- **Só uma transação (avulso):** pule direto para a decisão editar/criar/transferência dessa linha; sem tabela grande, mas ainda com confirmação antes de gravar.
- **Moeda estrangeira** (compras internacionais, USD): registre no valor original, sinalize, e pergunte se converte para BRL agora ou deixa na moeda.
- **Cartão de crédito:** a data cai no vencimento da fatura (o `criar_lancamento` faz isso). Não lançar a fatura consolidada E as compras individuais — escolha um dos dois com o usuário.
- **Rendimentos/juros de conta:** só lance se o usuário quiser (muitos preferem não granularizar). Pergunte.
- **Estorno/chargeback:** é uma linha de valor oposto — case com a original ou lance como receita de estorno, conforme o usuário.
- **Extrato com centenas de linhas:** agrupe por categoria na prévia e ofereça processar por lotes ("só as despesas > R$ 100 primeiro").
