# OOM killer matou processo no app-legado

- Incidente: INC-14 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 18:26:15 · Resolvido: 2026-12-23 18:36:33
- MTTA: 0 min 14 s (meta 5 min) · MTTR: 10 min 18 s (meta 30 min)
- Impacto: 0 de 4239 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 14 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/supervisorctl stop cache-relatorios às 18:26:49 |
| 4 | MTTR dentro da meta | aprovado | MTTR 10 min 18 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Vazamento de memória no app-legado

um 'cache' de relatórios (programa cache-relatorios do supervisord, como relatorios) guarda cerca de 8 MiB por segundo e nunca libera: o OOM killer do cgroup (limite de 384 MiB) o mata e o supervisord o reinicia, em ciclo. O free mostra a memória da máquina inteira; o limite do container está em /sys/fs/cgroup.

- Injetado: 2026-12-23 18:24:23 · Desfeito: 2026-12-23 18:26:49 por você

---

# Postmortem — INC-14: OOM killer matou processo no app-legado

## Resumo

O processo cache-relatorios vazou memória até o limite de 384 MiB do cgroup do app-legado e o OOM killer o matou repetidas vezes; o supervisord o reiniciava a cada morte.

## Impacto

- Janela: 2026-12-23 18:26:15 a 2026-12-23 18:36:33 (10 min 18 s)
- Requisições com 5xx na borda: 0 de 4239 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 14 s · MTTR: 10 min 18 s

## Linha do tempo

- 18:26:22 — alertmanager: alerta.disparou OOMKill
- 18:26:22 — alertmanager: incidente.abrir INC-14
- 18:26:36 — você (Rota): incidente.reconhecer INC-14
- 18:26:42 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill 571
- 18:26:46 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl status cache-relatorios
- 18:26:49 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl stop cache-relatorios
- 18:26:50 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl status cache-relatorios
- 18:27:30 — você (Rota): incidente.mitigar INC-14 (recusado: os sinais ainda indicam impacto (alertas disparando: OOMKill))
- 18:27:38 — você (Rota): incidente.mitigar INC-14 (recusado: os sinais ainda indicam impacto (alertas disparando: OOMKill))
- 18:27:59 — você (Rota): incidente.mitigar INC-14 (recusado: os sinais ainda indicam impacto (alertas disparando: OOMKill))
- 18:28:19 — você (Rota): incidente.mitigar INC-14 (recusado: os sinais ainda indicam impacto (alertas disparando: OOMKill))
- 18:28:39 — você (Rota): incidente.mitigar INC-14 (recusado: os sinais ainda indicam impacto (alertas disparando: OOMKill))
- 18:28:59 — você (Rota): incidente.mitigar INC-14
- 18:29:01 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:29:22 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:29:43 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:30:03 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:30:24 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:30:44 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:31:05 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:31:25 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:31:46 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:32:06 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:32:27 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:32:47 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:33:08 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:33:28 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:33:49 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:34:09 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:34:30 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:34:50 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:35:11 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:35:31 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:35:52 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:36:12 — você (Rota): incidente.resolver INC-14 (recusado: ainda há alertas vinculados disparando: OOMKill)
- 18:36:22 — alertmanager: alerta.resolveu OOMKill
- 18:36:33 — você (Rota): incidente.resolver INC-14

## Causa raiz

Vazamento de memória no cache-relatorios: o RSS cresce sem limite até memory.max (384 MiB) e o kernel dispara o OOM killer (memory.events oom_kill). O free mostra a memória do host, não a do cgroup.

## Gatilho

Início do cache-relatorios com o defeito de vazamento.

## Detecção

Alerta OOMKill (crítico) abriu o incidente automaticamente.

## O que funcionou

memory.events e memory.current no cgroup mostraram o OOM; supervisorctl stop removeu a causa.

## O que não funcionou

kill no processo não resolve: o supervisord reinicia o cache. O free engana (mostra o host).

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Limitar o cache por tamanho (LRU) e alertar no RSS do processo | sre | 2027-01-15 |
