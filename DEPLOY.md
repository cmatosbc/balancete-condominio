# Deploy na Oracle Cloud (Always Free) — guia completo

Sobe o stack inteiro (site + WhatsApp + Caddy/HTTPS) numa VM ARM grátis
da Oracle, com deploy automático a cada `git push` na `main`.

**Tempo estimado**: ~45 min na primeira vez.
**Custo**: R$ 0 (Always Free) + domínio (opcional — DuckDNS é grátis).

---

## 0. Pré-requisitos

- Conta Oracle Cloud (pede cartão para verificação — **não cobra** no
  Always Free, e a conta não faz upgrade automático)
- **Domínio** apontando para a VM (próprio ou grátis em
  [duckdns.org](https://www.duckdns.org)) — necessário para HTTPS
- Um **número/chip dedicado** para o WhatsApp do condomínio
- O banco local `data/balancetes.db` se quiser preservar
  senhas/contatos/votos já cadastrados

---

## 1. Criar a VM

Console Oracle → **Compute → Instances → Create Instance**:

| Campo | Valor |
|---|---|
| Name | `condominio` |
| Image | **Ubuntu 24.04 (aarch64)** |
| Shape | `VM.Standard.A1.Flex` — **2 OCPU / 8 GB** (free até 4 OCPU/24 GB — pode alocar mais) |
| Networking | VCN padrão + **assign public IPv4** |
| SSH keys | suba sua chave pública OU baixe a privada que ele gera |

> ⚠️ **"Out of capacity for shape VM.Standard.A1.Flex"**: erro comum do
> free tier. Tente outro **Availability Domain**, reduza para
> 1 OCPU/6 GB, ou aguarde/troque de região na conta.
> ❗ A VM AMD gratuita (`E2.1.Micro`, 1 GB) **não** comporta o stack —
> use sempre a Ampere ARM.

Anote o **IP público** da instância.

## 2. Liberar portas (DUAS camadas — as duas são necessárias)

**a) Security List** (Oracle → Networking → sua VCN → Subnet → Security
List → Add Ingress Rules):

| Source | Protocol | Port |
|---|---|---|
| `0.0.0.0/0` | TCP | **80** |
| `0.0.0.0/0` | TCP | **443** |

**b) iptables da VM** (a imagem Ubuntu da Oracle trava tudo por
padrão). SSH na VM e rode:

```bash
sudo iptables -I INPUT 6 -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -p tcp --dport 443 -j ACCEPT
sudo apt install -y iptables-persistent   # salva no boot
sudo netfilter-persistent save
```

> A porta **8081** (Evolution) fica bind `127.0.0.1` — nunca abra.
> Acesso ao manager só por túnel SSH (passo 6).

## 3. Provisionar a VM

```bash
ssh ubuntu@<IP-DA-VM>

sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER && newgrp docker   # docker sem sudo

git clone https://github.com/cmatosbc/balancete-condominio ~/condominio
cd ~/condominio && cp .env.example .env && nano .env
```

**Conteúdo do `.env` da VM** (atenção: **sem** `HTTP_PORT`/`HTTPS_PORT`
— em produção o Caddy precisa das 80/443 reais):

```ini
ADMIN_PASSWORD=<senha-forte>
SECRET_KEY=<openssl rand -hex 32>          # ou deixe vazio (gera 1x)
DOMAIN=condominio.seudominio.com
PUBLIC_URL=https://condominio.seudominio.com
# e-mail (opcional — sem SMTP, envio por e-mail fica desabilitado)
SMTP_HOST=... SMTP_PORT=587 SMTP_USER=... SMTP_PASS=... SMTP_FROM=...
# WhatsApp
EVO_KEY=<openssl rand -hex 16>
EVO_DB_PASS=<openssl rand -hex 16>
EVO_INSTANCE=condominio
EVO_URL=http://evolution:8080
```

**Migrar o banco local** (preserva senhas/contatos/votos/ocorrências —
opcional; os balancetes são re-semeados dos PDFs sozinhos):

```bash
# no seu PC:
rsync -avz ~/condominio/data/ ubuntu@<IP-DA-VM>:~/condominio/data/
```

**Subir**:

```bash
cd ~/condominio
docker compose --profile whatsapp --profile web up -d --build
docker compose ps        # 5 containers: caddy, site, evolution, evopg, evoredis
```

## 4. DNS

No registrador (registro.br, Cloudflare, DuckDNS…): registro **A**
`condominio.seudominio.com → <IP-DA-VM>`.

Quando propagar (`dig +short condominio.seudominio.com`), acesse
`http://dominio` → o Caddy emite o certificado na hora e redireciona
para HTTPS. Acompanhe: `docker logs -f condominio-caddy-1`.

> Sem domínio: DuckDNS cria `condominio.duckdns.org` em 2 min — mesmo
> mecanismo. Sem DNS nenhum, use `PUBLIC_URL=http://<IP>:8080` e libere
> a 8080 no passo 2 (sem HTTPS — **não recomendado** para produção).

## 5. GitHub Actions (deploy automático)

Repo → **Settings → Secrets and variables → Actions → New repository
secret**:

| Secret | Valor |
|---|---|
| `DEPLOY_HOST` | IP público da VM |
| `DEPLOY_USER` | `ubuntu` |
| `DEPLOY_SSH_KEY` | chave **privada** (gerar um par novo: `ssh-keygen -t ed25519 -f deploy_key`; a **pública** entra no `~/.ssh/authorized_keys` da VM) |
| `DEPLOY_DIR` | `/home/ubuntu/condominio` |

Pronto — todo `git push` na `main` rebuilda o stack na VM
(o workflow ignora push que só mexe em `pdfs/`/`dados.js`/docs).

## 6. WhatsApp (Evolution API)

A sessão é por instalação — na VM pareia de novo (não precisa migrar
nada do local).

```bash
# na VM — criar a instância:
source .env
curl -X POST http://localhost:8081/instance/create \
  -H "apikey: $EVO_KEY" -H 'Content-Type: application/json' \
  -d '{"instanceName":"condominio","integration":"WHATSAPP-BAILEYS","qrcode":false}'

# configurar o webhook (a apikey vai no header — o site valida):
curl -X POST http://localhost:8081/webhook/set/condominio \
  -H "apikey: $EVO_KEY" -H 'Content-Type: application/json' \
  -d "{\"enabled\":true,\"url\":\"http://site:8000/webhook/whatsapp\",\"webhookByEvents\":false,\"webhookBase64\":false,\"events\":[\"MESSAGES_UPSERT\"],\"headers\":{\"apikey\":\"$EVO_KEY\"}}"
```

**Parear** — túnel SSH no seu PC (janela separada, deixa aberta):

```bash
ssh -L 8081:localhost:8081 ubuntu@<IP-DA-VM>
```

→ `http://localhost:8081/manager` no navegador → login = `EVO_KEY`
→ instância `condominio` → **Connect** → QR na tela → escanear com o
WhatsApp do **número dedicado** (Aparelhos conectados → Conectar
aparelho). Status vira `open`.

> ⚠️ Parear na VM derruba a sessão local (o WhatsApp desconecta um dos
> aparelhos). Depois da migração: `docker compose --profile whatsapp
> down` no PC local — ou mantenha local só para dev sem parear.

## 7. Validação

| Teste | Como |
|---|---|
| Site | `https://dominio/login` — entra como admin e morador |
| HTTPS | cadeado no navegador + redirect 80→443 |
| Envio WhatsApp | admin → painel da unidade com telefone → "Enviar WhatsApp" → código chega |
| Bot | de outro celular: `/ELITSPARK` → menu → `1` → relato → ocorrência no `/admin` |
| Deploy | `git push` qualquer mudança → Actions verde → `docker ps` na VM mostra rebuild |

## 8. Operação

```bash
# logs
docker logs -f condominio-site-1
docker logs -f condominio-evolution-1

# atualizar manualmente
cd ~/condominio && git pull && docker compose --profile whatsapp --profile web up -d --build

# backup (banco do app + sessão WhatsApp + certificados)
docker run --rm -v condominio-data:/data -v $(pwd):/b alpine \
  tar czf /b/backup-data.tar.gz -C /data .
docker run --rm -v condominio_evopg:/v -v $(pwd):/b alpine \
  tar czf /b/backup-evopg.tar.gz -C /v .
```

## 9. Troubleshooting

| Sintoma | Causa provável |
|---|---|
| Site não abre | iptables ou Security List sem 80/443 |
| Sem HTTPS | DNS não propagou, ou porta 80 bloqueada (ACME falha) |
| Evolution "not connected" | instância não pareada — refaça o QR (passo 6) |
| `database is locked` | normal em burst; se persistir, `docker compose restart site` |
| Deploy Action falha | secrets errados, ou `authorized_keys` sem a chave pública |
| Sem espaço | `docker system prune -a` (imagens antigas acumulam) |
