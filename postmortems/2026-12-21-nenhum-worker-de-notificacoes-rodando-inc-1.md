# Nenhum worker de notificações rodando

- Incidente: INC-1 · SEV2 · aberto por alerta
- Detectado: 2026-12-21 23:36:28 · Resolvido: 2026-12-21 23:37:52
- MTTA: 0 min 13 s (meta 5 min) · MTTR: 1 min 24 s (meta 30 min)
- Impacto: 0 de 514 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 13 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | servico.restart notificacoes-worker às 23:36:51 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 24 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Workers de notificação travados (pausados)

docker pause em todas as réplicas do notificacoes-worker: a fila para de andar e o Prometheus perde o alvo.

- Injetado: 2026-12-21 23:33:57 · Desfeito: 2026-12-21 23:37:02 por você

---

# Postmortem — INC-1: Nenhum worker de notificações rodando

## Resumo

Os workers de notificação pararam de consumir a fila; o alerta WorkerAusente disparou e o restart dos workers restabeleceu o consumo.

## Impacto

- Janela: 2026-12-21 23:36:28 a 2026-12-21 23:37:52 (1 min 24 s)
- Requisições com 5xx na borda: 0 de 514 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 13 s · MTTR: 1 min 24 s

## Linha do tempo

- 23:36:36 — alertmanager: alerta.disparou WorkerAusente
- 23:36:36 — alertmanager: incidente.abrir INC-1
- 23:36:48 — você (Rota): incidente.mitigar INC-1 (recusado: só é possível mitigar um incidente reconhecido (estado atual: aberto))
- 23:36:49 — sre@bastion: incidente.reconhecer INC-1
- 23:36:51 — sre@bastion: servico.restart notificacoes-worker
- 23:37:43 — alertmanager: alerta.resolveu WorkerAusente
- 23:37:51 — sre@bastion: incidente.resolver INC-1 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 23:37:52 — sre@bastion: incidente.mitigar INC-1
- 23:37:52 — sre@bastion: incidente.resolver INC-1

## Causa raiz

Os processos dos workers ficaram pausados (congelados) e não respondiam ao scrape nem consumiam a fila.

## Gatilho

Os containers do notificacoes-worker foram pausados.

## Detecção

Alerta WorkerAusente (absent(up{job=notificacoes-worker}) por 2 min), incidente aberto automaticamente.

## O que funcionou

Abertura automática do incidente e notificação; o restart pelo bastion resolveu em menos de 1 min.

## O que não funcionou

Tentei mitigar antes de reconhecer o incidente.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Alerta de worker sem consumo (fila parada) além do up | sre | 2027-01-15 |
