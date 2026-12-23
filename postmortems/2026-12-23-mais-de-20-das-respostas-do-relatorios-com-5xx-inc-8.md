# Mais de 20% das respostas do relatorios com 5xx

- Incidente: INC-8 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 12:18:06 · Resolvido: 2026-12-23 12:21:17
- MTTA: 0 min 21 s (meta 5 min) · MTTR: 3 min 11 s (meta 30 min)
- Impacto: 0 de 487 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 21 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/bin/chmod 640 /srv/relatorios/dados/consultas.sql às 12:18:47 |
| 4 | MTTR dentro da meta | aprovado | MTTR 3 min 11 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Deploy com permissão errada no app-legado

um deploy deixou /srv/relatorios/dados com dono root e modo 700: o relatorios (usuário relatorios) não lê o arquivo de consultas e responde 500.

- Injetado: 2026-12-23 12:15:09 · Desfeito: 2026-12-23 12:18:43 por você

---

# Postmortem — INC-8: Mais de 20% das respostas do relatorios com 5xx

## Resumo

Depois de um deploy, o diretório /srv/relatorios/dados passou a pertencer a root com modo 700. O serviço relatorios (usuário relatorios) não conseguia ler consultas.sql e respondia 500 em /relatorios/resumo, enquanto /health seguia 200.

## Impacto

- Janela: 2026-12-23 12:18:06 a 2026-12-23 12:21:17 (3 min 11 s)
- Requisições com 5xx na borda: 0 de 487 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 21 s · MTTR: 3 min 11 s

## Linha do tempo

- 12:18:13 — alertmanager: alerta.disparou RelatoriosErros
- 12:18:13 — alertmanager: incidente.abrir INC-8
- 12:18:34 — você (Rota): incidente.reconhecer INC-8
- 12:18:41 — sre@app-legado: servidor.sudo app-legado: /usr/bin/tail -n 5 /var/log/relatorios/acesso.log
- 12:18:41 — sre@app-legado: servidor.sudo app-legado: /usr/bin/supervisorctl tail relatorios stderr
- 12:18:41 — sre@app-legado: servidor.sudo app-legado: /usr/bin/ls -la /srv/relatorios/dados/
- 12:18:47 — sre@app-legado: servidor.sudo app-legado: /usr/bin/chown -R relatorios:relatorios /srv/relatorios/dados
- 12:18:47 — sre@app-legado: servidor.sudo app-legado: /usr/bin/chmod 750 /srv/relatorios/dados
- 12:18:47 — sre@app-legado: servidor.sudo app-legado: /usr/bin/chmod 640 /srv/relatorios/dados/consultas.sql
- 12:18:55 — você (Rota): incidente.mitigar INC-8 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros))
- 12:19:16 — você (Rota): incidente.mitigar INC-8 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosErros))
- 12:19:36 — você (Rota): incidente.mitigar INC-8
- 12:19:36 — você (Rota): incidente.resolver INC-8 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 12:19:56 — você (Rota): incidente.resolver INC-8 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 12:20:16 — você (Rota): incidente.resolver INC-8 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 12:20:37 — você (Rota): incidente.resolver INC-8 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 12:20:57 — você (Rota): incidente.resolver INC-8 (recusado: ainda há alertas vinculados disparando: RelatoriosErros)
- 12:21:15 — rota (reconciliação): alerta.resolveu RelatoriosErros
- 12:21:17 — você (Rota): incidente.resolver INC-8

## Causa raiz

O passo de deploy copiou os arquivos como root e trocou dono e modo do diretório de dados; não há verificação de permissões depois do deploy.

## Gatilho

Deploy do relatorios com permissão errada em /srv/relatorios/dados.

## Detecção

O alerta RelatoriosErros (mais de 20% de 5xx) abriu o INC-8 às 12:18; o /health continuou 200, então só o alerta de erro pegou.

## O que funcionou

O log de acesso mostrou que só /relatorios/resumo falhava; ls -la com sudo mostrou dono root e modo 700 no diretório.

## O que não funcionou

O health check não cobre a leitura dos dados, então o serviço parecia saudável; o log de erro do supervisor não estava disponível.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Health check que lê consultas.sql | você | 2027-01-06 |
| Verificação de dono e modo no fim do deploy | você | 2027-01-06 |
