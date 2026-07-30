# Jarvis_proto

Compendium operacional dos prototipos **Jaja** e **Jarvis Second Brain** que estavam publicados no servidor `64.181.178.125`.

Este repositorio registra a arquitetura, capacidades, conhecimento embarcado, topologia Docker/Nginx, politica de segredos e historico de descomissionamento dos dois servicos.

> Status: documentado antes da remocao do servidor em 2026-07-30.

## Servicos documentados

| Servico | URL historica | Papel |
| --- | --- | --- |
| Jaja | `https://jaja.64.181.178.125.nip.io/` | Assistente neural em HTML unico para consulta ao conhecimento FAT Tech OS e conversa via OpenAI/Anthropic com chave no navegador. |
| Jarvis | `https://jarvis.64.181.178.125.nip.io/` | Second Brain com UI web, memoria persistente em SQLite/Graphify, antena para agenda/e-mail/noticias e chamadas de IA. |

## Documentos

- [Compendium geral](docs/compendium.md)
- [Jaja](docs/jaja.md)
- [Jarvis Second Brain](docs/jarvis-second-brain.md)
- [Inventario de deploy](docs/deployment-inventory.md)
- [Seguranca e segredos](docs/security-and-secrets.md)
- [Plano e log de remocao](docs/removal-plan.md)

## Politica de dados

Este repo **nao** deve conter:

- chaves OpenAI, Anthropic ou de qualquer provedor;
- `BRAIN_TOKEN`;
- `ANTENNA_MASTER_KEY`;
- senhas de app de e-mail;
- conteudo bruto de `.env`;
- dumps SQLite ou dados pessoais crus do second brain;
- cookies, sessoes, tokens, backups de banco ou certificados TLS.

O objetivo e preservar conhecimento tecnico e de produto sem carregar segredos operacionais para o GitHub.
