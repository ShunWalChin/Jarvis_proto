# Plano e log de remocao

Objetivo: remover do servidor `64.181.178.125` exclusivamente:

- Jaja;
- Jarvis Second Brain;
- Casa Duque;
- Panoramas Adventure.

## Guardrails

- Nao alterar os demais servicos.
- Nao remover Docker inteiro.
- Nao limpar volumes nao relacionados.
- Nao remover Nginx global.
- Testar `nginx -t` antes de recarregar.
- Reavaliar o servidor apos a remocao.

## Escopo de remocao previsto

### Jaja

- Container: `jaja`
- Dados: `/opt/jaja`
- Nginx: `/etc/nginx/conf.d/jaja.conf`
- Certificado: `/etc/letsencrypt/live/jaja.64.181.178.125.nip.io`, se removido pelo Certbot

### Jarvis

- Compose: `/home/opc/jarvis-second-brain/compose.yaml`
- Containers:
  - `jarvis-second-brain`
  - `jarvis-graphify-brain`
  - `jarvis-antenna`
- Volumes:
  - `jarvis_brain_data`
  - `jarvis_antenna_data`
- Dados: `/home/opc/jarvis-second-brain`
- Nginx: `/etc/nginx/conf.d/jarvis-second-brain.conf`
- Certificado: `/etc/letsencrypt/live/jarvis.64.181.178.125.nip.io`, se removido pelo Certbot

### Casa Duque

- Dados: `/opt/casaduque`
- Nginx: `/etc/nginx/conf.d/casaduque.conf`
- Certificado: `/etc/letsencrypt/live/casaduque.64.181.178.125.nip.io`, se removido pelo Certbot

### Panoramas

- Compose: `/opt/panoramas-adventure/current/infra/docker/docker-compose.prod.yml`
- Containers:
  - `panoramas-adventure-api-1`
  - `panoramas-adventure-gateway-1`
  - `panoramas-adventure-postgres-1`
  - `panoramas-adventure-redis-1`
  - `panoramas-adventure-web-1`
- Volumes:
  - `panoramas-adventure_postgres_data`
  - `panoramas-adventure_redis_data`
- Dados: `/opt/panoramas-adventure`
- Nginx: `/etc/nginx/conf.d/panoramas-adventure.conf`
- Logs:
  - `/var/log/nginx/panoramas-adventure.access.log`
  - `/var/log/nginx/panoramas-adventure.error.log`
- Certificado: `/etc/letsencrypt/live/panoramas.64.181.178.125.nip.io`, se removido pelo Certbot

## Log

### 2026-07-30

Documentacao publicada antes da remocao:

- commit inicial: `803a179`
- branch: `main`
- repo: `https://github.com/ShunWalChin/Jarvis_proto`

Remocao executada no servidor `64.181.178.125`:

| Alvo | Resultado |
| --- | --- |
| `jaja` | container removido, `/opt/jaja` removido, vhost removido |
| `jarvis-second-brain` | compose derrubado, containers removidos, volumes removidos, `/home/opc/jarvis-second-brain` removido, vhost removido |
| `casaduque` | `/opt/casaduque` removido, vhost removido |
| `panoramas-adventure` | containers removidos, volumes removidos, imagens locais exclusivas removidas, `/opt/panoramas-adventure` removido, vhost e logs Nginx removidos |

Certificados removidos via Certbot:

- `jaja.64.181.178.125.nip.io`
- `jarvis.64.181.178.125.nip.io`
- `casaduque.64.181.178.125.nip.io`
- `panoramas.64.181.178.125.nip.io`

Validacao final:

- `nginx -t`: sucesso
- `nginx`: ativo
- containers alvo: ausentes
- volumes alvo: ausentes
- diretorios alvo: ausentes
- busca residual por nomes `jaja`, `jarvis`, `casaduque` e `panoramas` em `/home/opc`, `/opt`, `/srv` e volumes Docker: vazia

Observacao: como o servidor possui um `default_server` para `januariamg.com.br`, hostnames desconhecidos podem cair no fallback quando se ignora validacao TLS. Isso nao significa que os servicos antigos continuem rodando; os vhosts, certificados, containers e dados especificos foram removidos.
