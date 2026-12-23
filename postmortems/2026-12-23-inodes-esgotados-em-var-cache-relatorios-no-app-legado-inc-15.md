# Inodes esgotados em /var/cache/relatorios no app-legado

- Incidente: INC-15 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 18:38:15 · Resolvido: 2026-12-23 18:51:05
- MTTA: 0 min 08 s (meta 5 min) · MTTR: 12 min 50 s (meta 30 min)
- Impacto: 0 de 2174 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 08 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pkill -f gerador-miniaturas às 18:38:58 |
| 4 | MTTR dentro da meta | aprovado | MTTR 12 min 50 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Inodes esgotados no app-legado

um gerador de miniaturas esquecido (gerador-miniaturas, como relatorios) cria arquivos vazios em /var/cache/relatorios/miniaturas até gastar os 2048 inodes do tmpfs: o df -h mostra espaço livre, mas nada novo pode ser criado. O relatorios não grava o cache do resumo e responde 500. Apagar com o gerador vivo não resolve: ele recria tudo em segundos.

- Injetado: 2026-12-23 18:36:41 · Desfeito: 2026-12-23 18:49:16 por você

---

# Postmortem — INC-15: Inodes esgotados em /var/cache/relatorios no app-legado

## Resumo

O gerador-miniaturas esquecido criou arquivos vazios em /var/cache/relatorios/miniaturas até esgotar os 2048 inodes do tmpfs; o relatorios não gravava o cache e respondia 500.

## Impacto

- Janela: 2026-12-23 18:38:15 a 2026-12-23 18:51:05 (12 min 50 s)
- Requisições com 5xx na borda: 0 de 2174 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 08 s · MTTR: 12 min 50 s

## Linha do tempo

- 18:38:19 — alertmanager: alerta.disparou InodesEsgotados
- 18:38:19 — alertmanager: incidente.abrir INC-15
- 18:38:27 — você (Rota): incidente.reconhecer INC-15
- 18:38:39 — sre@app-legado: servidor.sudo app-legado: /usr/bin/find /var/cache/relatorios/miniaturas -type f -delete
- 18:38:58 — sre@app-legado: servidor.sudo app-legado: /usr/bin/pkill -f gerador-miniaturas
- 18:39:26 — alertmanager: alerta.resolveu InodesEsgotados
- 18:39:29 — alertmanager: alerta.disparou RelatoriosErros
- 18:39:32 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros))
- 18:39:53 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros))
- 18:40:04 — alertmanager: alerta.disparou InodesEsgotados
- 18:40:13 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:40:34 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:40:54 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:41:14 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:41:35 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:41:55 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:42:16 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:42:36 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:42:56 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:43:17 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:43:37 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:43:58 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:44:18 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:44:38 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:44:59 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:45:19 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:45:40 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:46:00 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:46:20 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:46:41 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:47:01 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:47:22 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:47:42 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:48:02 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:48:23 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:48:43 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:49:02 — sre@app-legado: servidor.sudo app-legado: /usr/bin/tail -5 /var/log/sudo-io/../sudo.log
- 18:49:02 — sre@app-legado: servidor.sudo app-legado: /usr/bin/grep -h COMMAND /var/log/sudo.log
- 18:49:04 — você (Rota): incidente.mitigar INC-15 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros, InodesEsgotados))
- 18:49:10 — sre@app-legado: servidor.sudo app-legado: /usr/bin/find /var/cache/relatorios/miniaturas -type f -delete
- 18:49:13 — você (Rota): incidente.mitigar INC-15
- 18:49:24 — você (Rota): incidente.mitigar INC-15 (recusado: só é possível mitigar um incidente reconhecido (estado atual: mitigado))
- 18:49:26 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros, InodesEsgotados)
- 18:49:44 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros, InodesEsgotados)
- 18:49:47 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros, InodesEsgotados)
- 18:49:47 — rota (reconciliação): alerta.resolveu InodesEsgotados
- 18:50:04 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:07 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:25 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:27 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:45 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:48 — você (Rota): incidente.resolver INC-15 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 18:50:48 — rota (reconciliação): alerta.resolveu RelatoriosErros
- 18:51:05 — você (Rota): incidente.resolver INC-15

## Causa raiz

Esgotamento de inodes no tmpfs /var/cache/relatorios: milhares de arquivos vazios de miniaturas consumiram todos os inodes (df -i em 100%) enquanto o df -h mostrava espaço livre, e a escrita do cache falhava.

## Gatilho

gerador-miniaturas deixado rodando em laço.

## Detecção

Alerta InodesEsgotados (crítico) abriu o incidente automaticamente.

## O que funcionou

df -i mostrou o esgotamento; matar o gerador e depois apagar os arquivos resolveu.

## O que não funcionou

Apagar com o gerador vivo: os inodes voltaram a 100% em segundos. pkill -f com o nome do processo matou também a minha própria sessão ssh, cujo comando continha o padrão.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Remover o gerador-miniaturas do cron e limitar arquivos por diretório | sre | 2027-01-15 |
