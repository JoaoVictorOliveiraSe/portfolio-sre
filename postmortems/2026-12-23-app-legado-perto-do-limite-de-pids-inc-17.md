# app-legado perto do limite de PIDs

- Incidente: INC-17 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 19:09:15 · Resolvido: 2026-12-23 19:11:07
- MTTA: 0 min 09 s (meta 5 min) · MTTR: 1 min 52 s (meta 30 min)
- Impacto: 0 de 660 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 09 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/kill 7342 às 19:09:48 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 52 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Processos zumbis no app-legado

um exportador em lote com defeito (exportador-lote, como relatorios) cria um filho a cada 0,2 s e nunca chama wait: 400 filhos viram zumbis e gastam PIDs do limite de 512 do container. kill num zumbi não faz nada: quem recolhe é o pai (ou o PID 1, quando o pai morre).

- Injetado: 2026-12-23 19:06:17 · Desfeito: 2026-12-23 19:09:47 por você

---

# Postmortem — INC-17: app-legado perto do limite de PIDs

## Resumo

O exportador-lote com defeito criou 400 filhos sem chamar wait; os zumbis gastaram PIDs até perto do limite de 512 do container.

## Impacto

- Janela: 2026-12-23 19:09:15 a 2026-12-23 19:11:07 (1 min 52 s)
- Requisições com 5xx na borda: 0 de 660 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 09 s · MTTR: 1 min 52 s

## Linha do tempo

- 19:09:26 — alertmanager: alerta.disparou PIDsPertoDoLimite
- 19:09:26 — alertmanager: incidente.abrir INC-17
- 19:09:35 — você (Rota): incidente.reconhecer INC-17
- 19:09:43 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill -9 7344
- 19:09:45 — você (Rota): incidente.mitigar INC-17 (recusado: os sinais ainda indicam impacto (alertas disparando: ProcessosZumbis, PIDsPertoDoLimite))
- 19:09:48 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill 7342
- 19:10:05 — você (Rota): incidente.mitigar INC-17 (recusado: os sinais ainda indicam impacto (alertas disparando: ProcessosZumbis, PIDsPertoDoLimite))
- 19:10:25 — você (Rota): incidente.mitigar INC-17
- 19:10:26 — você (Rota): incidente.resolver INC-17 (recusado: ainda há alertas vinculados disparando: ProcessosZumbis, PIDsPertoDoLimite)
- 19:10:47 — você (Rota): incidente.resolver INC-17 (recusado: ainda há alertas vinculados disparando: ProcessosZumbis, PIDsPertoDoLimite)
- 19:10:48 — rota (reconciliação): alerta.resolveu ProcessosZumbis
- 19:10:48 — rota (reconciliação): alerta.resolveu PIDsPertoDoLimite
- 19:11:07 — você (Rota): incidente.resolver INC-17

## Causa raiz

Processos zumbis (defunct): o exportador nunca chamava wait nos filhos, que ficaram como zumbi ocupando entradas de PID; pids.current chegou a 429 de 512. Só o pai (ou o PID 1, quando o pai morre) recolhe um zumbi.

## Gatilho

Execução do exportador-lote com o defeito.

## Detecção

Alerta PIDsPertoDoLimite (crítico) abriu o incidente automaticamente.

## O que funcionou

ps com STAT Z e PPID apontou o pai; matar o pai fez o supervisord (PID 1) recolher os órfãos.

## O que não funcionou

kill -9 no zumbi não faz nada: ele já está morto.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Corrigir o exportador para chamar wait e alertar em zumbis por pai | sre | 2027-01-15 |
