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

Pendente: sera atualizado apos a remocao efetiva.
