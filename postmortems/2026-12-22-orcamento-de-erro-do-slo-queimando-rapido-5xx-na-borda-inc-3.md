# Orçamento de erro do SLO queimando rápido (5xx na borda)

- Incidente: INC-3 · SEV1 · aberto por alerta
- Detectado: 2026-12-21 23:53:28 · Resolvido: 2026-12-22 22:06:40
- MTTA: 0 min 09 s (meta 5 min) · MTTR: 1333 min 12 s (meta 30 min)
- Impacto: 49 de 115008 requisições com 5xx (0.04%), 0.26% do orçamento mensal

## Avaliação: 5/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 09 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | runtime.reset notificacoes às 23:53:43 |
| 4 | MTTR dentro da meta | reprovado | MTTR 1333 min 12 s (meta SEV1: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): API devolvendo 5xx por configuração de runtime

taxa_erro_pct=50 no hash runtime:notificacoes: 50% das chamadas /v1/* respondem 500 com o log 'falha no processamento'.

- Injetado: 2026-12-21 23:50:03 · Desfeito: 2026-12-21 23:53:49 por você

---

# Postmortem — INC-3: Orçamento de erro do SLO queimando rápido (5xx na borda)

## Resumo

A API passou a devolver 5xx em metade das requisições por uma configuração de runtime; o reset da configuração encerrou o impacto.

## Impacto

- Janela: 2026-12-21 23:53:28 a 2026-12-22 22:06:40 (1333 min 12 s)
- Requisições com 5xx na borda: 49 de 115008 (0.04%)
- Orçamento de erro mensal consumido: 0.26%
- Severidade: SEV1 · MTTA: 0 min 09 s · MTTR: 1333 min 12 s

## Linha do tempo

- 23:53:33 — alertmanager: alerta.disparou SLOQueimaRapida
- 23:53:33 — alertmanager: incidente.abrir INC-3
- 23:53:42 — sre@bastion: incidente.reconhecer INC-3
- 23:53:43 — sre@bastion: runtime.reset notificacoes
- 23:53:59 — sre@bastion: incidente.mitigar INC-3 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:54:14 — sre@bastion: incidente.mitigar INC-3 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:54:30 — sre@bastion: incidente.mitigar INC-3 (recusado: os sinais ainda indicam impacto (alertas disparando: SLOQueimaRapida))
- 23:54:45 — sre@bastion: incidente.mitigar INC-3
- 23:54:46 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida)
- 23:54:56 — alertmanager: alerta.disparou SLOQueimaLenta
- 23:55:01 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:55:17 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:55:32 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:55:48 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:56:03 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:56:19 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:56:34 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:56:50 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:57:05 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:57:20 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:57:36 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:57:51 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:58:07 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:58:22 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:58:38 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:58:53 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaRapida, SLOQueimaLenta)
- 23:59:06 — alertmanager: alerta.resolveu SLOQueimaRapida
- 23:59:09 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 23:59:24 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 23:59:39 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 23:59:55 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:00:10 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:00:26 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:00:41 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:00:57 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:01:12 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:01:28 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:01:43 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:01:58 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:02:14 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:02:29 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:02:45 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:03:00 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:03:16 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:03:31 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:03:47 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:04:02 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:04:17 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:04:33 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:04:48 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:05:04 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:05:19 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:05:35 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:05:50 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:06:06 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:06:21 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:06:37 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:06:52 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:07:08 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:07:23 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:07:53 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:08:08 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:08:24 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:08:39 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:08:54 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:09:10 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:09:25 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:09:41 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:09:56 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:10:12 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:10:27 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 00:10:43 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 22:01:30 — sre@bastion: incidente.resolver INC-3 (recusado: ainda há alertas vinculados disparando: SLOQueimaLenta)
- 22:06:26 — rota (reconciliação): alerta.resolveu SLOQueimaLenta
- 22:06:40 — sre@bastion: incidente.resolver INC-3

## Causa raiz

taxa_erro_pct=50 na configuração de runtime do serviço notificacoes.

## Gatilho

Alteração da chave runtime:notificacoes no Redis.

## Detecção

SLOQueimaRapida abriu o incidente SEV1.

## O que funcionou

plataforma runtime notificacoes mostrou a configuração anômala; o reset mitigou em 1 min.

## O que não funcionou

O resolved do SLOQueimaLenta se perdeu com o Rota fora do ar e o incidente ficou preso até a reconciliação.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Auditoria de mudanças na configuração de runtime | sre | 2027-01-15 |
