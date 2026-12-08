# VEX — case study

**English** · [Português](#português)

VEX is a web management system for sellers on Mercado Livre and Shopee. It puts
orders, stock, finance, promotions, ads, labels and invoices for several store
accounts in one place. I built it alone, starting in July 2026, working paired
with Claude Code. It runs in production every day.

This repository is documentation only. The source code is private. Public site:
[usevex.com.br](https://usevex.com.br).

- [Architecture](docs/architecture.md)
- [Decisions, long form](docs/decisions.md)

## The problem

A seller with more than one marketplace account ends up with one browser tab per
account, one export per report and a spreadsheet to glue them together. Stock is
counted in one place and sold in five. The marketplace payout never matches the
order total, and nobody knows which orders were paid and which were not. Every
answer ("what did we earn last week?", "can I run this promotion without losing
money?") costs an afternoon of copying and pasting.

## What VEX does

| Module | What it covers |
|---|---|
| Dashboard | Sales, margin and trends across every account, by day and by month |
| Orders | One list for all accounts and both marketplaces, with per-order cost, fees, shipping and margin |
| Products and listings | Catalog by SKU, listings per platform, kits built from base products, SKU fixes pushed back to the marketplace |
| Stock | Shelf counts (shared across devices), entries, manual exits, and three separate stock figures (see decisions) |
| Finance | Receivables from marketplace sales, bank and wallet statements, reconciliation, cash flow and accrual views |
| Promotions | Campaign candidates, margin rules, bulk price changes inside a campaign, with floor and ceiling checks |
| Ads | Campaign metrics per listing and scheduled on/off rules |
| Labels and invoices | Label printing as a background job, shipping and invoice status, incoming invoice reading |
| Customer service | Marketplace questions and chat in one inbox |
| Operations | Team tasks and work cycles |
| Chrome extension | Adds margin, cost and stock data directly on the marketplace seller pages |
| Mobile (PWA) | Installable app with push notifications for new orders and loss alerts |
| Multi-tenant | Several client companies on the same install, isolated in the database |

Two marketplaces are in production. The groundwork (data model and connection
layer) for TikTok Shop, Amazon and AliExpress is in place.

## Architecture overview

A FastAPI application serves the panel and the API. A React 19 + TypeScript
front end (built with Vite) is served as static files. Scheduled collectors,
run by systemd timers, pull orders, listings, fees and statements from the
official marketplace APIs; webhooks speed up the order path. Everything lands in
one PostgreSQL database, where row-level security separates tenants. Nginx sits
in front. A separate test channel runs next to production on the same server.

See [docs/architecture.md](docs/architecture.md) for the diagram and data flow.

## Hard decisions

Short versions below; context, alternatives and trade-offs are in
[docs/decisions.md](docs/decisions.md).

1. **Tenant isolation lives in the database, and was tested against production.**
   Every table carries a non-null tenant id and a row-level security policy. The
   application connects with a role that cannot bypass it. *Trade-off:* every
   script and background job must set the tenant explicitly, or it silently reads
   nothing.
2. **Fail closed: nothing leaks.** No identified tenant means an empty answer,
   never a default. New write routes are born with their guard. *Trade-off:* some
   bugs show up as empty screens instead of wrong data, which is the point, but
   it costs debugging time.
3. **Test channel and production are separate, and release is an explicit
   promote step.** Pushing code does not deploy. Promotion moves production to a
   commit already validated in the test channel, restarts and checks health.
   Database migrations run before promotion. *Trade-off:* one shared database
   means migrations must be backward compatible with the code still running.
4. **Off-site backups are encrypted with a key the server does not have.** The
   server can encrypt but cannot decrypt. A local copy is restored automatically
   every week to prove the backup works. *Trade-off:* losing the private key
   means losing every off-site copy.
5. **Official APIs and webhooks only, with jobs that are safe to run twice.** No
   scraping of seller pages for data that feeds the books. Collectors are
   incremental, locked against overlap, and batch writers check the value they
   expect before changing it. *Trade-off:* slower to build, and some data the
   marketplaces do not expose simply is not available.
6. **Three stock figures, not one.** Physical (on the shelf), effective (what can
   be sold) and estimated (what will be there by a date). *Trade-off:* more to
   explain on screen, but every report now answers one clear question.
7. **Reconciliation shows what is wrong, not a percentage.** A sale is a
   receivable; the marketplace credit settles it. The screen lists only the loose
   ends. *Trade-off:* the order of operations matters, and running it on bad
   expected values creates false alarms.

## How it was built

One developer, paired with Claude Code from the first commit. I decide product,
scope and order; the AI writes most of the code under rules kept in the
repository: never commit or deploy without explicit approval, measure before
claiming, a number in a comment needs a date and a source, a fix needs a test
that fails without it. Every change goes through the test channel first.

The workflow itself (agents, rules, checklists) is documented in
[claude-code-solo-team](https://github.com/pedro-gingeira/claude-code-solo-team).

## Numbers

| | |
|---|---|
| Commits | 1,300 |
| Commits co-authored with Claude | 1,163 |
| Automated tests (test functions) | 6,270 |
| SQL migrations | 104 |
| Marketplaces in production | 2 (Mercado Livre, Shopee) |
| Marketplaces with groundwork | 3 (TikTok Shop, Amazon, AliExpress) |
| Developers | 1 |
| Started | July 2026 |

**Stack:** Python, FastAPI, PostgreSQL, JavaScript, React 19, TypeScript, Vite,
Linux, Nginx, systemd. Pinned dependencies, audited weekly with `pip-audit`.

## Screenshots

Not published yet. Images will use fictitious data only; see
[docs/screenshots/TODO.md](docs/screenshots/TODO.md).

## License

Documentation only, all rights reserved. See [LICENSE](LICENSE).

---

## Português

O VEX é um sistema web de gestão para vendedores do Mercado Livre e da Shopee.
Ele junta pedidos, estoque, financeiro, promoções, Ads, etiquetas e notas de
várias contas de loja num lugar só. Construí sozinho, a partir de julho de 2026,
trabalhando em par com o Claude Code. Roda em produção todos os dias.

Este repositório é só documentação. O código-fonte é privado. Site público:
[usevex.com.br](https://usevex.com.br).

- [Arquitetura](docs/architecture.md) (em inglês)
- [Decisões, versão longa](docs/decisions.md) (em inglês)

### O problema

Quem vende com mais de uma conta de marketplace acaba com uma aba por conta, uma
exportação por relatório e uma planilha para colar tudo. O estoque é contado num
lugar e vendido em cinco. O repasse do marketplace nunca bate com o total do
pedido, e ninguém sabe quais pedidos foram pagos. Cada pergunta ("quanto
ganhamos semana passada?", "dá para entrar nessa promoção sem prejuízo?") custa
uma tarde de copiar e colar.

### O que o VEX faz

| Módulo | O que cobre |
|---|---|
| Dashboard | Vendas, margem e tendências de todas as contas, por dia e por mês |
| Pedidos | Uma lista para todas as contas e os dois marketplaces, com custo, tarifas, frete e margem por pedido |
| Produtos e anúncios | Catálogo por SKU, anúncios por plataforma, kits montados de produtos base, correção de SKU devolvida ao marketplace |
| Estoque | Contagem de prateleira (compartilhada entre aparelhos), entradas, saídas manuais e três medidas de estoque (ver decisões) |
| Financeiro | Contas a receber das vendas, extratos de banco e carteira, conciliação, fluxo de caixa e competência |
| Promoções | Candidatos a campanha, regras de margem, alteração de preço em massa dentro da campanha, com piso e teto |
| Ads | Métricas por anúncio e regras de liga/desliga por horário |
| Etiquetas e notas | Impressão de etiqueta como tarefa em segundo plano, situação de envio e nota, leitura de nota de entrada |
| Atendimento | Perguntas e chat dos marketplaces numa caixa só |
| Operação | Tarefas da equipe e ciclos de trabalho |
| Extensão do Chrome | Mostra margem, custo e estoque direto nas páginas do vendedor no marketplace |
| Celular (PWA) | App instalável com notificação de venda nova e de prejuízo |
| Multiempresa | Várias empresas clientes na mesma instalação, isoladas no banco |

Dois marketplaces em produção. A fundação (modelo de dados e camada de conexão)
para TikTok Shop, Amazon e AliExpress já existe.

### Arquitetura em resumo

Uma aplicação FastAPI serve o painel e a API. O front-end em React 19 +
TypeScript (build com Vite) é servido como arquivo estático. Coletores agendados
por timers do systemd buscam pedidos, anúncios, tarifas e extratos nas APIs
oficiais; webhooks aceleram o caminho do pedido. Tudo cai num único PostgreSQL,
onde a segurança por linha (RLS) separa os clientes. O Nginx fica na frente. Um
canal de teste roda ao lado da produção no mesmo servidor.

### Decisões difíceis

1. **O isolamento entre clientes mora no banco, e foi testado contra a produção.**
   Toda tabela tem id de cliente não nulo e política de RLS; a aplicação conecta
   com um papel que não consegue contorná-la. *Custo:* todo script e toda tarefa
   precisa declarar o cliente, ou lê vazio em silêncio.
2. **Falhar fechado: nada vaza.** Sem cliente identificado, a resposta é vazia,
   nunca um padrão. Rota de escrita nasce com a sua guarda. *Custo:* alguns
   defeitos aparecem como tela vazia em vez de dado errado — que é a intenção,
   mas dá trabalho de diagnóstico.
3. **Canal de teste e produção separados, com promoção explícita.** Enviar código
   não é publicar. Promover leva a produção a um commit já validado no canal de
   teste, reinicia e confere a saúde. Migration roda antes de promover. *Custo:*
   com um banco só, a migration precisa conviver com o código que ainda está no ar.
4. **Backup fora do servidor, cifrado com chave que o servidor não tem.** O
   servidor cifra e não decifra. Uma cópia local é restaurada toda semana para
   provar que o backup funciona. *Custo:* perder a chave privada é perder as cópias
   de fora.
5. **Só API oficial e webhook, com tarefas que podem rodar duas vezes.** Coleta
   incremental, com trava contra sobreposição; aplicador em lote confere o valor
   que espera antes de mudar. *Custo:* mais lento de construir, e o dado que o
   marketplace não expõe fica de fora.
6. **Três medidas de estoque, não uma.** Físico (na prateleira), efetivo (o que
   dá para vender) e estimado (o que haverá até uma data). *Custo:* mais a
   explicar na tela, mas cada relatório responde uma pergunta só.
7. **A conciliação mostra o que está errado, não um percentual.** Venda é conta a
   receber; o crédito do marketplace dá baixa. A tela lista só as pontas soltas.
   *Custo:* a ordem das operações importa.

### Como foi construído

Um desenvolvedor, em par com o Claude Code desde o primeiro commit. Eu decido
produto, escopo e ordem; a IA escreve a maior parte do código sob regras
guardadas no repositório: nada de commit ou deploy sem aprovação explícita,
medir antes de afirmar, número em comentário só com data e fonte, correção só
com teste que falha sem ela. Toda mudança passa antes pelo canal de teste.

O fluxo (agentes, regras, checklists) está em
[claude-code-solo-team](https://github.com/pedro-gingeira/claude-code-solo-team).

### Números

1.300 commits · 1.163 em coautoria com o Claude · 6.270 testes automatizados ·
104 migrations SQL · 2 marketplaces em produção · fundação para mais 3 · 1
desenvolvedor · desde julho de 2026.

### Telas

Ainda não publicadas. As imagens usarão apenas dados fictícios; ver
[docs/screenshots/TODO.md](docs/screenshots/TODO.md).
