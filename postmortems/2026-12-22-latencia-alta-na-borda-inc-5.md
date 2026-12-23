# Latência alta na borda

- Incidente: INC-5 · SEV3 · aberto por manual
- Detectado: 2026-12-22 22:23:08 · Resolvido: 2026-12-22 22:23:16
- MTTA: 0 min 07 s (meta 5 min) · MTTR: 0 min 08 s (meta 60 min)
- Impacto: 0 de 385 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 5/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | reprovado | aberto manualmente, sem alerta vinculado |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 07 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | runtime.set notificacoes às 22:13:04 |
| 4 | MTTR dentro da meta | aprovado | MTTR 0 min 08 s (meta SEV3: 60 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): API lenta por latência extra de runtime

latencia_extra_ms=1500 no hash runtime:notificacoes: cada chamada /v1/* espera 1500 ms antes de responder.

- Injetado: 2026-12-22 22:09:47 · Desfeito: 2026-12-22 22:13:14 por você

---

# Postmortem — INC-5: Latência alta na borda

## Resumo

A API ficou lenta (p95 acima de 1 s) por latência extra na configuração de runtime; o ajuste da configuração resolveu.

## Impacto

- Janela: 2026-12-22 22:23:08 a 2026-12-22 22:23:16 (1 min 00 s)
- Requisições com 5xx na borda: 0 de 385 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV3 · MTTA: 0 min 07 s · MTTR: 0 min 08 s

## Linha do tempo

- 22:23:08 — você (Rota): incidente.abrir INC-5
- 22:23:15 — sre@bastion: incidente.reconhecer INC-5
- 22:23:15 — sre@bastion: incidente.mitigar INC-5
- 22:23:16 — sre@bastion: incidente.resolver INC-5

## Causa raiz

latencia_extra_ms=1500 no runtime do serviço notificacoes.

## Gatilho

Alteração da configuração de runtime.

## Detecção

Aviso LatenciaP95Alta (notificação do Windows); incidente aberto manualmente.

## O que funcionou

plataforma runtime mostrou a latência injetada.

## O que não funcionou

Aviso não abre incidente: dependeu de abertura manual.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Avaliar alerta crítico de latência sustentada | sre | 2027-01-15 |
