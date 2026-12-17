<p align="center"><img src="docs/pulsefy-logo.svg" alt="Pulsefy" height="48"></p>

# Pulsefy Checkout — case study

> **Português abaixo · English below**
>
> Este repositório é uma **vitrine** do checkout Pulsefy. O código-fonte completo fica privado, porque o Pulsefy é construído sobre o [Getfy](https://github.com/getfy-opensource/getfy), um checkout open source cuja licença não permite redistribuir versões com outra marca. Aqui estão a arquitetura, o que foi construído em cima da base e capturas de tela com **dados de demonstração**. Acesso ao código para avaliação técnica: sob pedido.

![Painel Pulsefy (dados de demonstração)](docs/screenshots/dashboard-desktop.png)

## Português

### O que é

Checkout e painel de vendas para infoprodutos de ticket baixo, multi-loja (tenant), com área de membros, order bumps, upsell/downsell, vários gateways de pagamento e rastreamento de conversão (Meta Pixel + Conversions API). Rodou em produção numa VPS própria em Docker, entre outubro e dezembro de 2026.

### Meu papel

Dono do produto e da arquitetura. Escolhi a base open source, defini o que construir, desenhei os fluxos e revisei cada entrega. A implementação foi feita com agentes de IA de código (Codex/GPT, Claude Code) sob minha direção, com revisão por pull request, testes e auditoria por um segundo modelo antes de ir para produção. Também cuidei do deploy na VPS (Docker, Traefik), backups e operação.

### O que foi construído sobre a base Getfy

Todas as entregas abaixo estão no histórico privado (86 commits, 30/10 a 07/12/2026):

- **Modelos de checkout por loja com herança**: layout, cores, banner (desktop e celular), logo, depoimentos e selos de confiança definidos por loja; cada produto herda o padrão ou sobrescreve/oculta cada grupo.
- **Editor com prévia ao vivo**: usa o produto real e os order bumps vinculados para simular o total, sem criar pedido; funciona no celular.
- **Gateways novos e financeiro multi-gateway**: integração AmploPay (pagamento, taxas, webhooks de transferência), alertas MED da PushinPay verificados e repassados, repasses (payouts) por vários gateways, e snapshot da taxa do gateway enviado nos webhooks de venda.
- **Funil visual**: mapa de funil do produto e canvas interativo (Vue Flow) com upsell/downsell, rascunhos de oferta, filtros por data e rastreamento de interação com cada oferta.
- **Rastreamento de conversão**: painel de pixel de conversão por produto, Meta Conversions API, rastreamento de visita ao checkout com proteção contra corrida no celular, consentimento de medição sem bloquear a compra.
- **Performance no celular**: otimização de imagens do checkout para aparelhos lentos e rota estática separada no proxy para não cair em limite de requisições (429).
- **API de operador para agentes de IA**: API JSON autenticada e com limite de taxa, usada por um servidor MCP para que agentes operem produtos, ofertas e vendas.
- **Identidade Pulsefy 2.0**: redesenho do painel, 5 temas de aparência, sistema de mascote com progresso por vendas, PWA e notificações push.
- **E-mail transacional e de marketing**: entrega com marca externa por loja, recuperação de carrinho e campanhas.

### Arquitetura

```mermaid
flowchart LR
  subgraph Clientes
    B["Comprador no celular"]
    P["Produtor no painel"]
    A["Agente de IA via MCP"]
  end
  B -->|"checkout Vue + Inertia"| T["Traefik"]
  P --> T
  A -->|"API de operador JSON"| T
  T -->|"/build /brand /storage"| S[("Arquivos estáticos")]
  T --> L["Laravel 12 (app)"]
  L --> M[("MySQL 8")]
  L --> R[("Redis 7")]
  R --> Q["Worker de filas"]
  L -->|"driver por gateway"| G["Stripe, Mercado Pago, Efí Pix, Asaas, Pagar.me, PayPal, PushinPay, AmploPay"]
  G -->|"webhooks"| L
  Q -->|"Conversions API"| F["Meta"]
  Q -->|"e-mail e webhooks de venda"| E["Resend e integrações"]
```

- Cada gateway implementa um contrato comum (`GatewayDriver`) e é registrado num `GatewayRegistry`, então um gateway novo não mexe no fluxo de checkout.
- Webhooks de pagamento entram numa fila e são processados por um job, com reconciliação e liberação de acesso.

### Stack

| Camada | Tecnologias |
|---|---|
| Back-end | PHP 8.2, Laravel 12, filas com Redis, PHPUnit |
| Front-end | Vue 3, Inertia.js, Pinia, Tailwind CSS 4, Vite 7, Radix Vue, Vue Flow, ApexCharts, CodeMirror |
| Pagamentos | Stripe, Mercado Pago, Efí (Pix e Pix recorrente), Asaas, Pagar.me, PayPal, PushinPay, AmploPay |
| Medição | Meta Pixel, Meta Conversions API, GeoIP |
| Infra | Docker Compose, MySQL 8, Redis 7, Traefik / Caddy, VPS Linux, PWA + Web Push |
| Desenvolvimento | Git/GitHub com pull requests, agentes de IA (Codex, Claude Code), MCP |

Tamanho do código privado: cerca de 540 arquivos PHP em `app/`, 270 componentes Vue e 180 arquivos de teste.

### Telas (dados de demonstração)

| Visão geral | Temas | Celular |
|---|---|---|
| ![](docs/screenshots/dashboard-desktop.png) | ![](docs/screenshots/appearance-desktop.png) | ![](docs/screenshots/dashboard-mobile.png) |

---

## English

### What it is

A checkout and sales dashboard for low-ticket digital products: multi-tenant, with a members area, order bumps, upsell/downsell, multiple payment gateways and conversion tracking (Meta Pixel + Conversions API). It ran in production on a self-hosted Docker VPS from October to December 2026.

The full source is private because Pulsefy is built on [Getfy](https://github.com/getfy-opensource/getfy), an open-source checkout whose license does not allow redistributing rebranded versions. Source access for technical review is available on request.

### My role

Product owner and architect. I chose the open-source base, decided what to build, designed the flows and reviewed every change. Implementation was done with AI coding agents (Codex/GPT, Claude Code) under my direction, with pull-request review, tests and a second-model audit before production. I also handled the VPS deployment (Docker, Traefik), backups and operations.

### What I built on top of Getfy

- Per-store checkout templates with per-product inheritance and overrides, plus a live, mobile-friendly builder preview using the real product and order bumps.
- New gateways and multi-gateway finance: AmploPay (payments, fees, transfer webhooks), verified PushinPay dispute (MED) alerts, multi-gateway payouts, and gateway fee snapshots in sale webhooks.
- Visual funnel: product funnel map and an interactive Vue Flow canvas for upsell/downsell offers with offer-level interaction tracking.
- Conversion tracking: per-product conversion pixel panel, Meta Conversions API, race-safe checkout visit tracking on mobile.
- Mobile performance: image optimization for slow devices and a separate static route at the proxy to avoid rate-limit (429) failures.
- Operator JSON API (authenticated, rate-limited) consumed by an MCP server so AI agents can operate products, offers and sales.
- Pulsefy 2.0 visual identity: dashboard redesign, five appearance themes, sales-progress mascot, PWA and push notifications.

Stack: PHP 8.2 · Laravel 12 · Vue 3 · Inertia.js · Tailwind CSS 4 · Vite · MySQL 8 · Redis · Docker · Traefik · Stripe · Mercado Pago · Efí Pix · Meta Conversions API.

---

Base project: [Getfy](https://github.com/getfy-opensource/getfy) (Getfy Community License). Screenshots use a demo account; no real customer data is shown.
