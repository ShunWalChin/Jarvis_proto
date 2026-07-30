# Jaja

URL historica: `https://jaja.64.181.178.125.nip.io/`
Container: `jaja`
Imagem: `nginx:alpine`
Origem de arquivos: `/opt/jaja/html`
Porta local: `127.0.0.1:8095 -> 80/tcp`

## Papel

Jaja era um assistente neural de pagina unica, com estetica cyberpunk/FAT Tech, focado em consulta conversacional ao conhecimento do FAT Tech OS e na interacao por voz.

O servico nao tinha backend proprio. O container Nginx apenas servia `index.html`.

## Capacidades

- tela interativa com orb neural;
- wake word documentada: `JAJA ATIVAR`;
- reconhecimento de voz via `SpeechRecognition`/`webkitSpeechRecognition`;
- fala via `SpeechSynthesisUtterance`;
- campo para chave de IA colada pelo usuario;
- deteccao de provedor pela chave:
  - `sk-ant...` para Anthropic;
  - demais chaves para OpenAI;
- memoria local via `localStorage`;
- grafo visual do second brain diretamente no HTML;
- base tecnica extensa sobre FAT Tech OS;
- prompt de sistema em portugues do Brasil.

## Conhecimento embarcado

A pagina continha uma constante `KNOWLEDGE` com uma descricao do FAT Tech OS v0.6.0. O conteudo registrava:

- FAT Tech OS como plataforma modular multi-tenant;
- CRM, mensageria, automacoes, ERP Light, BI, IA, Growth, LGPD e integracoes Meta;
- estado real como prototipo operacional funcional;
- persistencia JSON local no prototipo;
- necessidade futura de Postgres/RLS, Redis Streams, ClickHouse e workers por dominio;
- limites de producao e seguranca;
- guias para evoluir o produto.

## Modulos citados no conhecimento FAT Tech OS

| Modulo | Funcoes citadas |
| --- | --- |
| Platform Core | tenants, users, sessoes, MFA, onboarding, admin token |
| CRM 360 | leads, pipelines, scoring, timeline, merge, eventos |
| Messaging Hub | canais, conversas, handoff, claim, close, WAHA sessions, webhook |
| Meta Message Flows | fluxos estilo Manychat, triggers textuais, webhook GET/POST, teste/publicacao |
| Meta Business Suite | Instagram, WhatsApp Cloud API, Ads, MCP tools |
| AI Operations | agentes, versoes, RAG simulado, budget, guardrails, vault |
| Automation Engine | regras, heartbeat, dead-letter queue, replay |
| ERP Light | produtos, pedidos, invoices, financeiro, Nuvemshop |
| BI | KPIs, series temporais, breakdowns, funil |
| Growth | campanhas, brand voices, content generation, social publish |
| LGPD | requests, completion e eventos |

## Limites

- Sem backend seguro para guardar chaves.
- Chave de IA ficava no navegador/localStorage.
- Sem autenticacao de usuario.
- Sem persistencia server-side confiavel.
- Conhecimento embutido podia ficar desatualizado.
- O modelo de IA era definido no frontend.

## Arquitetura

```mermaid
flowchart TD
  Browser["Navegador"]
  HTML["index.html"]
  LocalStorage["localStorage"]
  Speech["SpeechRecognition / SpeechSynthesis"]
  OpenAI["OpenAI API"]
  Anthropic["Anthropic API"]
  Nginx["Container nginx:alpine"]

  Browser --> Nginx
  Nginx --> HTML
  HTML --> LocalStorage
  HTML --> Speech
  HTML --> OpenAI
  HTML --> Anthropic
```

## Arquivos conhecidos

- `/opt/jaja/html/index.html`
- `/etc/nginx/conf.d/jaja.conf`
- certificado Let's Encrypt: `/etc/letsencrypt/live/jaja.64.181.178.125.nip.io/`

## Conclusao

Jaja era valioso como prova visual e cognitiva do conceito FAT Tech: rapido, simples e expressivo. Como servico de producao, era fraco em seguranca e governanca porque dependia de chave de IA no navegador e nao possuia backend de autenticacao.
