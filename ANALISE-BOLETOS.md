# Análise — boletos próprios via Cora API e autonomia da administradora

> Avaliação de viabilidade: o condomínio emitir cobranças pela API do
> Banco Cora em vez de depender da administradora para isso — e até
> onde dá para ir sem ela.

**TL;DR**: tecnicamente viável e o encaixe com o nosso app é natural —
mas emitir boleto é só ~20% do que a administradora faz. O caminho
realista é **faseado**: cobrança própria primeiro, autogestão plena só
depois que o app calcular a taxa sozinho.

---

## 1. O que a API do Cora oferece

Endpoint de **emissão de boleto registrado** (o link no pedido era o
de *pagar* boleto — para cobrar moradores usamos `invoices`):

- `POST /invoices` — boleto registrado com valor, vencimento, pagador
  (nome/CPF/endereço do morador)
- **Juros até 1% a.m. + multa até 2% + desconto** configuráveis por boleto
- **Boleto híbrido com QR Pix** — o morador escaneia e paga na hora
  (exige chave Pix na conta)
- **Carnê** (`emissão de boleto parcelado`) — acordos de inadimplência
- **Webhook** de eventos — baixa automática quando o boleto compensa
- Régua de cobrança nativa (lembretes de vencimento)
- API de **pagamentos/transferências** — pagar fornecedores/impostos
  da mesma conta (grátis)

**Autenticação** (pesada, típica de banco): conta PJ Cora →
"Integração Direta" exige **certificado mTLS + chave privada** +
OAuth2 (`access_token`/`refresh_token`) + `Idempotency-Key` por
requisição. Funciona, mas o certificado vira um segredo operacional
para guardar/rotacionar.

## 2. Custos reais (tabela oficial Cora)

| Item | Tarifa |
|---|---|
| Conta PJ, Pix, TED, pagar contas | R$ 0 |
| Boleto emitido pelo **app/site** | grátis até **100 compensados/mês** (a partir do 101º: R$ 1,90) |
| **Boleto emitido via API** | **R$ 1,70 por boleto PAGO** — sem franquia grátis |
| Cancelamento de boleto via API | R$ 0,30 |

⚠️ **Detalhe que muda a conta**: a franquia de 100 boletos grátis é só
para emissão manual pelo app/site. **Via API, todo boleto pago custa
R$ 1,70.** Para 144 unidades com ~90% de adimplência:

```
~130 boletos pagos × R$ 1,70 ≈ R$ 220/mês (~R$ 2.600/ano)
```

Comparativo de mercado (APIs de cobrança para PJ): Asaas ~R$ 2-3/boleto,
Efi/Juno similar — Cora está barato e tem conta PJ grátis + Pix no
boleto, mas **nenhum é grátis em volume via API**.

## 3. O que a administradora faz — e o que sobra sem ela

| Função | Cobre com Cora/app? |
|---|---|
| Emitir boletos | ✅ Sim — API |
| Baixa/conciliação de pagamentos | ✅ Sim — webhook |
| Régua de cobrança / lembretes | ✅ Sim — nativo + nosso WhatsApp |
| Entregar boleto ao morador | ✅ Já temos os canais (e-mail/WhatsApp/`BOLETO` no bot) |
| Flag de inadimplência | ✅ Webhook → `em_atraso` automático |
| **Calcular a taxa (rateio)** | ❌ **Hoje sai do balancete da administradora** — ver §4 |
| Folha/RH dos funcionários (eSocial, FGTS, férias, 13º, rescisão) | ❌ Condomínio é empregador — precisa de contador |
| Contabilidade/obrigações do CNPJ (DIRF, declarações) | ❌ Contador externo |
| Cobrança judicial de inadimplentes | ❌ Advogado avulso |
| Gestão de contratos/seguros/assembleias | ❌ Responsabilidade do síndico |
| Risco legal/fiduciário | ❌ **Transfere para o síndico** |

## 4. O problema escondido: o balancete É a fonte do app

Nossa dependência mais crítica: **todo o dashboard nasce dos PDFs no
formato Condomínio21/Brancalion que a administradora gera**. Sem ela,
`extrair.py` fica sem matéria-prima — taxa, água por unidade,
inadimplência, receitas/despesas.

Para emitir a cobrança a gente precisa do **valor por unidade** —
que hoje é *resultado* do processo dela. Autogestão exige inverter
isso: o app vira o motor do rateio:

```
despesas do mês (fornecedores + pessoal + água/energia)
+ leituras dos hidrômetros por unidade
→ rateio (a fórmula já existe em extrair.py: taxa × água/rateio)
→ boleto Cora por unidade → webhook baixa → em_atraso automático
→ o app MESMO gera o balancete do mês (substitui o PDF)
```

É o projeto mais ambicioso possível para este sistema — transforma o
app de "visualizador do balancete" em "sistema financeiro do
condomínio". Viável, mas é onde mora o trabalho de verdade.

## 5. Arquitetura proposta (faseada)

**Fase 1 — Cobrança paralela** (administradora continua):
- Conta Cora PJ + Integração Direta (certificado)
- Módulo `cobrancas` no app: emitir boleto para 1 unidade / em massa,
  com valores informados ou importados
- Webhook Cora → baixa → `em_atraso` desmarca sozinho
- Entrega: "Enviar boleto" por WhatsApp/e-mail (canais prontos) +
  comando `BOLETO` no bot (sendMedia com o PDF)
- *Ganho imediato*: canal próprio de cobrança avulsa (acordos, taxas
  extras, multas) — e aprendemos a API com risco baixo

**Fase 2 — Motor de rateio** (o pivô):
- Cadastro de despesas mensais + leituras de hidrômetro no app
- O app calcula taxa+água por unidade (fórmula já extraída)
- Gera os 144 boletos + gera o **nosso próprio balancete** (dashboard
  passa a ser auto-alimentado — `extrair.py` vira opcional)
- *Aqui a administradora fica restrita a contabilidade/RH*

**Fase 3 — Autogestão plena** (decisão de governança, não técnica):
- Contador externo p/ folha/fiscal (~R$ 500-1.500/mês)
- Jurídico avulso p/ inadimplência
- Síndico executivo assume gestão — o app é a espinha dorsal

## 6. Economia estimada

| Cenário | Custo/mês (144 unidades) |
|---|---|
| Administradora completa (~R$ 30-50/unidade) | R$ 4.300–7.200 |
| Cora API + contador + jurídico avulso | ~R$ 800–1.800 |
| **Economia potencial** | **R$ 3–6k/mês** |

Contra: o síndico carrega responsabilidade legal, disponibilidade e
risco de erro operacional que hoje a administradora absorve.

## 7. Riscos e cuidados

- **Certificado mTLS** vira segredo operacional (guardar/rotacionar);
  perdê-lo ou vazá-lo = acesso à conta
- **Webhook de baixa** precisa ser robusto: pagamento parcial, Pix sem
  boleto, duplicidade — baixar errado flagueia inadimplência injusta
- **LGPD**: CPF/endereço dos moradores no payload do boleto — minimizar
  dados, guardar só o necessário
- **Rateio errado gera cobrança errada** — a fase 2 precisa de
  conferência humana nos primeiros meses
- **Governança**: sair da administradora exige assembleia/mandato —
  é decisão do condomínio, não só técnica

## 8. Veredicto

| Pergunta | Resposta |
|---|---|
| Dá para emitir boletos via Cora? | **Sim, tecnicamente maduro** (boleto registrado + Pix + webhook) |
| Custa caro? | Não — ~R$ 220/mês via API no nosso volume |
| Substitui a administradora? | **Só a parte de cobrança** — folha, contábil e jurídico seguem precisando de alguém |
| Vale fazer? | **Sim, faseado**: começar pela cobrança paralela (Fase 1) sem desligar ninguém; o sonho de autogestão depende do motor de rateio (Fase 2) |

**Próximo passo concreto**: abrir a conta Cora PJ no CNPJ do
condomínio + ativar a Integração Direta de sandbox — aí implemento o
módulo `cobrancas` (emitir/baixar/entregar via canais existentes) e
testamos com boletos reais de baixo valor antes de pensar em escala.
