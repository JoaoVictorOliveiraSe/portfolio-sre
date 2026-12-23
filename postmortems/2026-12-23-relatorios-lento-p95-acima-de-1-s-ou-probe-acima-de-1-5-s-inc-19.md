# relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)

- Incidente: INC-19 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 19:24:30 · Resolvido: 2026-12-23 19:28:04
- MTTA: 0 min 27 s (meta 5 min) · MTTR: 3 min 34 s (meta 30 min)
- Impacto: 0 de 1507 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 27 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pkill -f '^/usr/bin/python3 /usr/local/sbin/reindexador' às 19:25:42 |
| 4 | MTTR dentro da meta | aprovado | MTTR 3 min 34 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): CPU estrangulada no app-legado

um reindexador em lote (reindexador, como relatorios) deixado rodando ocupa vários processos em laço de CPU: o container esgota a cota de 0,5 CPU em todo período e o kernel o estrangula (cpu.stat nr_throttled). O relatorios fica lento para o probe externo (blackbox), enquanto o p95 medido no servidor continua baixo: a fila é antes do handler. O load e o top mostram a máquina inteira.

- Injetado: 2026-12-23 19:20:50 · Desfeito: 2026-12-23 19:25:37 por você

---

# Postmortem — INC-19: relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)

## Resumo

Um reindexador em lote deixado rodando com dezenas de processos em laço esgotou a cota de 0,5 CPU do app-legado; o kernel estrangulou o container e o relatorios ficou lento a ponto de o probe e a coleta de métricas expirarem.

## Impacto

- Janela: 2026-12-23 19:24:30 a 2026-12-23 19:28:04 (3 min 34 s)
- Requisições com 5xx na borda: 0 de 1507 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 27 s · MTTR: 3 min 34 s

## Linha do tempo

- 19:24:42 — alertmanager: alerta.disparou RelatoriosLento
- 19:24:42 — alertmanager: incidente.abrir INC-19
- 19:25:09 — você (Rota): incidente.reconhecer INC-19
- 19:25:40 — você (Rota): incidente.mitigar INC-19 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:25:42 — sre@app-legado: servidor.sudo app-legado: /usr/bin/pkill -f '^/usr/bin/python3 /usr/local/sbin/reindexador'
- 19:26:00 — você (Rota): incidente.mitigar INC-19 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:26:21 — você (Rota): incidente.mitigar INC-19 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:26:42 — você (Rota): incidente.mitigar INC-19
- 19:26:43 — você (Rota): incidente.resolver INC-19 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:26:56 — alertmanager: alerta.disparou CPUEstrangulada
- 19:27:03 — você (Rota): incidente.resolver INC-19 (recusado: ainda há alertas vinculados disparando: RelatoriosLento, CPUEstrangulada)
- 19:27:23 — você (Rota): incidente.resolver INC-19 (recusado: ainda há alertas vinculados disparando: RelatoriosLento, CPUEstrangulada)
- 19:27:44 — você (Rota): incidente.resolver INC-19 (recusado: ainda há alertas vinculados disparando: RelatoriosLento, CPUEstrangulada)
- 19:27:55 — rota (reconciliação): alerta.resolveu RelatoriosLento
- 19:27:55 — rota (reconciliação): alerta.resolveu CPUEstrangulada
- 19:28:04 — você (Rota): incidente.resolver INC-19

## Causa raiz

CPU estrangulada: os processos do reindexador consumiram a cota do cgroup (cpu.max 0,5 CPU) em todo período e o kernel aplicou throttling (cpu.stat nr_throttled subindo); as requisições do relatorios ficaram na fila antes do handler, por isso o probe ficou lento e o p95 do servidor não.

## Gatilho

reindexador iniciado em lote com muitos trabalhadores.

## Detecção

Alerta RelatoriosLento (p95 do /relatorios/resumo no servidor) abriu o incidente.

## O que funcionou

cpu.stat mostrou nr_throttled; pkill ancorado no caminho do script encerrou todos os trabalhadores.

## O que não funcionou

top e load mostram a máquina inteira (88% ocioso) e não o cgroup.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Rodar o reindexador fora do horário com nice e limite de trabalhadores | sre | 2027-01-15 |
