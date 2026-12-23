# Postgres do serviço de notificações fora do ar

- Incidente: INC-4 · SEV2 · aberto por alerta
- Detectado: 2026-12-22 22:08:28 · Resolvido: 2026-12-22 22:09:36
- MTTA: 0 min 01 s (meta 5 min) · MTTR: 1 min 08 s (meta 30 min)
- Impacto: 27 de 294 requisições com 5xx (9.09%), 0.05% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 01 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | servico.restart notificacoes-db às 22:08:33 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 08 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Postgres do serviço de notificações parado

docker stop no notificacoes-db: a API falha ao gravar e o readiness cai.

- Injetado: 2026-12-22 22:06:58 · Desfeito: 2026-12-22 22:08:42 por você

---

# Postmortem — INC-4: Postgres do serviço de notificações fora do ar

## Resumo

O Postgres do serviço de notificações parou; o restart do banco restabeleceu o serviço.

## Impacto

- Janela: 2026-12-22 22:08:28 a 2026-12-22 22:09:36 (1 min 08 s)
- Requisições com 5xx na borda: 27 de 294 (9.09%)
- Orçamento de erro mensal consumido: 0.05%
- Severidade: SEV2 · MTTA: 0 min 01 s · MTTR: 1 min 08 s

## Linha do tempo

- 22:08:31 — alertmanager: alerta.disparou PostgresFora
- 22:08:31 — alertmanager: incidente.abrir INC-4
- 22:08:32 — sre@bastion: incidente.reconhecer INC-4
- 22:08:33 — sre@bastion: servico.restart notificacoes-db
- 22:08:48 — sre@bastion: incidente.mitigar INC-4
- 22:08:49 — sre@bastion: incidente.resolver INC-4 (recusado: ainda há alertas vinculados disparando: PostgresFora)
- 22:09:05 — sre@bastion: incidente.resolver INC-4 (recusado: ainda há alertas vinculados disparando: PostgresFora)
- 22:09:20 — sre@bastion: incidente.resolver INC-4 (recusado: ainda há alertas vinculados disparando: PostgresFora)
- 22:09:27 — rota (reconciliação): alerta.resolveu PostgresFora
- 22:09:36 — sre@bastion: incidente.resolver INC-4

## Causa raiz

Container do banco parado.

## Gatilho

Parada do container notificacoes-db.

## Detecção

PostgresFora abriu o incidente SEV2.

## O que funcionou

Alerta específico e runbook apontaram direto o banco.

## O que não funcionou

Nada relevante.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Healthcheck com restart automático do banco | sre | 2027-01-15 |
