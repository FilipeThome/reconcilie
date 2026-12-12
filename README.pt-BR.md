# Reconcile

[English](README.md)

O Reconcile confronta pedidos, pagamentos, liquidações, repasses e documentos fiscais de marketplace para Mercado Livre, Shopee, Amazon e Mercado Pago.

**Autor:** Filipe de Brito Thomé

Este repositório reúne todo o projeto:

| Diretório | Stack | Papel |
| --- | --- | --- |
| `frontend` | React e Vite | Interface operacional |
| `backend` | Kotlin e Spring Boot | API, ledger e ingestão dos marketplaces |

## Idiomas

A interface está disponível em português do Brasil (`pt-BR`, o padrão) e inglês dos Estados Unidos (`en-US`). Use o seletor **PT-BR / US-ENG** no cabeçalho. A escolha fica no navegador, na chave `reconcile.locale`. Datas e valores em BRL seguem o idioma ativo.

As mensagens de erro da API seguem o cabeçalho `Accept-Language`: `pt-BR` por padrão e `en-US` quando a interface está em inglês.

## Backend

```bat
cd backend
copy .env.example .env
docker compose up --build
```

A API sobe em `http://127.0.0.1:8080`. Defina um `JWT_SECRET` com pelo menos 64 caracteres aleatórios e um `DATABASE_PASSWORD` próprio. O Compose recusa subir sem os dois.

Piloto local: `SEED_DEMO=true` e `SEED_LEDGER=true` carregam contas e pedidos de maio/2026. `SEED_LEDGER=false` esvazia o ledger para testar OAuth real; para voltar ao seed, recrie o volume (`docker compose down -v`). Em deploy público, use `SEED_DEMO=false` e preencha `TRUSTED_PROXIES` com o IP do reverse proxy. Sem isso, o limitador de login usa só o IP TCP e ignora `X-Real-IP` / `X-Forwarded-For`.

Login piloto: `ana.dantas@lojaexemplo.com.br` / `senha123` (admin).

```bat
cd backend
gradlew.bat test
```

## Integrações de marketplace

Preencha os segredos em `backend/.env` (modelo em `.env.example`), suba o backend e conecte cada conta em **Integrações**. As URLs oficiais já vêm preenchidas.

| Marketplace | Segredos | Redirect URI (OAuth) | Aviso de venda (webhook) |
| --- | --- | --- | --- |
| Mercado Livre | `MERCADO_LIVRE_CLIENT_ID`, `MERCADO_LIVRE_CLIENT_SECRET`, `MERCADO_LIVRE_WEBHOOK_SECRET` | `/api/v1/integrations/oauth/ml/callback` | `/api/v1/integrations/webhooks/ml/<MERCADO_LIVRE_WEBHOOK_SECRET>`, tópico `orders_v2` |
| Shopee | `SHOPEE_PARTNER_ID`, `SHOPEE_PARTNER_KEY`, `SHOPEE_PUSH_URL` | `/api/v1/integrations/oauth/shopee/callback` | `/api/v1/integrations/webhooks/shopee`, push `order_status_push` (código 3) |
| OLX | `OLX_CLIENT_ID`, `OLX_CLIENT_SECRET`, `OLX_WEBHOOK_URL` | `/api/v1/integrations/oauth/olx/callback` | `/api/v1/integrations/webhooks/olx`, registrado sozinho ao conectar |

Os caminhos acima são relativos ao endereço público HTTPS do backend. Cadastre a redirect URI e a URL de webhook no console de cada marketplace. `SHOPEE_PUSH_URL` precisa ser idêntica à URL cadastrada na Shopee, porque ela entra na assinatura de cada push. As credenciais da OLX são emitidas pelo suporte ao integrador e exigem plano profissional.

### Venda em um marketplace, estoque em todos

Quando chega um aviso de venda, o backend registra a venda e baixa a mesma quantidade do mesmo produto nos outros marketplaces conectados. Um pedido cancelado devolve a quantidade. As vendas e o resultado em cada marketplace aparecem em **Integrações → Vendas e estoque**, onde também dá para registrar uma venda manual (balcão, WhatsApp).

- **Mesmo produto = mesmo SKU.** Use o mesmo SKU no Mercado Livre (`SELLER_SKU`), na Shopee (SKU do item ou da variação) e na OLX (o id do anúncio).
- A baixa é relativa (estoque atual menos a quantidade vendida) e nunca fica abaixo de zero.
- Pedidos criados antes de a conta ser conectada, e o backfill, não mexem em estoque.
- OLX não tem quantidade nem API de pedidos. O anúncio vendido na OLX baixa uma unidade nos outros. No sentido contrário, o anúncio só entra em jogo quando o SKU zera em todos os marketplaces com estoque: aí ele é removido se `OLX_DELETE_SOLD_ADS=true`, ou a tela pede a remoção manual.
- O Mercado Livre não assina notificações. Gere um `MERCADO_LIVRE_WEBHOOK_SECRET` aleatório; sem ele os avisos de venda do Mercado Livre são recusados.
- Estoque Full do Mercado Livre e produtos com vários depósitos não são alterados; a falha aparece na venda.
- A fila de estoque roda dentro de um único processo do backend. Não suba duas réplicas.

## Frontend

```bat
cd frontend
npm install
npm run dev
```

A UI sobe em `http://localhost:5173` e encaminha `/api` para o backend em `http://localhost:8080`. Com o seed piloto, o recorte padrão é **maio/2026**.

Com o backend no ar:

```bat
cd frontend
docker compose up --build
```

Acesse `http://127.0.0.1:8081`. Variáveis públicas de build ficam em `.env.example`. Não coloque segredos em `VITE_*` — elas entram no bundle.

```bat
cd frontend
npm test
```

## Copyright

Copyright (c) 2026 Filipe de Brito Thomé. Todos os direitos reservados.
