# relatorios sem conseguir falar com o banco

- Incidente: INC-11 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 13:55:06 · Resolvido: 2026-12-23 13:55:56
- MTTA: 0 min 09 s (meta 5 min) · MTTR: 0 min 50 s (meta 30 min)
- Impacto: 0 de 251 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 09 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/cp /var/lib/caos/resolv.conf.orig /etc/resolv.conf às 13:55:34 |
| 4 | MTTR dentro da meta | aprovado | MTTR 0 min 50 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): DNS quebrado no app-legado

o /etc/resolv.conf do app-legado aponta para 10.255.255.1, um servidor que não existe: o nome notificacoes-db não resolve e o relatorios fica sem banco.

- Injetado: 2026-12-23 13:52:51 · Desfeito: 2026-12-23 13:55:33 por você

---

# Postmortem — INC-11: relatorios sem conseguir falar com o banco

## Resumo

O app-legado deixou de resolver nomes: /etc/resolv.conf apontava para um servidor DNS inexistente. O relatorios não achava o notificacoes-db e respondia erro no resumo.

## Impacto

- Janela: 2026-12-23 13:55:06 a 2026-12-23 13:55:56 (1 min 00 s)
- Requisições com 5xx na borda: 0 de 251 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 09 s · MTTR: 0 min 50 s

## Linha do tempo

- 13:55:14 — alertmanager: alerta.disparou RelatoriosSemBanco
- 13:55:14 — alertmanager: incidente.abrir INC-11
- 13:55:23 — você (Rota): incidente.reconhecer INC-11
- 13:55:34 — sre@app-legado: servidor.sudo app-legado: /usr/bin/cp /var/lib/caos/resolv.conf.orig /etc/resolv.conf
- 13:55:35 — você (Rota): incidente.mitigar INC-11 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosSemBanco))
- 13:55:49 — rota (reconciliação): alerta.resolveu RelatoriosSemBanco
- 13:55:56 — você (Rota): incidente.mitigar INC-11
- 13:55:56 — você (Rota): incidente.resolver INC-11

## Causa raiz

Uma alteração manual trocou o nameserver de /etc/resolv.conf por 10.255.255.1, sem gestão de configuração nem revisão.

## Gatilho

Edição de /etc/resolv.conf no servidor.

## Detecção

RelatoriosSemBanco abriu o INC-11 às 13:55; reconhecido em segundos.

## O que funcionou

getent hosts mostrou a falha de resolução; havia uma cópia do resolv.conf original para restaurar.

## O que não funcionou

Nada alertou sobre DNS em si; o sintoma apareceu como falha de banco.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Gerenciar /etc/resolv.conf por configuração versionada | você | 2027-01-06 |
| Probe de resolução DNS no blackbox | você | 2027-01-13 |
