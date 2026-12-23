# relatorios não responde (health pelo HTTPS ou coleta de métricas)

- Incidente: INC-16 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 19:01:21 · Resolvido: 2026-12-23 19:05:56
- MTTA: 0 min 36 s (meta 5 min) · MTTR: 4 min 35 s (meta 30 min)
- Impacto: 0 de 1974 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 36 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/pkill -f '^/usr/bin/python3 /usr/local/sbin/reindexador' às 19:03:30 |
| 4 | MTTR dentro da meta | aprovado | MTTR 4 min 35 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): CPU estrangulada no app-legado

um reindexador em lote (reindexador, como relatorios) deixado rodando ocupa vários processos em laço de CPU: o container esgota a cota de 0,5 CPU em todo período e o kernel o estrangula (cpu.stat nr_throttled). O relatorios fica lento para o probe externo (blackbox), enquanto o p95 medido no servidor continua baixo: a fila é antes do handler. O load e o top mostram a máquina inteira.

- Injetado: 2026-12-23 18:58:49 · Desfeito: 2026-12-23 19:03:41 por você

---

# Postmortem — INC-16: relatorios não responde (health pelo HTTPS ou coleta de métricas)

## Resumo

Um reindexador em lote deixado rodando com dezenas de processos em laço esgotou a cota de 0,5 CPU do app-legado; o kernel estrangulou o container e o relatorios ficou lento a ponto de o probe e a coleta de métricas expirarem.

## Impacto

- Janela: 2026-12-23 19:01:21 a 2026-12-23 19:05:56 (4 min 35 s)
- Requisições com 5xx na borda: 0 de 1974 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 36 s · MTTR: 4 min 35 s

## Linha do tempo

- 19:01:25 — alertmanager: alerta.disparou RelatoriosFora
- 19:01:26 — alertmanager: alerta.disparou RelatoriosFora
- 19:01:26 — alertmanager: incidente.abrir INC-16
- 19:02:02 — você (Rota): incidente.reconhecer INC-16
- 19:03:08 — alertmanager: alerta.disparou RelatoriosLento
- 19:03:30 — sre@app-legado: servidor.sudo app-legado: /usr/bin/pkill -f '^/usr/bin/python3 /usr/local/sbin/reindexador'
- 19:03:33 — você (Rota): incidente.mitigar INC-16 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosFora, RelatoriosFora, RelatoriosLento))
- 19:03:39 — alertmanager: alerta.resolveu RelatoriosFora
- 19:03:39 — alertmanager: alerta.resolveu RelatoriosFora
- 19:03:54 — você (Rota): incidente.mitigar INC-16 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:04:15 — você (Rota): incidente.mitigar INC-16 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:04:35 — você (Rota): incidente.mitigar INC-16
- 19:04:36 — você (Rota): incidente.resolver INC-16 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:04:56 — você (Rota): incidente.resolver INC-16 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:05:16 — alertmanager: alerta.disparou CPUEstrangulada
- 19:05:16 — você (Rota): incidente.resolver INC-16 (recusado: ainda há alertas vinculados disparando: RelatoriosLento, CPUEstrangulada)
- 19:05:21 — alertmanager: alerta.resolveu RelatoriosLento
- 19:05:36 — você (Rota): incidente.resolver INC-16 (recusado: ainda há alertas vinculados disparando: CPUEstrangulada)
- 19:05:43 — rota (reconciliação): alerta.resolveu CPUEstrangulada
- 19:05:56 — você (Rota): incidente.resolver INC-16

## Causa raiz

CPU estrangulada: os processos do reindexador consumiram a cota do cgroup (cpu.max 0,5 CPU) em todo período e o kernel aplicou throttling (cpu.stat nr_throttled subindo); as requisições do relatorios ficaram na fila antes do handler, por isso o probe ficou lento e o p95 do servidor não.

## Gatilho

reindexador iniciado em lote com muitos trabalhadores.

## Detecção

Alerta RelatoriosFora (probe e scrape expirando) abriu o incidente; RelatoriosLento e CPUEstrangulada vieram em seguida.

## O que funcionou

cpu.stat mostrou nr_throttled; pkill ancorado no caminho do script encerrou todos os trabalhadores.

## O que não funcionou

top e load mostram a máquina inteira (88% ocioso) e não o cgroup; o SSH levou quase um minuto por comando.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Rodar o reindexador fora do horário com nice e limite de trabalhadores | sre | 2027-01-15 |
