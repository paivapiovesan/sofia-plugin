# SofIA — plugin do NEXT Finance & Business

> **English summary.** SofIA is the AI agent of [NEXT Finance & Business](https://finance.net.br), a Brazilian personal and business finance platform. This repository is a Claude plugin marketplace with one plugin, `sofia-next-finance`, which connects Claude to the hosted NEXT MCP server (`https://mcp.finance.net.br/mcp`, OAuth 2.1 — each user signs in to their own NEXT account) and ships **seven agent skills**: statement import, financial dashboard, monthly closing, overdue-receivables collection, investment performance, employee cost and tax-regime comparison. The server's tools can read, create, edit and permanently delete records, record payments and transfers in NEXT's books, issue contract billing, send real collection e-mails to customers and connect bank accounts through Open Finance. The skills and the rest of this README are written in Brazilian Portuguese, the language of the product's users.

Plugin do Claude com a **SofIA**, agente de IA do [NEXT Finance & Business](https://finance.net.br). Conecta o Claude ao conector hospedado do NEXT (ferramentas de lançamentos, conciliação, documentos, contratos, propostas, investimentos, análises) e adiciona **skills** que padronizam os fluxos.

- **Ferramentas:** vêm do conector hospedado `https://mcp.finance.net.br/mcp` (OAuth — cada usuário entra na própria conta NEXT e vê só os seus dados).
- **Skills (7):** lançamento de extrato, painel financeiro, fechamento mensal, cobrança de inadimplentes, investimentos, custo do empregado e comparador de regime tributário — detalhes em [plugin/sofia-next-finance/README.md](plugin/sofia-next-finance/README.md).

## Instalar

No Claude Code (ou Claude Desktop com plugins):

```
/plugin marketplace add paivapiovesan/sofia-plugin
/plugin install sofia-next-finance@paivapiovesan
```

No primeiro uso de uma ferramenta, o Claude abre o **login no navegador** (OAuth) — entre com a sua conta NEXT e autorize. Nenhuma credencial passa pelo chat.

## Como usar

Peça em linguagem natural: _"lança o extrato dessa conta"_, _"concilia o Inter"_, _"como fechou o mês?"_, _"quanto custa um funcionário?"_, _"qual o melhor regime tributário?"_.

## Segurança

- Credenciais **nunca** pelo chat — login sempre pelo navegador (OAuth).
- As ferramentas do servidor podem **gravar, enviar e excluir** dados na sua conta NEXT: criam e editam registros, dão baixa em títulos, enviam e-mail de cobrança a clientes, excluem lançamentos e contatos e conectam contas via Open Finance. A lista completa e como cada ação é confirmada estão no [README do plugin](plugin/sofia-next-finance/README.md#o-que-as-ferramentas-do-servidor-podem-fazer).

---

© Paiva Piovesan Ltda. Uso sujeito aos Termos do NEXT Finance. Suporte: rodrigo@paiva.com.br
