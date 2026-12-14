# Open Agent Email — deploy Portainer/Swarm (inboxagents.net)

Fork de `Anil-matcha/open-agent-email` pinado no commit `ed5b358d1c67`.
Este diretório é o **espelho** da stack que roda no Portainer (endpoint
`primary`, stack id 12, nome `open-agent-email`). A fonte editável no dia a
dia é o painel do Portainer; exporte o arquivo de volta para cá quando
editar por lá.

## Topologia

- Tarefas pinadas em `worker-01` (Swarm), imagens locais buildadas no nó:
  `open-agent-email-server:ed5b358d1c67-local` e
  `open-agent-email-client:ed5b358d1c67-local` (referenciadas por digest).
- Traefik (manager1, já existente) roteia `https://inboxagents.net`:
  - `/v1|mcp|health|ready|docs|openapi.json|unsubscribe|review-link` e
    `/webhooks/ses` → `server:8000` (prioridade 100, rate-limit 30/s)
  - `/api/session` → `client:3000` (prioridade 200, rate-limit 10/min)
  - resto → `client:3000` (dashboard)
- SMTP de entrada: porta `25` publicada em modo `host` na worker
  (`2525` no container). A porta 25 na manager fica livre.
- Banco: SQLite em `/data/open_agent_email.db` (volume `oae-data`).
  Réplica única — nunca escalar `server`.

## DNS (Cloudflare, zona inboxagents.net)

- `inboxagents.net` A `23.106.44.106` (manager/Traefik), DNS-only
- `mx.inboxagents.net` A `23.106.45.111` (worker), DNS-only
- MX apex: `10 mx.inboxagents.net`
- SPF apex: `v=spf1 mx ~all` (adicionar `include:<relay>` ao configurar o relay)
- DKIM `oae1._domainkey` e DMARC: gerados/verified pelo dashboard

## Variáveis da stack

- `PUBLIC_BASE_URL=https://inboxagents.net`
- `SHARED_DOMAIN=inboxagents.net`
- `MAIL_HOSTNAME=mx.inboxagents.net`
- Segredos gerados na primeira subida em `/data/secrets.env`:
  admin key e chave de criptografia também estão no Bitwarden
  (itens `Open Agent Email - …`).

## Atualizar (novo commit do fork)

```bash
# na worker-01, no clone em /opt/open-agent-email
git fetch origin && git checkout <novo-commit>
SHA=$(git rev-parse --short=12 HEAD)
docker build -f server/Dockerfile -t open-agent-email-server:$SHA-local server
docker build -f client/Dockerfile -t open-agent-email-client:$SHA-local client
```

Depois, no Portainer: editar a stack trocando as imagens para as novas
tags/digests (`docker inspect --format '{{.Id}}' <imagem>`) e Redeploy
sem pull. Backup do volume antes de atualizar versão:

```bash
docker run --rm -v open-agent-email_oae-data:/data:ro \
  -v /root/backups/open-agent-email:/backup alpine \
  tar czf /backup/oae-data-$(date +%F-%H%M).tar.gz -C /data .
```

## Pendente (ação humana no dashboard)

Configurar o relay SMTP de saída em Settings → Mail provider
(SES/Resend/etc.). Ao fazê-lo, ajustar `SPF_INCLUDE` no servidor se o
relay exigir include no SPF do domínio.
