# SofIA — NEXT Finance & Business

> **English summary.** SofIA is the AI agent of [NEXT Finance & Business](https://finance.net.br), a Brazilian personal and business finance platform. This plugin connects Claude to the hosted NEXT MCP server (`https://mcp.finance.net.br/mcp`, OAuth 2.1 + PKCE — each user signs in to their own NEXT account in the browser) and adds **seven agent skills**: statement import (`lancar-transacoes-extrato`), financial dashboard (`painel-financeiro`), monthly closing (`fechamento-mensal`), overdue-receivables collection (`cobranca-inadimplentes`), investment performance (`investimentos-rentabilidade`), employee cost (`custo-do-empregado`) and tax-regime comparison (`comparador-regime-tributario`). The server's tools can create, edit and delete records and send collection e-mails to customers; see [In English](#in-english) below for the full list and how each action is confirmed. The skills and the rest of this README are in Brazilian Portuguese, the language of the product's users.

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

## O que as ferramentas do servidor podem fazer

O plugin declara um único servidor remoto, `https://mcp.finance.net.br/mcp`, operado pela Paiva Piovesan. Ele só age na conta NEXT em que você fez login, com as permissões que você já tem nela. Além de consultar, as ferramentas **gravam, enviam e excluem dados**:

| Capacidade | O que acontece | Ferramentas |
|---|---|---|
| **Consultar** | Lê contas, lançamentos, títulos, documentos, contratos, investimentos, contatos e RH. Não altera nada. | `listar_*`, `buscar_*`, `consultar_*`, `analisar_*`, `detalhar_*`, entre outras |
| **Criar e alterar** | Grava no NEXT contas, lançamentos, documentos, contratos, propostas, contatos, registros de CRM, recibos de RH e anexos. | `criar_*`, `editar_*`, `cadastrar_*`, `importar_*`, `anexar_*`, `atualizar_contato`, `reajustar_contrato`, entre outras |
| **Enviar a terceiros** | Envia um **e-mail real de cobrança ao cliente** do título, pelo serviço de e-mail configurado na carteira. | `enviar_email_cobranca` |
| **Emitir faturamento** | Gera os documentos de cobrança das parcelas de um contrato. | `gerar_faturamento_contrato` |
| **Registrar pagamentos, recebimentos e transferências** | Dá baixa em títulos, move título para cobrança e registra transferência entre contas **nos registros do NEXT**. | `baixar_a_pagar`, `baixar_a_receber`, `enviar_para_cobranca`, `criar_transferencia` |
| **Excluir** | Apaga lançamentos, contatos, recibos de RH e anexos, **sem desfazer**. A manutenção do plano de contas também pode excluir planos de transferência órfãos. | `excluir_lancamento`, `excluir_contato`, `excluir_recibo_rh`, `remover_anexo_lancamento`, `reparar_planos_transferencia` |
| **Conciliação bancária** | Aplica o extrato à conta (irreversível) ou descarta a conciliação em andamento. | `executar_conciliacao`, `reiniciar_conciliacao` |
| **Conexões e acesso** | Conecta ou desconecta uma conta bancária via Open Finance (Pluggy), com autorização sua no banco; cria um cadastro com carteira de teste; entra e sai da sessão. **Não** altera permissões de outros usuários. | `conectar_open_finance`, `iniciar_open_finance_qr`, `associar_conta_open_finance`, `desassociar_conta_open_finance`, `criar_carteira`, `login`, `logout` |
| **Acessar a internet** | Lê um post do Instagram, uma nota fiscal por URL ou baixa um arquivo a anexar, a partir do link que você fornecer. | `ler_post_instagram`, `importar_nfce_por_url`, `anexar_arquivo_*` |

### Confirmações

- **Código de confirmação emitido pelo servidor:** e-mail de cobrança, mover para cobrança, baixas, transferências, exclusão de lançamento e de recibo de RH, come-cotas e reparo de planos. A primeira chamada só mostra o efeito; a ação depende de uma segunda chamada com o código.
- **Prévia antes de gravar (`confirmar`):** exclusão de contato, contratos, propostas, recibos de RH, edição em lote, importação de contatos e de NFC-e por HTML, entre outras.
- **Demais gravações** (por exemplo, criar ou editar um lançamento, remover um anexo, concluir a conciliação) executam na primeira chamada. Nelas, a confirmação é a que o Claude pede antes de usar a ferramenta.

### In English

The plugin declares one remote server, `https://mcp.finance.net.br/mcp`. Acting only on the NEXT account you sign in to, its tools can **read** financial data; **create and edit** records; **send** a real collection e-mail to a customer (`enviar_email_cobranca`); **issue** contract billing documents (`gerar_faturamento_contrato`); **record** payments, receipts and transfers in NEXT's books; **permanently delete** entries, contacts, HR receipts and attachments (`excluir_*`, `remover_anexo_lancamento`); **apply or restart** a bank reconciliation; **connect or disconnect** a bank account through Open Finance; and **create** a trial account (`criar_carteira`). They do not change other users' permissions. Collection e-mails, settlements, transfers and deletion of entries and HR receipts require a server-issued confirmation code.

## Como usar

1. Instale o plugin no Claude.
2. Na primeira chamada de uma ferramenta do NEXT, o Claude abre o login no navegador (OAuth) — entre com sua conta NEXT e autorize.
3. Peça em linguagem natural: _"lança o extrato dessa conta"_, _"concilia o Inter"_, _"o que tenho a pagar essa semana?"_, _"como está a rentabilidade da carteira?"_.

## Segurança

- Credenciais **nunca** pelo chat — o login é sempre pelo navegador (OAuth).
- As ferramentas podem gravar, enviar e excluir dados: veja [o que elas fazem e como cada ação é confirmada](#o-que-as-ferramentas-do-servidor-podem-fazer).

## Suporte

- Site: https://finance.net.br
- Contato: rodrigo@paiva.com.br

---

© Paiva Piovesan Ltda. Todos os direitos reservados. Uso do conector sujeito aos Termos de Uso do NEXT Finance.
