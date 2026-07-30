# Inventario de deploy

Captura feita em 2026-07-30 no servidor `64.181.178.125`.

## Jaja

Container:

```text
jaja | nginx:alpine | 127.0.0.1:8095->80/tcp | Up 2 weeks
```

Mount:

```text
/opt/jaja/html -> /usr/share/nginx/html
```

Nginx host:

```text
/etc/nginx/conf.d/jaja.conf
server_name jaja.64.181.178.125.nip.io
proxy_pass http://127.0.0.1:8095
```

Certificado:

```text
/etc/letsencrypt/live/jaja.64.181.178.125.nip.io/
```

Arquivos:

```text
/opt/jaja/html/index.html
```

## Jarvis

Containers:

```text
jarvis-second-brain | jarvis-second-brain-web | 127.0.0.1:8096->8080/tcp | healthy
jarvis-graphify-brain | jarvis-second-brain-brain | no public port | healthy
jarvis-antenna | jarvis-second-brain-antenna | 4242/tcp internal | healthy
```

Compose:

```text
/home/opc/jarvis-second-brain/compose.yaml
```

Nginx host:

```text
/etc/nginx/conf.d/jarvis-second-brain.conf
server_name jarvis.64.181.178.125.nip.io
proxy_pass http://127.0.0.1:8096
```

Volumes:

```text
jarvis_brain_data -> /data
jarvis_antenna_data -> /data
```

Arquivos de projeto:

```text
brain-server.py
compose.yaml
Dockerfile
Dockerfile.antenna
Dockerfile.brain
jarvis.html
nginx.conf
server.js
.env
```

`.env` foi identificado, mas seus valores foram omitidos. Chaves conhecidas:

```text
BRAIN_TOKEN=<redacted>
ANTENNA_MASTER_KEY=<redacted, se presente>
```

## Casa Duque

URL historica: `https://casaduque.64.181.178.125.nip.io/`

Nginx:

```text
/etc/nginx/conf.d/casaduque.conf
server_name casaduque.64.181.178.125.nip.io
root /opt/casaduque/html
```

Dados:

```text
/opt/casaduque/html
```

Tamanho aproximado: `2.9M`

## Panoramas Adventure

URL historica: `https://panoramas.64.181.178.125.nip.io/`

Containers:

```text
panoramas-adventure-api-1
panoramas-adventure-gateway-1
panoramas-adventure-postgres-1
panoramas-adventure-redis-1
panoramas-adventure-web-1
```

Compose:

```text
/opt/panoramas-adventure/current/infra/docker/docker-compose.prod.yml
```

Nginx:

```text
/etc/nginx/conf.d/panoramas-adventure.conf
server_name panoramas.64.181.178.125.nip.io
proxy_pass http://127.0.0.1:4192
```

Dados:

```text
/opt/panoramas-adventure
panoramas-adventure_postgres_data
panoramas-adventure_redis_data
```

Backups identificados:

```text
/opt/panoramas-adventure/backups/*.dump
```

## Servicos fora de escopo

Nao fazem parte desta remocao:

- Januaria;
- Portainer;
- Agrofort;
- Grana OS;
- Minas Pecas;
- Team Tupina;
- Wal Chat;
- WalHospeda;
- Supabase legado;
- Viva Hotel.
