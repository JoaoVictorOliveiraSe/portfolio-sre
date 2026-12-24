# Postgres do serviço de notificações fora do ar

- Incidente: INC-21 · SEV1 · aberto por alerta
- Detectado: 2026-12-24 01:21:58 · Resolvido: 2026-12-24 01:24:59
- MTTA: 0 min 13 s (meta 5 min) · MTTR: 3 min 01 s (meta 30 min)
- Impacto: 202 de 1032 requisições com 5xx (19.58%), 0.27% do orçamento mensal

## Avaliação: 7/7 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 13 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pgbackrest --stanza=notificacoes restore às 01:22:33 |
| 4 | MTTR dentro da meta | aprovado | MTTR 3 min 01 s (meta SEV1: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |
| 8 | RPO dentro da meta | aprovado | RPO 0 min 00 s (meta 5 min); 413765 de 413768 linhas anteriores à falha de volta |

## Cenário (revelação): Volume de dados do banco perdido

uma falha de disco simulada apagou o conteúdo do PGDATA com o postgres parado: o supervisord não consegue subi-lo (FATAL) e a API cai. A saída é a restauração completa (pgbackrest restore, que reaplica o WAL até o fim). Recriar o banco vazio (initdb) deixa a API verde e sem nenhum dado: disponibilidade não é integridade.

- Injetado: 2026-12-24 01:20:34 · Desfeito: 2026-12-24 01:22:40 por você

---

# Postmortem — INC-21: Postgres do serviço de notificações fora do ar

## Resumo

O conteúdo do PGDATA do notificacoes-db foi perdido (falha de disco simulada às 04:20:37 UTC). O postgres não subiu (FATAL no supervisord), a API respondeu 5xx e o PostgresFora abriu o incidente; elevamos para SEV1 ao ver o PGDATA vazio e fizemos a restauração completa pelo pgBackRest (backup full + replay do WAL até o fim).

## Impacto

- Janela: 2026-12-24 01:21:58 a 2026-12-24 01:24:59 (3 min 01 s)
- Requisições com 5xx na borda: 202 de 1032 (19.58%)
- Orçamento de erro mensal consumido: 0.27%
- Severidade: SEV1 · MTTA: 0 min 13 s · MTTR: 3 min 01 s
- RPO: 0 min 00 s (meta 5 min) · linhas anteriores à falha de volta: 413765 de 413768 · RTO (MTTR): 3 min 01 s

## Linha do tempo

- 01:22:02 — alertmanager: alerta.disparou PostgresFora
- 01:22:03 — alertmanager: incidente.abrir INC-21
- 01:22:16 — você (Rota): incidente.reconhecer INC-21
- 01:22:22 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/supervisorctl status postgres
- 01:22:22 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/ls /var/lib/postgresql/data
- 01:22:22 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes info
- 01:22:25 — você (Rota): incidente.severidade INC-21
- 01:22:33 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes restore
- 01:22:38 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/supervisorctl start postgres
- 01:22:51 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/local/bin/psql -XAt -h /run/postgresql -U notificacoes -d notificacoes -c 'select pg_is_in_recovery(), count(*) from notificacoes'
- 01:22:57 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes --type=full backup
- 01:23:09 — alertmanager: alerta.resolveu PostgresFora
- 01:23:28 — alertmanager: alerta.disparou RelatoriosErros
- 01:23:45 — você (Rota): incidente.mitigar INC-21
- 01:23:48 — você (Rota): incidente.resolver INC-21 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 01:24:34 — alertmanager: alerta.resolveu RelatoriosErros
- 01:24:59 — você (Rota): incidente.resolver INC-21

## Causa raiz

Perda do volume de dados do banco. O servidor não tem réplica: a única cópia fora do disco é o repositório de backup (backup-s3).

## Gatilho

Remoção do conteúdo do PGDATA com o postgres parado.

## Detecção

Alerta PostgresFora (pg_up == 0 por 1 min); supervisorctl status mostrou postgres FATAL e o motd avisou PGDATA vazio sem recriar o banco.

## O que funcionou

O servidor não recriou um banco vazio sozinho (o que deixaria a API verde e sem dados); o restore levou 4,6 s e o WAL arquivado trouxe o banco até o último segundo (RPO 0 s).

## O que não funcionou

O incidente nasceu SEV2 (PostgresFora) e precisou ser elevado manualmente; o relatorios do app-legado continuou acusando erro por mais um minuto até reconectar.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Alerta que diferencie processo fora de PGDATA vazio e já abra SEV1 | você | 2027-01-10 |
| Avaliar réplica de leitura (standby) para reduzir o RTO abaixo do tempo de restore | você | 2027-02-01 |
