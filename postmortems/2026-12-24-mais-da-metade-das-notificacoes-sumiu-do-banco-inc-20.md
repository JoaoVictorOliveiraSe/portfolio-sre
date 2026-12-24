# Mais da metade das notificações sumiu do banco

- Incidente: INC-20 · SEV1 · aberto por alerta
- Detectado: 2026-12-24 01:17:35 · Resolvido: 2026-12-24 01:19:41
- MTTA: 0 min 32 s (meta 5 min) · MTTR: 2 min 06 s (meta 30 min)
- Impacto: 20 de 916 requisições com 5xx (2.15%), 0.02% do orçamento mensal

## Avaliação: 7/7 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 32 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pgbackrest --stanza=notificacoes --delta --type=time '--target=2026-12-24 04:15:55+00' --target-action=promote restore às 01:18:30 |
| 4 | MTTR dentro da meta | aprovado | MTTR 2 min 06 s (meta SEV1: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |
| 8 | RPO dentro da meta | aprovado | RPO 0 min 11 s (meta 5 min); 413078 de 413151 linhas anteriores à falha de volta |

## Cenário (revelação): DELETE sem WHERE no banco de notificações

o job de manutenção limpeza-notificacoes (cron do notificacoes-db) leu o filtro vazio de /etc/limpeza-notificacoes.conf e rodou DELETE FROM notificacoes sem WHERE: a tabela inteira sumiu. A saída é o PITR: achar a hora do DELETE (log do postgres com log_statement=mod, em UTC) e restaurar com pgbackrest --type=time --target=<antes> --target-action=promote. Restaurar sem alvo repete o DELETE. Depois de restaurar, corrija também o FILTRO do job: senão a limpeza das 04:30 apaga tudo de novo.

- Injetado: 2026-12-24 01:16:01 · Desfeito: 2026-12-24 01:18:46 por você

---

# Postmortem — INC-20: Mais da metade das notificações sumiu do banco

## Resumo

O job de manutenção limpeza-notificacoes rodou às 04:16:07 UTC com o filtro vazio e executou DELETE FROM notificacoes sem WHERE, apagando 413152 linhas. O alerta NotificacoesSumiram abriu o SEV1; restauramos por PITR (pgbackrest --type=time) para 04:15:55 UTC e corrigimos o filtro do job.

## Impacto

- Janela: 2026-12-24 01:17:35 a 2026-12-24 01:19:41 (2 min 06 s)
- Requisições com 5xx na borda: 20 de 916 (2.15%)
- Orçamento de erro mensal consumido: 0.02%
- Severidade: SEV1 · MTTA: 0 min 32 s · MTTR: 2 min 06 s
- RPO: não foi possível medir (sem linhas anteriores à falha ou banco fora no momento da recuperação)

## Linha do tempo

- 01:17:43 — alertmanager: alerta.disparou NotificacoesSumiram
- 01:17:43 — alertmanager: incidente.abrir INC-20
- 01:17:53 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/local/bin/psql -XAt -h /run/postgresql -U notificacoes -d notificacoes -c 'select count(*) from notificacoes'
- 01:17:53 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/tail -n 3 /var/log/limpeza-notificacoes.log
- 01:17:53 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/grep -n 'DELETE FROM notificacoes' /var/log/supervisor/postgres.log
- 01:17:58 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/grep -n -i delete /var/log/supervisor/postgres.log
- 01:17:58 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/tail -n 3 /var/log/supervisor/postgres.log
- 01:17:58 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/local/bin/psql -XAt -h /run/postgresql -U notificacoes -d notificacoes -c 'show logging_collector' -c 'show log_statement' -c 'show log_destination'
- 01:18:15 — você (Rota): incidente.reconhecer INC-20
- 01:18:23 — você (Rota): incidente.nota INC-20: Contagem caiu de 413 mil para ~600 linhas. O job limpeza-notificacoes rodou com FILTRO vazio as 04:16:07Z (removidas 413152). Plano: PITR para 04:15:55 UTC e corrigir o filtro do job.
- 01:18:29 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/supervisorctl stop postgres
- 01:18:30 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes --delta --type=time '--target=2026-12-24 04:15:55+00' --target-action=promote restore
- 01:18:31 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/supervisorctl start postgres
- 01:18:42 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/local/bin/psql -XAt -h /run/postgresql -U notificacoes -d notificacoes -c 'select pg_is_in_recovery(), count(*) from notificacoes'
- 01:18:49 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/tee /etc/limpeza-notificacoes.conf
- 01:18:49 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes --type=full backup
- 01:19:17 — rota (reconciliação): alerta.resolveu NotificacoesSumiram
- 01:19:41 — você (Rota): incidente.mitigar INC-20
- 01:19:41 — você (Rota): incidente.resolver INC-20

## Causa raiz

O arquivo /etc/limpeza-notificacoes.conf estava com FILTRO vazio, e o script monta o SQL concatenando o filtro sem validar: com filtro vazio o DELETE roda sem WHERE. Não havia guarda contra apagar a tabela inteira.

## Gatilho

Execução do job limpeza-notificacoes com o conf alterado (FILTRO="").

## Detecção

Alerta NotificacoesSumiram (linhas < 50% do máximo de 30 min) disparou cerca de 1 min depois; confirmado pela contagem no psql e pelo log /var/log/limpeza-notificacoes.log (removidas 413152 linhas, filtro vazio).

## O que funcionou

Backup contínuo com WAL arquivado a cada 60 s permitiu PITR com alvo segundos antes do DELETE; o runbook PITR passo a passo e o restore --delta levaram menos de 1 s para 100 MB.

## O que não funcionou

O DELETE não apareceu no log do postgres apesar de log_statement=mod (o comando vinha dentro de um WITH ... SELECT), então a hora veio do log do job. A janela entre o alvo e o restore perdeu as notificações gravadas nesse intervalo.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Script recusa rodar com FILTRO vazio e registra o DELETE no log do postgres | você | 2026-12-31 |
| Alerta quando o conf do job mudar (auditoria do sudoedit) | você | 2027-01-15 |
| Backup full logo após todo PITR (nova timeline) entrar no runbook como passo obrigatório | você | 2026-12-31 |
