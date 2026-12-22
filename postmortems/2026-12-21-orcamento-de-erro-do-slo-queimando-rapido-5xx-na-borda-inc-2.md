# Orçamento de erro do SLO queimando rápido (5xx na borda)

- Incidente: INC-2 · SEV1 · aberto por alerta
- Detectado: 2026-12-21 23:42:43 · Resolvido: 2026-12-21 23:49:43
- MTTA: 0 min 17 s (meta 5 min) · MTTR: 7 min 00 s (meta 30 min)
- Impacto: 62 de 978 requisições com 5xx (6.34%), 0.21% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 17 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | mudanca.reverter gateway às 23:43:07 |
| 4 | MTTR dentro da meta | aprovado | MTTR 7 min 00 s (meta SEV1: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Deploy automático com upstream errado no gateway

o pipeline trocou o upstream do gateway para notificacoes-api:8001 (porta onde nada escuta): a borda responde 502. O registro de mudança do pipeline mostra o diff.

- Injetado: 2026-12-21 23:38:24 · Desfeito: 2026-12-21 23:43:17 por você

---

# Postmortem — INC-2: Orçamento de erro do SLO queimando rápido (5xx na borda)

## Resumo

Um deploy automático apontou o upstream do gateway para um destino errado; a borda respondeu 502 até o rollback.

## Impacto

- Janela: 2026-12-21 23:42:43 a 2026-12-21 23:49:43 (7 min 00 s)
- Requisições com 5xx na borda: 62 de 978 (6.34%)
- Orçamento de erro mensal consumido: 0.21%
- Severidade: SEV1 · MTTA: 0 min 17 s · MTTR: 7 min 00 s

## Linha do tempo

- 23:42:49 — alertmanager: alerta.disparou SLOQueimaRapida
- 23:42:49 — alertmanager: incidente.abrir INC-2
- 23:43:06 — sre@bastion: incidente.reconhecer INC-2
- 23:43:06 — sre@bastion: incidente.mitigar INC-2 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:43:07 — sre@bastion: mudanca.reverter gateway
- 23:43:16 — sre@bastion: incidente.mitigar INC-2 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:43:16 — sre@bastion: incidente.resolver INC-2 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 23:43:38 — sre@bastion: incidente.mitigar INC-2 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:43:53 — sre@bastion: incidente.mitigar INC-2 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:44:09 — sre@bastion: incidente.mitigar INC-2
- 23:44:09 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:44:25 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:44:40 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:45:06 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:45:21 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:45:37 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:45:52 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:46:07 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:46:23 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:46:38 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:46:54 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:47:09 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:47:24 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:47:40 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:47:55 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:48:10 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:48:26 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:48:41 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:48:57 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:49:12 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:49:27 — sre@bastion: incidente.resolver INC-2 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:49:29 — alertmanager: alerta.resolveu SLOQueimaRapida
- 23:49:43 — sre@bastion: incidente.resolver INC-2

## Causa raiz

Configuração de upstream inválida publicada sem verificação de saúde pós-deploy.

## Gatilho

Mudança #3 (deploy automático do pipeline no gateway).

## Detecção

SLOQueimaRapida disparou e abriu o incidente SEV1.

## O que funcionou

Registro de mudanças deixou claro o que mudou; reverter pela CLI resolveu em segundos.

## O que não funcionou

A detecção levou ~4 min; um health check pós-deploy pegaria em segundos.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Verificação de saúde automática após cada deploy do gateway com rollback | sre | 2027-01-15 |
