# Dashboard do Balancete — Condomínio Elit's Park

Dashboards + app Flask alimentados por um banco SQLite populado a partir
dos balancetes em PDF (formato Condomínio21 / Brancalion). A UI usa um
design system próprio sobre **Tailwind CSS 3 + Preline**, compilado em
build (não é mais CSS escrito à mão).

## Arquivos

- `index.html` — dashboard do mês. Aceita `?mes=AAAA-MM` (padrão: mais recente)
- `historico.html` — histórico: evolução da água, receitas×despesas,
  composição das despesas, inadimplência e insights automáticos.
- `agua.html` — simulador de retorno da individualização da água
  (port client-side do app Replit `agua/`): premissas pré-preenchidas
  com Σ `meses[*].agua` do `dados.js`; conta SEMAE computada faixa a
  faixa pela cascata residencial (Res. ARES-PCJ 638/2025 + reajuste
  set/26), perfis em m³/mês (acima e abaixo da média), distribuição
  log-normal das unidades por faixa e impacto no custo global
  (medidor comum vira consumidor único → faixas altas; break-even
  ~16% de redução). **Docker-only por decisão do síndico**: excluída
  do Pages via `_config.yml` (Jekyll `exclude`) — fica no repo só
  para o COPY do Dockerfile; o link de nav (`#navAgua`) é oculto e
  só aparece com o cookie `cond_app=1`.
- `rateio.html` — alternativa à obra: rateio da fatura única por
  `fração_ideal × fator_moradores`, normalizado a 100% do valor do
  mês (seletor como no index). 3 faixas de taxa configuráveis, 4
  fatores de moradores (1/2/3/4+), grade 3×4 de ocupação editável,
  piso por unidade com redistribuição de resíduo, e comparativo vs.
  fração pura atual. Mesmo padrão Docker-only (`exclude` + `#navRateio`).
- `_config.yml` — Jekyll do GitHub Pages: `exclude` lista arquivos
  que ficam no repo mas NÃO são publicados (hoje: `agua.html`).
  As demais páginas são 100% estáticas (Pages/`file://`) e consomem o CSS
  compilado + `dados.js` — sem Jinja nem toolchain no runtime. Páginas
  novas precisam entrar na tupla `STATIC` do app.py e nas duas linhas
  `COPY` do Dockerfile; se forem Docker-only, entram também no
  `exclude` do `_config.yml` e o link ganha `style="display:none"`
  revelado pelo cookie `cond_app=1`.
- `templates/` — templates Jinja das telas Flask (`base.html` + nav
  `_nav.html` + login/ocorrencia/perfil/propostas/trocar/erro403/admin).
  Todo HTML de rota vive aqui — `app.py` só tem lógica/rotas e chama
  `render_template`. NUNCA volte a embutir HTML em strings Python: a
  classe de bugs `\n`/`\d` double-escape (que já quebrou o admin duas
  vezes) só existe em strings `"""` — em Jinja o JS é literal.
- `src/input.css` — fonte do design system: tokens Tailwind + classes
  de componente `ep-*` via `@apply` (ep-card, ep-btn, ep-input,
  ep-navlink, ep-apt do desenho predial, ep-hero, ep-seg, ep-barfill,
  tooltip, etc.). Edite AQUI, não no CSS compilado.
- `tailwind.config.js` — content scan em `templates/*.html` +
  `*.html` raiz + `static/js/*.js`; paleta `ink`/`brand`, fontes
  Inter/Space Grotesk, plugin `preline`.
- `static/css/theme.css` — CSS compilado e minificado, **commitado**
  (o Pages consome direto; não tem build no CI). Rota `/theme.css` no
  Flask serve este arquivo por compatibilidade.
- `static/vendor/preline.js` — runtime JS do Preline vendorado (tabs,
  overlays — usado via atributos `data-hs-*` nas templates).
- `static/js/app.js` — helpers compartilhados (`$`, `esc`, `toast`).
- `package.json` / `package-lock.json` — toolchain de build: `tailwindcss@3`,
  `preline`. `node_modules/` é gitignored.
- `dados.js` — gerado pelo `extrair.py` (`window.DADOS = {unidades, meses: {...}}`)
- `dados.js` — gerado pelo `extrair.py` (`window.DADOS = {unidades, meses: {...}}`)
- `extrair.py` — parseia o PDF, grava o mês no banco, arquiva em `pdfs/`,
  regenera `dados.js`
- `balancetes.db` — SQLite; tabela `meses` (chave `ano_mes` + JSON completo).
  Cache local/CI — não é versionado (regenerável com `extrair.py pdfs`)
- `pdfs/` — balancetes originais (`AAAA-MM.pdf`)
- `senha.js` — portão de senha VISUAL para o modo estático/Pages
  (senha `elitspark2026`, hash SHA-256 em `EXPECTED`; no modo Docker o
  cookie `cond_app` pula o portão — a sessão do app é a auth real).
- `app.py` — servidor Flask (Docker): login com 2 níveis — admin usa
  `ADMIN_PASSWORD` (acesso total, `/admin` + `POST /upload`); morador
  usa bloco+apto+código OU senha própria da unidade (sha256 em
  `unidades.codigo`; `session['unidade']` vinculada → voto usa a
  unidade da sessão, `/perfil` direto, selects pré-preenchidos).
  Código emitido é temporário (`senha_temp=1`): primeiro acesso cai
  no gate `before_request` → `/trocar-senha` até definir senha ≥6
  (aí `senha_temp=0` e o código velho morre). `MORADOR_PASSWORD` é
  opcional — aba "Administrador" aceita essa senha como acesso
  genérico sem unidade (transição). `SECRET_KEY` em `DATA_DIR/.secret_key`.
  `POST /admin/codigos/gerar` emite códigos para todas as unidades sem
  código e devolve a lista uma única vez (para distribuição).
  E-mail: `unidades.email` + envio via SMTP (env `SMTP_HOST/PORT/
  USER/PASS/FROM`, `PUBLIC_URL`) — `POST /admin/unidade/<id>/email`
  cadastra contato (`email` e/ou `telefone`; campo ausente não muda,
  vazio limpa), `/…/email/enviar` envia código temporário (também
  serve como reset: regenera `senha_temp=1`), `POST /admin/codigos/email`
  envia em massa só para unidades com e-mail e `senha_temp=1`. Sem
  SMTP configurado, as rotas retornam 400 explicativo — vale o
  "Gerar código" manual.
  Telefone: `unidades.telefone` guarda dígitos `55+DDD+número`
  (`norm_fone`/`fmt_fone` no app.py); morador edita o próprio contato
  em `/perfil` (`POST /perfil/contato` — própria unidade ou admin).
  Contatos em massa: `POST /admin/unidades/contatos` recebe CSV
  (multipart `arquivo`, form `csv` ou JSON) no formato
  `unidade,email,telefone` — detecta `;` (Excel BR), pula cabeçalho
  (1ª célula fora do padrão de unidade), célula vazia NÃO altera o
  campo, unidade inválida/e-mail sem @/telefone não normalizável viram
  erro por linha no resumo. UI: "Importar CSV de contatos" no topo do
  mapa do `/admin`.
  WhatsApp: `POST /admin/unidade/<id>/whatsapp/enviar` envia código
  temporário via Evolution API self-hosted (env `EVO_URL/KEY/INSTANCE`,
  endpoint `/message/sendText/{instance}` — body `{number, text}`;
  o formato `{textMessage:{text}}` da doc nova é REJEITADO pela
  v2.3.8 com "requires property text"). A licença da Evolution API
  (Apache 2.0 + condições) exige aviso visível a admins de que ela é
  usada — o painel da unidade mostra essa nota quando `evo=true` no
  `/api/resumo`. Sem Evolution configurada, a rota retorna 400
  explicativo e o botão fica desabilitado.
  Entrada (bidirecional): `POST /webhook/whatsapp` recebe
  `MESSAGES_UPSERT` da Evolution (configurado via `POST
  {EVO}/webhook/set/{instance}` com `url=http://site:8000/…` e
  `headers.apikey=EVO_KEY` — o endpoint valida esse header ou
  `?key=`). Telefone do remetente → unidade via `unidades.telefone`
  (JID `@lid` resolve por `senderPn`). O bot é **gated por sessão**
  (tabela `wa_sessoes`: jid → etapa + timestamp, expira por
  `sessao_minutos` de inatividade): fora da sessão toda mensagem é
  ignorada em silêncio.
  **Comportamento do bot = `whatsapp.json`** (carregado por `wa_cfg()`,
  recarga automática por mtime): `trigger` (abre sessão), `menu`
  (boas_vindas, título, `opcoes` com key/label/action),
  `comandos` (nome → action + aliases), `respostas_automaticas`
  (texto exato minúsculas → resposta) e `textos` (mensagens com
  placeholders `{menu}` `{trigger}` `{nome}` `{unidade}` `{titulo}`
  `{voto_label}` `{favor}` `{contra}` `{lista}` — `_wa_fmt`).
  Resolução na sessão: tecla do menu > comando/alias > resposta
  automática (`_wa_resolve`). Ações executáveis (fixas no código,
  `_wa_dispatch`): `ocorrencia` (com texto registra na hora; sem
  texto entra na etapa `aguarda_ocorrencia` e o próximo envio vira
  o relato), `votacoes`, `votar` (mesmas regras do site: unidade
  válida, não em atraso, proposta aberta, upsert), `menu`, `sair`.
  Qualquer outra `action` é tratada como chave de `textos` —
  resposta estática (comandos novos de texto puro nascem só de
  config: `"action": "texto", "text": "..."`). Respostas por
  `_wa_reply` (best-effort, nunca derruba o webhook). Ignora
  fromMe/grupos/broadcast/não-texto.
  Livro de ocorrências: `/ocorrencia` (todos registram) → tabela
  `ocorrencias` → listadas no `/admin`; admin alterna `resolvida` via
  `POST /admin/ocorrencia/<id>/resolver`.
  Votações: admin publica em `/admin` (`POST /admin/proposta`,
  `POST /admin/proposta/<id>/alternar` abre/encerra) → tabela `propostas`;
  moradores votam em `/propostas` → tabela `votos`, 1 voto por unidade
  (UNIQUE proposta+unidade, votar de novo muda o voto; votos em
  propostas encerradas são rejeitados).
  Unidades: tabela `unidades` semeia as 144 (blocos A1-A3, B1-B3 ×
  andares 1-6 × aptos 1-4 → `BLOCO-ANDAR+NUM`, ex.: A3-11). Desenho
  predial no `/admin`: clique abre painel da unidade com checkboxes —
  `em_atraso` (sem voto, 403 + aviso em `/propostas`), `mud_in`,
  `mud_out`, `idoso75` (`POST /admin/unidade/<id>/flag` com
  `flag=a|mi|mo|i`). Badge âmbar na célula = nº de ocorrências abertas
  (derivado de `ocorrencias.unidade`, resolvida=0). `/api/resumo`
  devolve `mapa` só com unidades flaggeadas. Ocorrência e voto usam
  selects bloco+apto — unidade sempre válida (`APTOS`/`BLOCOS` no
  app.py); "área comum" grava unidade NULL.
  Perfil/advertências: tabela `advertencias` (unidade+texto) — visíveis
  SÓ em `/perfil`, acessado com unidade+código de 4 dígitos que o admin
  gera no painel (`POST /admin/unidade/<id>/codigo` — retorna uma vez,
  banco guarda sha256; gerar novo invalida). `session['unidade']`
  vincula a sessão ao perfil. Badge vermelho `!` no mapa = unidade
  advertida. Rotas: `POST /perfil/acesso`, `GET /perfil/sair`,
  `POST /admin/unidade/<id>/advertencia`,
  `POST /admin/advertencia/<id>/remover`.
  O banco usa WAL + `busy_timeout` (concorrência entre workers
  gunicorn); `odb()` garante o schema só na 1ª chamada do processo —
  não escrever em paths de leitura, senão "database is locked".
- `Dockerfile` / `entrypoint.sh` / `docker-compose.yml` — build
  multi-stage: estágio `node:20-alpine` roda `npm ci` + compila
  `theme.css` + vendora `preline.js`; imagem final é só
  python+poppler+gunicorn (zero Node em produção); volume `/data`;
  PDFs de `pdfs/` semeiam o banco. `.dockerignore` exclui
  `node_modules/` e `data/`. WhatsApp: `docker compose --profile
  whatsapp up -d` sobe Evolution API (`evolution`, porta 8081) +
  `evopg` (sessões) + `evoredis`; chaves em `.env` (gitignored):
  `EVO_KEY` (apikey + login do `/manager`), `EVO_DB_PASS`.
- `Caddyfile` + serviço `caddy` (profile `web`) — proxy reverso na
  frente do site. `DOMAIN` no `.env`: vazio/`:80` = HTTP local;
  `dominio.com` = HTTPS automático via Let's Encrypt (certificados no
  volume `caddy_data`). O site fica bind `127.0.0.1:8080` — em
  produção o público sai só pelo Caddy. Portas parametrizáveis por
  `HTTP_PORT`/`HTTPS_PORT` (defaults 80/443 — em dev com :80 ocupada,
  ex.: `HTTP_PORT=8088`). Ajustar `PUBLIC_URL` para `https://$DOMAIN`.
  Produção: `docker compose --profile whatsapp --profile web up -d`.
- `data/` — artefatos de runtime do container (gitignored).
- `.github/workflows/atualizar.yml` — CI: push em `pdfs/` → extrai → commita
- `AGENTS.md` — este arquivo

## Build do frontend

O `theme.css` é artefato commitado. Recompile SEMPRE que mexer em
`src/input.css`, `tailwind.config.js` ou adicionar classes novas em
templates/HTMLs (o scanner pega classes em atributos e em strings JS):

```bash
npm ci                                        # 1ª vez (ou npm install)
npx tailwindcss -i src/input.css -o static/css/theme.css --minify
docker compose up -d --build                  # rebuilda a imagem
```

O estágio Node do Dockerfile repete exatamente esse passo — então
`docker compose build` basta para produção; o comando acima serve para
iterar local sem rebuildar a imagem.

## Deploy automatizado

Guia completo ponta a ponta: **`DEPLOY.md`** (Oracle Always Free,
firewall dupla camada, DNS, Evolution, secrets do GitHub, validação,
backup).

`.github/workflows/deploy.yml`: push na `main` → SSH na VM (secrets
`DEPLOY_HOST`/`DEPLOY_USER`/`DEPLOY_SSH_KEY`/`DEPLOY_DIR`) →
`git pull && docker compose --profile whatsapp up -d --build`.
Mudanças só em `pdfs/`/`dados.js`/docs NÃO re-deployam (paths-ignore).

Setup da VM (Oracle Always Free — Ampere A1 ARM64, Ubuntu):

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER && newgrp docker
git clone https://github.com/cmatosbc/balancete-condominio ~/condominio
cd ~/condominio && cp .env.example .env 2>/dev/null; nano .env   # segredos
# opcional: copiar data/balancetes.db para preservar senhas/contatos/votos
docker compose --profile whatsapp --profile web up -d --build
```

Liberação de rede na Oracle (Security List da VCN + firewall da VM):
80/443 — o Caddy (serviço do compose, `Caddyfile` no repo) serve o
site com HTTPS automático; defina `DOMAIN` e `PUBLIC_URL` no `.env`.
O DNS (A record → IP da VM) se configura no registrador — único passo
fora do repo. A porta 8081 da Evolution fica bind em 127.0.0.1 —
manager só via SSH tunnel (`ssh -L 8081:localhost:8081 user@vm`).
WhatsApp webhook é interno (`http://site:8000/…`), não precisa de
exposição.

Atenção ARM64: todas as imagens usadas são multi-arch
(evolution-api, postgres, redis, python, node) — compose roda
sem alteração.

## Atualização mensal

Local:
```bash
cd ~/condominio
python3 extrair.py ~/Downloads/<novo_balancete>.pdf   # ou um diretório
```

GitHub: suba o PDF para `pdfs/` (web ou git) — o workflow extrai,
commita `dados.js`/`balancetes.db` e o Pages republica
(https://cmatosbc.github.io/balancete-condominio/).

- Reimportar o mesmo mês sobrescreve o registro (idempotente).
- `python3 extrair.py --listar` mostra os meses no banco.
- Depois é só recarregar as páginas (funcionam via `file://` ou servidor).

## Verificação

```bash
node --check dados.js
python3 -m py_compile app.py
python3 -m http.server 8765   # pré-visualização local
```

Para checar JS de páginas servidas: baixe a página com cookie de sessão,
extraia os `<script>` inline e rode `node --check` — valide o HTML
**servido**, não o fonte do template. NÃO passe por `html.unescape`:
entidades `&#39;` dentro de `<script>` são literais corretos (o browser
não decodifica entidades ali) — unescape corrompe o check.

O `extrair.py` imprime `⚠` para cada campo não encontrado — nesse caso
o layout do PDF provavelmente mudou e o parser precisa de ajuste.

## Notas do parser (`extrair.py`)

- Usa `pdftotext -tsv` (palavras com coordenadas X/Y) e reconstrói as
  duas colunas; o layout é estável entre os meses.
- Grupos de despesa desconhecidos são detectados automaticamente
  (cabeçalho em caixa alta) e ganham cor própria.
- `UNIDADES = 144` é constante no topo do script — não consta no PDF.
- Rateio é por fração ideal: `água da unidade = taxa × (água ÷ rateio)`.
