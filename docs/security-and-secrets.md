# Seguranca e segredos

Este compendium foi produzido com reducao de segredos.

## O que foi omitido

- valores de `.env`;
- `BRAIN_TOKEN`;
- `ANTENNA_MASTER_KEY`;
- chaves OpenAI/Anthropic;
- senhas de app do Gmail/IMAP;
- certificados TLS;
- dumps SQLite;
- conteudo bruto das memorias pessoais;
- cookies, sessoes e tokens.

## Riscos originais

### Jaja

- Chaves de IA eram informadas no navegador.
- `localStorage` guardava chave e memoria.
- Sem autenticacao.
- HTML unico com chamadas diretas a provedores.

### Jarvis

- Memoria persistente em volume Docker sem rotina formal de backup.
- Dependencia de token compartilhado (`x-brain-key`) para escrita/leitura do Brain.
- Configuracao de contas IMAP exigia senha de app.
- Antena fazia chamadas externas, mitigadas por allowlists.
- UI ainda dependia de scripts inline.

## Recomendacoes para uma futura versao

1. Autenticacao real com usuario/sessao.
2. Backend unico para chamadas de IA, sem expor chave no navegador.
3. Vault para credenciais.
4. Rotacao de tokens.
5. Backup criptografado e testado para o banco de memoria.
6. Separar memoria pessoal, memoria empresarial e conhecimento de codigo.
7. Export seguro para RAG, sem dados pessoais por padrao.
8. Auditoria de acesso aos endpoints de memoria.
9. CSP sem `unsafe-inline`.
10. Deploy com dominio definitivo e observabilidade.
