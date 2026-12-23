# relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)

- Incidente: INC-18 · SEV2 · aberto por alerta
- Detectado: 2026-12-23 19:15:15 · Resolvido: 2026-12-23 19:18:47
- MTTA: 0 min 12 s (meta 5 min) · MTTR: 3 min 32 s (meta 30 min)
- Impacto: 0 de 570 requisições com 5xx (0.0%), 0.0% do orçamento mensal

## Avaliação: 6/6 (game day)

| # | Critério | Resultado | Explicação |
|---|---|---|---|
| 1 | Detectado por alerta | aprovado | aberto automaticamente pelo alerta |
| 2 | MTTA dentro da meta | aprovado | MTTA 0 min 12 s (meta: 5 min) |
| 3 | Mitigação na causa certa | aprovado | /usr/sbin/tc qdisc del dev eth0 root às 19:16:25 |
| 4 | MTTR dentro da meta | aprovado | MTTR 3 min 32 s (meta SEV2: 30 min) |
| 5 | Sem desfazer pelo sistema e sem desistência | aprovado | a causa foi removida por você |
| 6 | Postmortem completo | aprovado | todas as seções preenchidas e ações com dono e prazo |

## Cenário (revelação): Perda e atraso de pacotes no app-legado

uma regra tc netem em eth0 do app-legado (delay 300ms loss 10%) atrasa e perde pacotes: o TCP retransmite (ss -ti, nstat, tcpdump) e o relatorios fica lento para os clientes. O SSH continua usável, só mais lento.

- Injetado: 2026-12-23 19:11:29 · Desfeito: 2026-12-23 19:16:27 por você

---

# Postmortem — INC-18: relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)

## Resumo

Uma regra tc netem em eth0 do app-legado (delay 300 ms, perda 10%) atrasou e perdeu pacotes; o relatorios ficou lento para os clientes.

## Impacto

- Janela: 2026-12-23 19:15:15 a 2026-12-23 19:18:47 (3 min 32 s)
- Requisições com 5xx na borda: 0 de 570 (0.0%)
- Orçamento de erro mensal consumido: 0.0%
- Severidade: SEV2 · MTTA: 0 min 12 s · MTTR: 3 min 32 s

## Linha do tempo

- 19:15:21 — alertmanager: alerta.disparou RelatoriosLento
- 19:15:21 — alertmanager: incidente.abrir INC-18
- 19:15:33 — você (Rota): incidente.reconhecer INC-18
- 19:15:49 — sre@app-legado: servidor.sudo app-legado: /usr/bin/timeout 8 tcpdump -nn -i eth0 -c 300 'tcp port 5432'
- 19:16:12 — sre@app-legado: servidor.sudo app-legado: /usr/sbin/tc qdisc show dev eth0
- 19:16:12 — sre@app-legado: servidor.sudo app-legado: /usr/bin/timeout 10 tcpdump -nn -v -i eth0 'tcp port 5432'
- 19:16:18 — você (Rota): incidente.mitigar INC-18 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:16:25 — sre@app-legado: servidor.sudo app-legado: /usr/sbin/tc qdisc del dev eth0 root
- 19:16:25 — sre@app-legado: servidor.sudo app-legado: /usr/sbin/tc qdisc show dev eth0
- 19:16:43 — você (Rota): incidente.mitigar INC-18 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:17:04 — você (Rota): incidente.mitigar INC-18 (recusado: os sinais ainda indicam impacto (alertas disparando: RelatoriosLento))
- 19:17:24 — você (Rota): incidente.mitigar INC-18
- 19:17:26 — você (Rota): incidente.resolver INC-18 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:17:46 — você (Rota): incidente.resolver INC-18 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:18:06 — você (Rota): incidente.resolver INC-18 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:18:27 — você (Rota): incidente.resolver INC-18 (recusado: ainda há alertas vinculados disparando: RelatoriosLento)
- 19:18:41 — alertmanager: alerta.resolveu RelatoriosLento
- 19:18:47 — você (Rota): incidente.resolver INC-18

## Causa raiz

Perda e atraso de pacotes na rede: a regra netem (tc qdisc) em eth0 fez o TCP retransmitir (TcpRetransSegs subindo, retrans no ss -ti) e cada requisição, que abre conexão nova com o Postgres, pagou vários round trips com 300 ms de latência.

## Gatilho

Regra tc netem aplicada em eth0.

## Detecção

Alerta RelatoriosLento (crítico) abriu o incidente automaticamente.

## O que funcionou

sudo tc qdisc show revelou o netem; ss -ti, nstat e tcpdump mostraram retransmissões; tc qdisc del removeu a causa.

## O que não funcionou

tc não está no PATH do usuário sre: precisa de sudo. O SSH continuou usável, só mais lento.

## Ações

| Ação | Dono | Prazo |
|---|---|---|
| Auditar mudanças de qdisc e alertar em qdisc diferente do padrão | sre | 2027-01-15 |
