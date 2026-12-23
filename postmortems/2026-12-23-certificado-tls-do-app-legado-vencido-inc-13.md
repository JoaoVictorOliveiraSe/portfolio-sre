# Certificado TLS do app-legado vencido

- Incidente: INC-13 · SEV1 · aberto por alerta
- Detectado: 2026-12-23 13:59:06 · Resolvido: 2026-12-23 14:00:43
- MTTA: 0 min 13 s (meta 5 min) · MTTR: 1 min 37 s (meta 30 min)
- Impacto: 0 de 234 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 13 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/local/sbin/pki-interna emitir app-legado às 13:59:41 |
| 4 | MTTR dentro da meta | aprovado | MTTR 1 min 37 s (meta SEV1: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Certificado TLS vencido no app-legado

o nginx passou a servir um certificado da CA interna vencido ontem: todo cliente HTTPS que valida o certificado (blackbox, tráfego, curl do bastion) falha no handshake.

- Injetado: 2026-12-23 13:57:26 · Desfeito: 2026-12-23 13:59:41 por você

---

# Postmortem — INC-13: Certificado TLS do app-legado vencido

## Resumo

O certificado TLS do app-legado venceu e o HTTPS passou a falhar para os clientes que verificam a cadeia. Reemitido pela PKI interna em cerca de 1 minuto.

## Impacto

- Janela: 2026-12-23 13:59:06 a 2026-12-23 14:00:43 (1 min 37 s)
- Requisições com 5xx na borda: 0 de 234 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV1 · MTTA: 0 min 13 s · MTTR: 1 min 37 s

## Linha do tempo

- 13:59:19 — alertmanager: alerta.disparou CertificadoVencido
- 13:59:19 — alertmanager: incidente.abrir INC-13
- 13:59:32 — você (Rota): incidente.reconhecer INC-13
- 13:59:41 — sre@app-legado: servidor.sudo app-legado: /usr/local/sbin/pki-interna
- 13:59:41 — sre@app-legado: servidor.sudo app-legado: /usr/local/sbin/pki-interna emitir app-legado
- 13:59:41 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl restart nginx
- 13:59:41 — você (Rota): incidente.mitigar INC-13
- 13:59:42 — você (Rota): incidente.resolver INC-13 (recusado: ainda há alertas vinculados disparando: CertificadoVencido)
- 14:00:02 — você (Rota): incidente.resolver INC-13 (recusado: ainda há alertas vinculados disparando: CertificadoVencido)
- 14:00:23 — você (Rota): incidente.resolver INC-13 (recusado: ainda há alertas vinculados disparando: CertificadoVencido)
- 14:00:26 — alertmanager: alerta.resolveu CertificadoVencido
- 14:00:43 — você (Rota): incidente.resolver INC-13

## Causa raiz

A renovação do certificado é manual (pki-interna) e não havia lembrete nem renovação automática antes do vencimento.

## Gatilho

O certificado de 90 dias chegou ao fim da validade.

## Detecção

CertificadoVencido abriu o INC como SEV1 às 13:59, pelo probe sem verificação da cadeia que lê a validade.

## O que funcionou

openssl s_client mostrou o notAfter vencido; pki-interna emitir resolveu e recarregou o nginx.

## O que não funcionou

O alerta de aviso (vencendo em 7 dias) não teve dono para agir antes do vencimento.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Renovação automática do certificado por cron antes de 30 dias | você | 2027-01-06 |
| Rotear CertificadoVencendo para um dono | você | 2026-12-30 |
