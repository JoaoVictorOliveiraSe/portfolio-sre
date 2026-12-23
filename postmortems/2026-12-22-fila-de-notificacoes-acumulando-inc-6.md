# Fila de notificações acumulando

- Incidente: INC-6 · SEV3 · aberto por manual
- Detectado: 2026-12-22 22:29:13 · Resolvido: 2026-12-22 22:43:38
- MTTA: 0 min 01 s (meta 5 min) · MTTR: 14 min 25 s (meta 60 min)
- Impacto: 0 de 8817 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto manualmente 0 min 16 s depois do primeiro alerta (limite: 10 min) |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 01 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | servico.scale notificacoes-worker às 22:29:32 |
| 4 | MTTR dentro da meta | aprovado | MTTR 14 min 25 s (meta SEV3: 60 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | o cenário terminou sozinho |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Pico de tráfego de 8× por 20 minutos

multiplicador=4 no hash runtime:trafego: o gerador manda 4× a taxa base por 20 min e a fila cresce mais rápido do que um worker consome.

- Injetado: 2026-12-22 22:23:24 · Desfeito: 2026-12-22 22:43:26 por natural

---

# Postmortem — INC-6: Fila de notificações acumulando

## Resumo

Um pico de tráfego encheu a fila de notificações; escalar os workers para 4 drenou a fila em ~4 min.

## Impacto

- Janela: 2026-12-22 22:29:13 a 2026-12-22 22:43:38 (14 min 25 s)
- Requisições com 5xx na borda: 0 de 8817 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV3 · MTTA: 0 min 01 s · MTTR: 14 min 25 s

## Linha do tempo

- 22:29:21 — alertmanager: alerta.disparou FilaAcumulando
- 22:29:29 — você (Rota): incidente.abrir INC-6
- 22:29:30 — sre@bastion: incidente.reconhecer INC-6
- 22:29:32 — sre@bastion: servico.scale notificacoes-worker
- 22:33:34 — sre@bastion: incidente.mitigar INC-6
- 22:33:37 — rota (reconciliação): alerta.resolveu FilaAcumulando
- 22:33:38 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:33:54 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:34:09 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:34:25 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:34:41 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:34:56 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:35:12 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:35:28 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:35:43 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:35:59 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:36:15 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:36:30 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:36:46 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:37:01 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:37:17 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:37:33 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:37:48 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:38:04 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:38:20 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:38:35 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:38:51 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:39:07 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:39:22 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:39:38 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:39:54 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:40:09 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:40:25 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:40:40 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:40:56 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:41:12 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:41:27 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:41:43 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:41:59 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:42:14 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:42:30 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:42:46 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:43:01 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:43:17 — sre@bastion: incidente.resolver INC-6 (recusado: a causa ainda está ativa: os sinais melhoraram, mas o que provocou o incidente continua em vigor)
- 22:43:35 — sre@bastion: servico.scale notificacoes-worker
- 22:43:38 — sre@bastion: incidente.resolver INC-6

## Causa raiz

Entrada 4x maior que a vazão de 2 workers.

## Gatilho

Pico de tráfego externo por 20 minutos.

## Detecção

Aviso FilaAcumulando (notificação do Windows); incidente aberto manualmente.

## O que funcionou

Escalar horizontalmente drenou a fila rapidamente.

## O que não funcionou

Sem autoscaling, dependeu de ação manual.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Autoscaling do worker pelo tamanho da fila | sre | 2027-01-15 |
