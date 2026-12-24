# O WAL não está chegando ao repositório de backup

- Incidente: INC-22 · SEV2 · aberto por alerta
- Detectado: 2026-12-24 14:26:05 · Resolvido: 2026-12-24 14:27:44
- MTTA: 0 min 11 s (meta 5 min) · MTTR: 1 min 39 s (meta 30 min)
- Impacto: 0 de 730 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 11 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pgbackrest --stanza=notificacoes check às 14:26:31 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 39 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Arquivamento de WAL falhando (chave S3 rotacionada)

a equipe de segurança rotacionou a chave S3 do pgBackRest: a antiga foi desativada no repositório e a nova ficou no cofre (/run/cofre/pgbackrest-s3), mas ninguém atualizou o servidor. O archive_command falha, o pg_wal cresce e o RPO real aumenta a cada minuto. A saída é trocar a chave no pgbackrest.conf e conferir com pgbackrest check. Desligar o arquivamento silencia o alerta e destrói o PITR.

- Injetado: 2026-12-24 14:18:45 · Desfeito: 2026-12-24 14:26:34 por você

---

# Postmortem — INC-22: O WAL não está chegando ao repositório de backup

## Resumo

A equipe de segurança rotacionou a chave S3 do pgBackRest (a antiga foi desativada no backup-s3) e a nova ficou no cofre, sem atualizar o servidor. O archive_command passou a falhar e o RPO real crescia a cada minuto; o alerta ArquivamentoWALFalhando abriu o SEV2. Trocamos a chave no pgbackrest.conf pela do cofre e confirmamos com pgbackrest check.

## Impacto

- Janela: 2026-12-24 14:26:05 a 2026-12-24 14:27:44 (1 min 39 s)
- Requisições com 5xx na borda: 0 de 730 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 11 s · MTTR: 1 min 39 s

## Linha do tempo

- 14:26:11 — alertmanager: alerta.disparou ArquivamentoWALFalhando
- 14:26:11 — alertmanager: incidente.abrir INC-22
- 14:26:22 — você (Rota): incidente.reconhecer INC-22
- 14:26:31 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/tail -n 2 /var/log/pgbackrest/notificacoes-archive-push.log
- 14:26:31 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/test -s /run/cofre/pgbackrest-s3
- 14:26:31 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/sh -c 'k=$(cut -d: -f1 /run/cofre/pgbackrest-s3); s=$(cut -d: -f2- /run/cofre/pgbackrest-s3); sed -i "s|^repo1-s3-key=.*|repo1-s3-key=$k|; s|^repo1-s3-key-secret=**** /etc/pgbackrest/pgbackrest.conf'
- 14:26:31 — sre@notificacoes-db: servidor.sudo notificacoes-db: /usr/bin/pgbackrest --stanza=notificacoes check
- 14:26:38 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/ls -la /var/log/pgbackrest/
- 14:26:38 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/grep -l archive-push /var/log/pgbackrest/backup-inicial.log /var/log/pgbackrest/notificacoes-backup.log /var/log/pgbackrest/notificacoes-expire.log /var/log/pgbackrest/notificacoes-restore.log /var/log/pgbackrest/notificacoes-stanza-create.log
- 14:26:38 — sre@notificacoes-db: servidor.sudo notificacoes-db: /bin/grep -c archive-push /var/log/supervisor/postgres.log
- 14:27:06 — rota (reconciliação): alerta.resolveu ArquivamentoWALFalhando
- 14:27:43 — você (Rota): incidente.mitigar INC-22
- 14:27:44 — você (Rota): incidente.resolver INC-22

## Causa raiz

Rotação de credencial sem atualizar o consumidor: o pgbackrest.conf continuava com a chave antiga, desativada no repositório. Não há automação que entregue a chave nova ao servidor.

## Gatilho

Desativação da chave pgbackrest no backup-s3 e criação de pgbackrest-2.

## Detecção

Alerta ArquivamentoWALFalhando (falhas no archiver e último WAL arquivado há mais de 5 min); pg_stat_archiver mostrou failed_count subindo.

## O que funcionou

O alerta pegou a falha antes de virar perda de dados; o cofre tinha a chave nova; o pgbackrest check confirmou o conserto em menos de 1 s.

## O que não funcionou

O runbook apontava para um arquivo de log do archive-push que não existe; os erros estavam no log do postgres. O alerta leva cerca de 7 min para disparar, então o RPO real chegou a esse valor.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Corrigir o runbook: erros do archive-push no log do postgres | você | 2026-12-26 |
| Entregar a chave do repositório ao servidor por secret na rotação (sem passo manual) | você | 2027-01-20 |
| Avaliar alerta mais cedo (falha de arquivamento há 2 min) para reduzir o RPO no pior caso | você | 2027-01-10 |
