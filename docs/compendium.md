# Compendium geral

Data da captura: 2026-07-30
Servidor de origem: `64.181.178.125`
Host: `januria-mg-oficial---saas-server`

## Visao de produto

Jaja e Jarvis eram prototipos complementares de assistente pessoal e empresarial:

- **Jaja** era a interface mais leve e teatral: uma pagina HTML estatica com orb neural, reconhecimento/fala no navegador e uma base tecnica extensa sobre FAT Tech OS. O usuario colava uma chave de IA no proprio navegador e interagia com o assistente.
- **Jarvis** era a evolucao operacional: uma UI com Second Brain visual, persistencia em SQLite, grafo Graphify, modulo de antena para agenda/e-mails/noticias, e proxy interno para chamadas de IA.

Ambos foram desenhados para apoiar Walfredo/FAT Tech em:

- planejamento de sistemas;
- memoria operacional;
- estrategia de Marketing DevOps;
- evolucao do FAT Tech OS;
- leitura e triagem de agenda/e-mail/noticias;
- assistencia por voz;
- uso de conhecimento local como contexto para LLM.

## Arquitetura conceitual

```mermaid
flowchart LR
  User["Usuario no navegador"]
  Jaja["Jaja HTML unico"]
  JarvisUI["Jarvis Web UI"]
  Brain["Brain API\nSQLite + Graphify"]
  Antenna["Antenna API\nEmail, agenda, noticias, IA"]
  LLM["OpenAI / Anthropic"]
  External["Google Calendar, IMAP Gmail, Google News, Open-Meteo"]

  User --> Jaja
  User --> JarvisUI
  Jaja --> LLM
  JarvisUI --> Brain
  JarvisUI --> Antenna
  Brain --> JarvisUI
  Antenna --> External
  Antenna --> LLM
```

## Conhecimento preservado

O conhecimento preservado neste repo e de natureza arquitetural e operacional:

- objetivos de produto;
- componentes e fluxos;
- topologia Docker/Nginx;
- capacidades do assistente;
- integracoes previstas;
- limites tecnicos;
- riscos e melhorias recomendadas.

Conteudo pessoal bruto e segredos foram intencionalmente omitidos.

## Relacao com FAT Tech OS

Jaja continha uma base tecnica chamada `KNOWLEDGE` sobre FAT Tech OS v0.6.0. Ela descrevia um prototipo modular multi-tenant com:

- Platform Core;
- CRM 360;
- Messaging Hub;
- Meta Message Flows;
- Meta Business Suite;
- AI Operations;
- Automation Engine;
- ERP Light;
- BI;
- Growth;
- LGPD.

Esse conhecimento foi tratado como referencia tecnica, nao como prova de que os modulos estavam ativos em producao.

## Estado no momento da captura

| Item | Jaja | Jarvis |
| --- | --- | --- |
| Container | `jaja` | `jarvis-second-brain`, `jarvis-graphify-brain`, `jarvis-antenna` |
| URL | `jaja.64.181.178.125.nip.io` | `jarvis.64.181.178.125.nip.io` |
| Nginx | `/etc/nginx/conf.d/jaja.conf` | `/etc/nginx/conf.d/jarvis-second-brain.conf` |
| Persistencia | localStorage no navegador | SQLite/Graphify em volume Docker |
| Estado de saude | container up | 3 containers healthy |
| Dados persistidos | `/opt/jaja/html` | volumes `jarvis_brain_data`, `jarvis_antenna_data` |

Jarvis reportava `/api/health` com:

- `status: ok`
- `notes: 178`
- `relations: 259`
- `graph: true`

## Decisao operacional

Depois deste registro, os servicos foram marcados para remocao do servidor de producao. A motivacao foi reduzir superficie operacional, remover prototipos antigos e evitar conflito com os sistemas ativos restantes.
