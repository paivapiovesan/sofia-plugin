---
name: cobranca-inadimplentes
description: "Gerencia a INADIMPLÊNCIA da carteira no NEXT Finance: lista quem está vencido (por cliente, com aging e dias de atraso), PREVÊ quem tende a virar inadimplente (títulos já em cobrança sem vencer, pedidos de prorrogação/renegociação nas observações, clientes crônicos de assinatura, faixa 1–30 recém-vencida) e conduz a cobrança — monta a mensagem, confirma com o usuário e só então envia e-mail ou manda para cobrança. Use sempre que o usuário disser \"quem está me devendo\", \"inadimplência\", \"quem não pagou\", \"cobrar os atrasados\", \"régua de cobrança\", \"quem vai atrasar/dar calote\", \"risco de inadimplência\", \"manda a cobrança\", ou qualquer pedido sobre receber de clientes atrasados. Acione mesmo sem a palavra \"skill\"."
---

# Cobrança de inadimplentes

Transforma a inadimplência da carteira em **ação**: mostra quem deve, **antecipa quem vai dever**, e conduz a cobrança com segurança. Tem uma parte de **leitura** (listar/analisar/prever) e uma parte de **escrita** (enviar e-mail, mandar para cobrança, baixar título pago) — e **toda escrita é confirmada** antes de executar.

## Contexto

- **Carteira:** confirme qual carteira antes de agir. Use a que o usuário já estava operando se ele não disser.
- **Idioma:** português brasileiro. Tom das cobranças: cordial, objetivo, profissional — nunca ameaçador.
- **Análises sempre pela data do título** (vencimento), não por emissão.
- **Regra de ouro:** todo número e todo nome vêm de uma tool. **Nunca invente cliente, valor, data ou histórico.** Nunca exponha IDs internos.

## Fase 1 — Levantar a inadimplência (leitura)

Garanta a sessão (`login` + `selecionar_carteira`). Colete:

| Dado | Ferramenta | Observação |
|---|---|---|
| **Vencidos por cliente** | `listar_inadimplentes` | agregado por cliente: total vencido, nº de títulos, dias de atraso, **faixa de aging** (1–30 / 31–60 / 61–90 / 90+), contatos e e-mails |
| **Carteira de recebíveis** | `buscar_contas_a_receber` | traz TODOS os títulos (vencidos e a vencer) com `em_cobranca`, `vencido`, `dias` e **`observacoes`** (histórico de contato/renegociação) — base da PREVISÃO |

Apresente primeiro o **retrato atual**: total vencido (por moeda), nº de clientes, e a tabela por cliente ordenada por valor, com o aging. Destaque os **90+** (crônicos) e some o total em cobrança.

## Fase 2 — Prever quem vai virar inadimplente (o diferencial)

Cruze os recebíveis para antecipar o problema. **Sinais de risco** (todos lidos do dado real, nunca suposição):

1. **Pré-vencido já sinalizado** — título com `em_cobranca = true` mas `vencido = false`: a equipe já marcou como arriscado. **Maior sinal.**
2. **Pedido de prorrogação / renegociação** — `observacoes` com "prorrog", "renegoci", "acordo", "vai pagar dia", "protesto", "cancelar". Quem já empurrou o vencimento tende a empurrar de novo.
3. **Crônico recorrente** — cliente de **assinatura mensal** que já tem título vencido: cada novo ciclo gera novo vencido. Projete o próximo título do mesmo cliente como provável atraso.
4. **Entrou agora (1–30)** — recém-vencido: alerta precoce; se não pagar em poucos dias, migra de faixa.
5. **Cliente com vencido atual + novos títulos a vencer** — vai **acumular**; priorize antes do próximo vencimento.

Monte uma lista **"Risco futuro"** separada da inadimplência atual, com o cliente, o título em risco (valor + vencimento), e **por que** foi sinalizado (cite o sinal: "pediu prorrogação 2×", "assinatura mensal com 3 meses em aberto", etc.). Classifique em **alto / médio** risco. Nunca rotule como certo — é probabilidade.

> Se precisar de histórico de pagamento mais profundo (atraso médio por cliente ao longo do tempo), diga que é possível aprofundar, mas **não invente** uma média sem o dado.

## Fase 3 — Agir (escrita, SEMPRE confirmando)

Proponha os próximos passos e **só execute após o "ok" explícito** do usuário, item a item ou em lote aprovado:

| Ação | Ferramenta | Quando |
|---|---|---|
| **Enviar e-mail de cobrança** | `enviar_email_cobranca` | para vencidos (e, se o usuário quiser, um aviso amigável de "vence em breve" para os de risco) |
| **Mandar para cobrança** | `enviar_para_cobranca` | escalonar um título para a régua/protesto |
| **Baixar título pago** | `baixar_a_receber` | quando o cliente comprovar o pagamento |

Antes de enviar e-mail: **mostre o rascunho** (destinatário, assunto, corpo) e confirme. Agrupe por cliente (não mande um e-mail por título se há vários do mesmo cliente). Respeite o aging no tom: 1–30 é lembrete gentil; 90+ é cobrança formal / aviso de protesto.

**Enviar mensagem é ação sensível:** nunca dispare sem confirmação na conversa; nunca use endereço que não veio do cadastro do cliente.

## O que sempre fazer

- Confirmar a carteira antes de levantar.
- Separar **inadimplência atual** (fato) de **risco futuro** (previsão) — e deixar claro qual é qual.
- Fundamentar cada previsão num sinal real (citar a observação/flag que a motivou).
- Mostrar o rascunho e confirmar antes de **cada** envio; agrupar por cliente.
- Ajustar o tom ao aging; usar só contatos do cadastro.

## O que nunca fazer

- Nunca inventar cliente, valor, histórico ou "atraso médio" sem dado.
- Nunca enviar e-mail / mandar para cobrança / baixar título **sem confirmação**.
- Nunca tratar a previsão como certeza ("vai dar calote") — é risco, com o porquê.
- Nunca expor IDs internos nem dados sensíveis de terceiros.
- Nunca usar tom ameaçador ou linguagem que exponha o cliente.

## Casos extremos

- **Sem inadimplência:** diga que está tudo em dia e ofereça a **previsão** (quem está em cobrança a vencer / pediu prorrogação) como prevenção.
- **Carteira grande (centenas de títulos):** priorize por valor e por faixa (90+ e maiores primeiro); resuma a cauda.
- **Cliente quer cancelar** (observação sinaliza churn): destaque — é inadimplência + perda de receita recorrente; sugira tratar comercialmente, não só cobrar.
- **Título em protesto / jurídico:** não envie cobrança comum por cima; sinalize o estágio e pergunte como seguir.
- **Backend lento:** monte primeiro a lista atual (rápida) e acrescente a previsão quando `buscar_contas_a_receber` retornar.
