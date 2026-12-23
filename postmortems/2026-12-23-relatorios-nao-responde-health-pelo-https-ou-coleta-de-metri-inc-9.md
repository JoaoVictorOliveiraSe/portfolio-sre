# relatorios não responde (health pelo HTTPS ou coleta de métricas)

- Incidente: INC-9 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 12:23:51 · Resolvido: 2026-12-23 13:48:43
- MTTA: 0 min 14 s (meta 5 min) · MTTR: 84 min 52 s (meta 30 min)
- Impacto: 0 de 23672 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 3/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 14 s (meta: 5 min) |
| 3 | Mitigação na causa certa | reprovado | houve /usr/bin/supervisorctl start relatorios às 13:48:43, mas a causa não foi removida por você |
| 4 | MTTR dentro da meta | reprovado | MTTR 84 min 52 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | reprovado | o cenário foi desfeito pelo sistema (tempo máximo ou ambiente desligado) |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Porta 8080 ocupada no app-legado

um servidor de depuração (python3 -m http.server, como nobody) ficou na porta 8080; ao reiniciar, o relatorios falha no bind e o supervisord desiste (FATAL). O nginx responde 502.

- Injetado: 2026-12-23 12:21:39 · Desfeito: 2026-12-23 13:21:42 por sistema

---

# Postmortem — INC-9: relatorios não responde (health pelo HTTPS ou coleta de métricas)

## Resumo

O relatorios ficou fora (FATAL no supervisor) porque um servidor de depuração ocupava a porta 8080. O diagnóstico foi feito em minutos, mas a correção só foi aplicada depois que o sistema desfez o cenário (60 min).

## Impacto

- Janela: 2026-12-23 12:23:51 a 2026-12-23 13:48:43 (84 min 52 s)
- Requisições com 5xx na borda: 0 de 23672 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 14 s · MTTR: 84 min 52 s

## Linha do tempo

- 12:24:03 — alertmanager: alerta.disparou RelatoriosFora
- 12:24:03 — alertmanager: incidente.abrir INC-9
- 12:24:17 — você (Rota): incidente.reconhecer INC-9
- 12:24:23 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl status
- 12:24:23 — sre@app-legado: servidor.sudo app-legado: /usr/bin/ss -ltnp 'sport = :8080'
- 12:24:23 — sre@app-legado: servidor.sudo app-legado: /usr/bin/fuser -v 8080/tcp
- 12:25:09 — alertmanager: alerta.disparou RelatoriosFora
- 13:22:48 — rota (reconciliação): alerta.resolveu RelatoriosFora
- 13:22:48 — rota (reconciliação): alerta.resolveu RelatoriosFora
- 13:48:41 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill 4209
- 13:48:42 — você (Rota): incidente.mitigar INC-9
- 13:48:43 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl start relatorios
- 13:48:43 — você (Rota): incidente.resolver INC-9

## Causa raiz

Um servidor de depuração (servidor-depuracao, usuário nobody) foi deixado escutando em 0.0.0.0:8080; o relatorios não conseguia fazer bind e o supervisor desistiu após as tentativas (FATAL).

## Gatilho

Processo de depuração iniciado na porta do serviço.

## Detecção

RelatoriosFora abriu o INC-9 às 12:24; reconhecido em 14 s.

## O que funcionou

ss -ltnp e fuser -v mostraram o processo dono da porta (pid e usuário).

## O que não funcionou

A ação ficou parada por mais de uma hora entre o diagnóstico e a correção; o sistema desfez o cenário antes. O supervisor não tenta de novo depois de FATAL, então o serviço não volta sozinho quando a porta é liberada.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Não deixar diagnóstico concluído sem ação: registrar o próximo passo no incidente | você | 2026-12-30 |
| Alerta específico para programa em FATAL no supervisor | você | 2027-01-06 |
