# Jarvis Second Brain

URL historica: `https://jarvis.64.181.178.125.nip.io/`
Compose: `/home/opc/jarvis-second-brain/compose.yaml`
Nginx externo: `/etc/nginx/conf.d/jarvis-second-brain.conf`

## Papel

Jarvis era um segundo cerebro operacional com interface web, memoria persistente e modulos de produtividade. Ele unia:

- grafo visual de memorias;
- API de brain com SQLite e Graphify;
- antena para agenda, e-mails e noticias;
- chamada a LLM via OpenAI/Anthropic;
- digest matinal;
- comandos por texto/voz.

## Estado no momento da captura

`/api/health` retornava:

```json
{
  "status": "ok",
  "notes": 178,
  "relations": 259,
  "graph": true
}
```

Containers:

| Container | Papel | Status |
| --- | --- | --- |
| `jarvis-second-brain` | Web UI + Nginx interno | healthy |
| `jarvis-graphify-brain` | API de memoria, SQLite e Graphify | healthy |
| `jarvis-antenna` | Antena para e-mail/agenda/noticias/IA | healthy |

## Topologia Docker

```mermaid
flowchart LR
  Public["jarvis.64.181.178.125.nip.io"]
  NginxHost["Nginx host\n/etc/nginx/conf.d/jarvis-second-brain.conf"]
  Web["jarvis-second-brain\n127.0.0.1:8096 -> 8080"]
  Brain["jarvis-graphify-brain\n8081 interno"]
  Antenna["jarvis-antenna\n4242 interno"]
  BrainVol["volume jarvis_brain_data"]
  AntennaVol["volume jarvis_antenna_data"]

  Public --> NginxHost
  NginxHost --> Web
  Web --> Brain
  Web --> Antenna
  Brain --> BrainVol
  Antenna --> AntennaVol
```

## Compose

Servicos:

- `web`
  - build local;
  - porta `127.0.0.1:8096:8080`;
  - `read_only: true`;
  - `tmpfs` para cache/run/tmp;
  - `no-new-privileges`;
  - capabilities reduzidas;
  - depende de `brain` e `antenna`.
- `brain`
  - Dockerfile: `Dockerfile.brain`;
  - env: `BRAIN_TOKEN`;
  - volume: `jarvis_brain_data:/data`;
  - API local em `8081`.
- `antenna`
  - Dockerfile: `Dockerfile.antenna`;
  - env: `ANTENNA_MASTER_KEY`;
  - volume: `jarvis_antenna_data:/data`;
  - API local em `4242`.

Rede:

- `jarvis_internal`

Volumes:

- `jarvis_brain_data`
- `jarvis_antenna_data`

## Web UI

Arquivo principal: `/home/opc/jarvis-second-brain/jarvis.html`

Capacidades:

- boot screen e ativacao;
- orb interativo;
- campo para `brainKey`;
- campo para API key;
- grafo SVG interativo de memorias;
- editor de memoria;
- agenda;
- e-mails;
- noticias;
- digest matinal;
- ajustes de IA, calendario e contas de e-mail;
- comandos locais como:
  - `bom dia`;
  - `minha agenda`;
  - `proximo compromisso`;
  - `meus e-mails`;
  - `atualizar e-mails`;
  - `atualizar noticias`;
  - `noticias`.

## Brain API

Arquivo: `/home/opc/jarvis-second-brain/brain-server.py`

Responsabilidades:

- armazenar payload de notas e relacoes em SQLite;
- gerar `graphify-out/graph.json`;
- expor `/health`;
- proteger `/api/brain` e `/api/query` com `x-brain-key`;
- consultar `graphify query`;
- enriquecer o retorno com conteudo dos nos recuperados.

Endpoints:

| Metodo | Rota | Autenticacao | Papel |
| --- | --- | --- | --- |
| GET | `/health` ou `/api/health` | nao | status, quantidade de notas/relacoes e existencia do grafo |
| GET | `/api/brain` | `x-brain-key` | retorna estado completo |
| PUT | `/api/brain` | `x-brain-key` | persiste notas/relacoes e reconstrui grafo |
| GET | `/api/query?q=...` | `x-brain-key` | consulta Graphify |

## Antenna API

Arquivo: `/home/opc/jarvis-second-brain/server.js`

Responsabilidades:

- gerenciar contas de e-mail IMAP com senha de app criptografada;
- buscar e limpar e-mails;
- proxy controlado para dominios permitidos;
- buscar agenda/noticias por URLs permitidas;
- chamar OpenAI ou Anthropic a partir do backend;
- reduzir risco de SSRF bloqueando IPs privados e dominios nao autorizados.

Endpoints:

| Metodo | Rota | Papel |
| --- | --- | --- |
| GET | `/health` | status da antena e quantidade de contas |
| GET | `/proxy?url=...` | proxy HTTPS com allowlist |
| POST | `/config/emails` | salva contas IMAP criptografadas |
| POST | `/emails` | busca mensagens |
| POST | `/ai` | chama OpenAI/Anthropic |

Allowlists identificadas:

- Proxy: `calendar.google.com`, `news.google.com`
- IMAP: `imap.gmail.com`

## Seguranca implementada

- Nginx interno com headers de seguranca.
- Container `web` read-only.
- Capabilities reduzidas no Compose.
- Brain protegido por token.
- Antenna criptografa contas com AES-256-GCM.
- Proxy bloqueia destinos privados.
- Conteudo externo tratado como dado nao confiavel na UI.

## Riscos

- `BRAIN_TOKEN` e `ANTENNA_MASTER_KEY` estavam em `.env`.
- Chaves de IA podiam ficar no localStorage do navegador.
- Memorias pessoais nao devem ir para GitHub.
- A API do browser tinha CSP com `unsafe-inline` por ser HTML unico.
- A persistencia era SQLite em volume Docker, sem backup formal identificado no compose.

## Conclusao

Jarvis era um prototipo substancial e mais maduro que Jaja. Tinha boa ideia de isolamento e varias guardas, mas ainda era um laboratorio pessoal/produtivo, nao uma plataforma multiusuario pronta.
