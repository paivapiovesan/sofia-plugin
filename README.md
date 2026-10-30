# SofIA — plugin do NEXT Finance & Business

Plugin do Claude com a **SofIA**, agente de IA do [NEXT Finance & Business](https://finance.net.br). Conecta o Claude ao conector hospedado do NEXT (ferramentas de lançamentos, conciliação, documentos, contratos, propostas, investimentos, análises) e adiciona **skills** que padronizam os fluxos.

- **Ferramentas:** vêm do conector hospedado `https://mcp.finance.net.br/mcp` (OAuth — cada usuário entra na própria conta NEXT e vê só os seus dados).
- **Skills:** painel financeiro, fechamento mensal, cobrança de inadimplentes, investimentos, custo do empregado e comparador de regime tributário.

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
- Nada é gravado sem **confirmação** do usuário; ações sensíveis exigem um passo de confirmação adicional.

---

© Paiva Piovesan Ltda. Uso sujeito aos Termos do NEXT Finance. Suporte: rodrigo@paiva.com.br
