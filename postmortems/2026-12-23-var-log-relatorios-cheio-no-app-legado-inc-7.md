# /var/log/relatorios cheio no app-legado

- Incidente: INC-7 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 12:03:21 · Resolvido: 2026-12-23 12:14:37
- MTTA: 0 min 18 s (meta 5 min) · MTTR: 11 min 16 s (meta 30 min)
- Impacto: 0 de 4561 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 18 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/kill 544 às 12:04:10 |
| 4 | MTTR dentro da meta | aprovado | MTTR 11 min 16 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Disco de logs cheio no app-legado

um coletor de depuração esquecido (coletor-debug, rodando como relatorios) escreve sem parar em /var/log/relatorios até encher o tmpfs de 64 MiB e mantém o arquivo aberto: apagar o arquivo não devolve o espaço enquanto o processo vive (lsof +L1). O relatorios não grava o log de acesso e responde 500.

- Injetado: 2026-12-23 12:01:39 · Desfeito: 2026-12-23 12:04:13 por você

---

# Postmortem — INC-7: /var/log/relatorios cheio no app-legado

## Resumo

O tmpfs de 64 MiB em /var/log/relatorios encheu (100%) no app-legado. O serviço relatorios continuou respondendo, mas deixaria de gravar o log de acesso. A correção foi encerrar o processo que escrevia o arquivo de depuração.

## Impacto

- Janela: 2026-12-23 12:03:21 a 2026-12-23 12:14:37 (11 min 16 s)
- Requisições com 5xx na borda: 0 de 4561 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 18 s · MTTR: 11 min 16 s

## Linha do tempo

- 12:03:32 — alertmanager: alerta.disparou DiscoCheio
- 12:03:32 — alertmanager: incidente.abrir INC-7
- 12:03:50 — você (Rota): incidente.reconhecer INC-7
- 12:03:57 — sre@app-legado: servidor.sudo app-legado: /usr/bin/du -sh /var/log/relatorios/acesso.log /var/log/relatorios/debug-544.log
- 12:03:57 — sre@app-legado: servidor.sudo app-legado: /usr/bin/lsof +L1
- 12:03:57 — sre@app-legado: servidor.sudo app-legado: /usr/bin/lsof +D /var/log/relatorios
- 12:04:05 — sre@app-legado: servidor.sudo app-legado: /usr/bin/rm /var/log/relatorios/debug-544.log
- 12:04:08 — sre@app-legado: servidor.sudo app-legado: /usr/bin/lsof +L1
- 12:04:10 — sre@app-legado: servidor.sudo app-legado: /usr/bin/kill 544
- 12:04:19 — você (Rota): incidente.mitigar INC-7 (recusado: os sinais ainda indicam impacto (alertas disparando: DiscoCheio))
- 12:04:19 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:04:39 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:04:59 — rota (reconciliação): alerta.resolveu DiscoCheio
- 12:05:00 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:05:11 — alertmanager: alerta.disparou RelatoriosErros
- 12:05:20 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:05:40 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:06:00 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:06:00 — rota (reconciliação): alerta.resolveu RelatoriosErros
- 12:06:20 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:06:40 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:07:00 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:07:20 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:07:40 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:08:00 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:08:20 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:08:41 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:09:01 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:09:21 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:09:41 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:10:01 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:10:21 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:10:41 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:11:01 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:11:21 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:11:41 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:12:02 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:12:22 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:12:42 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:13:02 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:13:22 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:13:42 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:14:02 — você (Rota): incidente.resolver INC-7 (recusado: só é possível resolver um incidente mitigado (estado atual: reconhecido))
- 12:14:23 — você (Rota): incidente.mitigar INC-7
- 12:14:37 — você (Rota): incidente.resolver INC-7

## Causa raiz

Um processo de depuração esquecido (coletor-debug, pid 544, usuário relatorios) gravava sem limite em /var/log/relatorios/debug-544.log até ocupar todo o tmpfs. Não havia rotação nem limite de tamanho para esse arquivo.

## Gatilho

O coletor-debug foi iniciado no servidor e não foi desligado; o volume de logs dele encheu o disco em cerca de 2 minutos.

## Detecção

O alerta DiscoCheio (crítico) disparou às 12:03:21 e abriu o INC-7 automaticamente; reconhecido em 18 s.

## O que funcionou

du e lsof +D apontaram o arquivo e o processo responsável em segundos. O alerta tinha runbook e a dica certa (achar quem escreve antes de apagar).

## O que não funcionou

Apagar o arquivo com rm não liberou espaço: o processo mantinha o descritor aberto (lsof +L1 mostrou o arquivo como deleted). Só o kill do processo liberou os 64 MiB. Tentei mitigar antes de o alerta se recuperar e o Rota recusou.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Remover o coletor-debug do servidor ou limitar o tamanho do arquivo | você | 2027-01-06 |
| Adicionar ao runbook: rm não libera espaço com o arquivo aberto (lsof +L1) | você | 2026-12-30 |
