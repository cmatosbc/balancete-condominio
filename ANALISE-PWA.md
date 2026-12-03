# Análise — PWA (Progressive Web App)

> Avaliação de transformar o app em PWA: instalável na tela inicial,
> dashboards offline e notificações push nativas.

**TL;DR**: ganho de UX mais barato que resta. Faseado — (a) instalável
+ offline dos dashboards (meio dia), (b) web push nos eventos que já
notificamos (~1 dia). iOS é o elo fraco, mas não bloqueia.

---

## 1. O que um PWA exige vs. o que já temos

| Requisito | Status |
|---|---|
| HTTPS | ✅ Caddy (prod) — obrigatório; `localhost` isento em dev |
| `manifest.json` + ícones (192/512/maskable) | ⬜ gerar do logo Elit's Park |
| Service Worker | ⬜ cache de estáticos é trivial |
| Instalável | Chrome moderno não exige mais SW p/ instalar — mas SW habilita offline + push |

## 2. O que entrega, por ordem de valor

**a) "Vira um app"** — ícone na tela inicial, tela cheia, splash.
Moradores (e os `idoso75`) acham um ícone "Elit's Park" mais fácil que
uma URL. ~30 min de trabalho + ícones.

**b) Offline dos dashboards** — `index.html`/`historico.html` são 100%
estáticos + `dados.js`: um SW que cacheia páginas + `dados.js` +
`theme.css` dá consulta offline completa (balancete no elevador/garagem).
Telas dinâmicas (admin/login/votação) → mensagem "sem conexão".

**c) Web Push** 🔔 — notificações nativas sem WhatsApp: encomenda,
aviso, advertência, votação direto no celular. Android/Desktop
completo; **iOS ≥16.4 só se o PWA estiver instalado**. Custo: tabela
`push_subscriptions` + `pywebpush` + chaves VAPID + disparo nos
pontos que já notificam. Canal complementar ao WhatsApp (cobre morador
sem telefone cadastrado).

## 3. Ressalvas

- **iOS**: instalação manual (Compartilhar → Adicionar à Tela de
  Início — sem prompt automático); push só p/ PWA instalado
- **Push depende de opt-in** do morador (~30-50% de aceite típico);
  WhatsApp segue o canal "sempre entrega"
- **Lojas** (TWA/PWABuilder): possível, mas distribuir um link é mais
  simples para 144 unidades

## 4. Estimativa e proposta

| Fase | Escopo | Esforço |
|---|---|---|
| a | manifest + ícones + SW cache (estáticos/dados.js) | ~½ dia, risco zero |
| b | Web Push (subscriptions + pywebpush + disparo nos eventos) | ~1 dia |

**Decisão registrada**: avaliado e aprovado em conceito — implementação
adiada (usuário optou por só registrar a análise). Quando for feita:
`(a)` primeiro — independe de `(b)`, que se apoia nela.
