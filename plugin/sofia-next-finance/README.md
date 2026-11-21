# SofIA — NEXT Finance & Business

> **English summary.** SofIA is the AI agent of [NEXT Finance & Business](https://finance.net.br), a Brazilian personal and business finance platform. This plugin connects Claude to the hosted NEXT MCP server (`https://mcp.finance.net.br/mcp`, OAuth 2.1 + PKCE — each user signs in to their own NEXT account in the browser) and adds **seven agent skills**: statement import (`lancar-transacoes-extrato`), financial dashboard (`painel-financeiro`), monthly closing (`fechamento-mensal`), overdue-receivables collection (`cobranca-inadimplentes`), investment performance (`investimentos-rentabilidade`), employee cost (`custo-do-empregado`) and tax-regime comparison (`comparador-regime-tributario`). Nothing is written without the user's confirmation. The skills and the rest of this README are in Brazilian Portuguese, the language of the product's users.

**SofIA** é a agente de IA do [NEXT Finance & Business](https://finance.net.br) para gestão financeira de pessoas e empresas: **lança, concilia e analisa** a partir dos seus dados reais, direto no Claude.

Este plugin conecta o Claude ao servidor MCP hospedado do NEXT (`https://mcp.finance.net.br/mcp`) — que expõe mais de 100 ferramentas financeiras (lançamentos, contas a pagar/receber, conciliação bancária, documentos fiscais, contratos, propostas, CRX, Open Finance, análises) — e adiciona **skills** que padronizam os fluxos com mais decisões, para um comportamento previsível e seguro.

## O que vem no plugin

### Conector (servidor MCP remoto)
- **URL:** `https://mcp.finance.net.br/mcp` (Streamable HTTP)
- **Autenticação:** OAuth 2.1 + PKCE (S256) + Dynamic Client Registration — o login é feito no navegador, pela sua conta NEXT. Nenhuma credencial passa pelo chat.
- **Multi-carteira:** você escolhe a carteira (pessoal/empresa) a cada sessão.

### Skills (7)
| Skill | O que faz |
|---|---|
| **lancar-transacoes-extrato** | Transforma um extrato (OFX/CSV/PDF ou conexão direta do banco) em lançamentos: lê, deduplica, casa com o previsto (edita) ou cria novo, categoriza e grava — sempre com sua confirmação. Lançamento avulso é o caso simples do mesmo fluxo. |
| **painel-financeiro** | Monta um dashboard visual (artefato HTML) da carteira a partir dos dados reais: patrimônio, **fluxo de caixa consolidado projetado** (saldo dia a dia, contribuição de cada conta, consolidado em verde/vermelho), inadimplência, despesas por categoria, previsto × realizado, faturamento e investimentos. Só leitura; nunca inventa número. |
| **cobranca-inadimplentes** | Lista os inadimplentes (por cliente, com aging) e **prevê quem tende a atrasar** (títulos já em cobrança a vencer, pedidos de prorrogação, crônicos de assinatura). Conduz a cobrança — monta a mensagem e **só envia após confirmação**. |
| **fechamento-mensal** | Fecha o mês (só realizado) e entrega um **relatório gerencial** (artefato HTML): resultado **mês × ano (YTD)** no primeiro painel (receita − **despesas incorridas**, margem e média mensal), despesas incorridas por categoria e fluxo do mês. **Adapta-se a PF ou PJ** (pelo `tipo_pessoa` da carteira): PJ mostra faturamento/margem/top clientes/**faturado × recebido**/inadimplência; PF mostra receitas por fonte/**superávit**/taxa de sobra. Não usa previsto/orçamento. Retrospectivo; só leitura. |
| **investimentos-rentabilidade** | Panorama dos investimentos: **alocação** por classe, **rentabilidade** oficial (mês/acumulado), **dividend yield** de ações/FIIs (sobre custo e cotação, anualizado 12m) e **comparação com indicadores** (CDI/IPCA/IGP-M + cadastrados — o usuário escolhe, nunca cravando o CDI). Só leitura; falha = ND, nunca zero. |
| **custo-do-empregado** | Infográfico **"quanto custa um empregado"** (fluxo Sankey) a partir da folha real: quanto a empresa paga/ano e para onde vai — **líquido, VR, VT/VA, previdência, FGTS** e (só Lucro Real) terceiros — + custo/hora. Calcula os encargos pelo **regime** (Simples sem patronal/RAT/terceiros; Lucro Real com; **doméstico** no DAE). Um por funcionário + consolidado. **Alerta folha incompleta** (ex.: salário pago em outra carteira) e nunca inventa o salário. Só leitura. |
| **comparador-regime-tributario** | Compara **Simples, Simples+CBS/IBS por fora, Lucro Presumido e Lucro Real**: quanto a empresa **paga hoje × pagaria** em cada um, com carga efetiva (%) e recomendação. Dois cenários da **reforma** (ano corrente em transição + regime-alvo pleno CBS/IBS). Puxa faturamento/RBT12, folha (Fator R) e imposto atual da carteira e deixa **ajustar** (ISS, créditos, alíquotas). Relatório HTML. **Apoio à decisão com premissas — não substitui o contador.** Só leitura. |

## Como usar

1. Instale o plugin no Claude.
2. Na primeira chamada de uma ferramenta do NEXT, o Claude abre o login no navegador (OAuth) — entre com sua conta NEXT e autorize.
3. Peça em linguagem natural: _"lança o extrato dessa conta"_, _"concilia o Inter"_, _"o que tenho a pagar essa semana?"_, _"como está a rentabilidade da carteira?"_.

## Segurança

- Credenciais **nunca** pelo chat — o login é sempre pelo navegador (OAuth).
- Nada é gravado sem **confirmação explícita** do usuário.
- Ações sensíveis exigem um passo de confirmação adicional.

## Suporte

- Site: https://finance.net.br
- Contato: rodrigo@paiva.com.br

---

© Paiva Piovesan Ltda. Todos os direitos reservados. Uso do conector sujeito aos Termos de Uso do NEXT Finance.
