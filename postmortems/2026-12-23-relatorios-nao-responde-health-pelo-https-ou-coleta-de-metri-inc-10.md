# relatorios não responde (health pelo HTTPS ou coleta de métricas)

- Incidente: INC-10 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 13:51:21 · Resolvido: 2026-12-23 13:52:38
- MTTA: 0 min 13 s (meta 5 min) · MTTR: 1 min 17 s (meta 30 min)
- Impacto: 0 de 460 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 13 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/supervisorctl start relatorios às 13:51:47 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 17 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Porta 8080 ocupada no app-legado

um servidor de depuração (python3 -m http.server, como nobody) ficou na porta 8080; ao reiniciar, o relatorios falha no bind e o supervisord desiste (FATAL). O nginx responde 502.

- Injetado: 2026-12-23 13:49:07 · Desfeito: 2026-12-23 13:51:52 por você

---

# Postmortem — INC-10: relatorios não responde (health pelo HTTPS ou coleta de métricas)

## Resumo

O relatorios ficou fora (FATAL no supervisor) porque um servidor de depuração ocupava a porta 8080. Liberada a porta e reiniciado o serviço em cerca de 1 minuto.

## Impacto

- Janela: 2026-12-23 13:51:21 a 2026-12-23 13:52:38 (1 min 17 s)
- Requisições com 5xx na borda: 0 de 460 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 13 s · MTTR: 1 min 17 s

## Linha do tempo

- 13:51:32 — alertmanager: alerta.disparou RelatoriosFora
- 13:51:32 — alertmanager: incidente.abrir INC-10
- 13:51:45 — você (Rota): incidente.reconhecer INC-10
- 13:51:45 — sre@app-legado: servidor.sudo app-legado: /usr/bin/ss -ltnpH 'sport = :8080'
- 13:51:45 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill 18975
- 13:51:47 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl start relatorios
- 13:51:54 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl status relatorios
- 13:51:56 — você (Rota): incidente.mitigar INC-10
- 13:51:57 — você (Rota): incidente.resolver INC-10 (recusado: ainda há alertas vinculados disparando: RelatoriosFora)
- 13:52:18 — você (Rota): incidente.resolver INC-10 (recusado: ainda há alertas vinculados disparando: RelatoriosFora)
- 13:52:23 — rota (reconciliação): alerta.resolveu RelatoriosFora
- 13:52:38 — você (Rota): incidente.resolver INC-10

## Causa raiz

Um servidor de depuração (servidor-depuracao, usuário nobody) foi deixado escutando em 0.0.0.0:8080; o relatorios não conseguia fazer bind e o supervisor desistiu após as tentativas (FATAL).

## Gatilho

Processo de depuração iniciado na porta do serviço.

## Detecção

RelatoriosFora abriu o INC-10 às 13:51.

## O que funcionou

ss -ltnp e fuser -v mostraram o processo dono da porta (pid e usuário).

## O que não funcionou

O supervisor não tenta de novo depois de FATAL, então o serviço não volta sozinho quando a porta é liberada.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Não deixar diagnóstico concluído sem ação: registrar o próximo passo no incidente | você | 2026-12-30 |
| Alerta específico para programa em FATAL no supervisor | você | 2027-01-06 |
