# Portfólio SRE

Postmortems, registros de mudança e números de um plantão simulado de SRE: um lab em Docker onde falhas são injetadas ao acaso e a resposta segue o rito de uma escala real. Gerado automaticamente pelo Rota.

## O lab

```mermaid
flowchart LR
    trafego([gerador de tráfego]) --> borda[gateway Caddy]
    borda --> api[notificacoes-api]
    api --> fila[(Redis: fila)]
    fila --> worker[notificacoes-worker]
    api --> banco[(Postgres)]
    worker --> banco
    trafego -->|HTTPS, CA interna| nginx
    subgraph legado["app-legado (Debian, supervisord)"]
        nginx --> relatorios
    end
    relatorios -->|só leitura| banco
    bastion -->|ssh + sudo auditado| legado
    subgraph obs["observabilidade"]
        prometheus --> alertmanager
        blackbox[blackbox-exporter] --> nginx
        loki
        grafana
    end
    prometheus -.-> api
    prometheus -.-> legado
    alertmanager --> plantao[Rota: plantão e incidentes]
```

## SLOs

- **Disponibilidade:** 99,5% das requisições sem 5xx em 30 dias, medido na borda (orçamento de erro de 0,5%; alertas de queima rápida a 14,4× e lenta a 6×).
- **Latência do relatorios:** p95 até 1 s, medido no servidor (histograma) e no cliente (probe HTTPS do blackbox, média de 3 min até 1,5 s).
- **Resposta a incidentes:** MTTA até 5 min; MTTR até 30 min (SEV1 e SEV2) e 60 min (SEV3).

## Números (todo o período)

| Métrica | Valor |
|---|---|
| Incidentes resolvidos | 22 (SEV1: 5, SEV2: 15, SEV3: 2) |
| MTTA médio | 0 min 14 s |
| MTTR médio | 68 min 25 s |
| Cenários diferentes enfrentados | 19 |
| Média das avaliações | 96% |
| Postmortems finalizados | 21 |

## Como trabalho

- **Game days:** escolho um cenário (API com erro, banco fora, disco cheio, DNS quebrado, certificado vencido...) e treino a resposta com hora marcada.
- **Plantão com injeção aleatória:** num turno de 1 a 4 horas, uma falha é sorteada e injetada sem aviso; o alerta abre o incidente e o relógio do MTTA começa.
- **Postmortem sem culpados:** linha do tempo com cada ação (inclusive os comandos sudo no servidor), causa raiz, o que funcionou e ações com dono e prazo; a avaliação automática confere detecção, MTTA, MTTR e se a mitigação atacou a causa.
- **Gestão de mudanças:** toda mudança de configuração tem motivo, risco, plano de reversão e diff, e pode ser revertida.

## Postmortems

- [2026-12-24-postgres-do-servico-de-notificacoes-fora-do-ar-inc-21](postmortems/2026-12-24-postgres-do-servico-de-notificacoes-fora-do-ar-inc-21.md): Postgres do serviço de notificações fora do ar
- [2026-12-24-o-wal-nao-esta-chegando-ao-repositorio-de-backup-inc-22](postmortems/2026-12-24-o-wal-nao-esta-chegando-ao-repositorio-de-backup-inc-22.md): O WAL não está chegando ao repositório de backup
- [2026-12-24-mais-da-metade-das-notificacoes-sumiu-do-banco-inc-20](postmortems/2026-12-24-mais-da-metade-das-notificacoes-sumiu-do-banco-inc-20.md): Mais da metade das notificações sumiu do banco
- [2026-12-23-var-log-relatorios-cheio-no-app-legado-inc-7](postmortems/2026-12-23-var-log-relatorios-cheio-no-app-legado-inc-7.md): /var/log/relatorios cheio no app-legado
- [2026-12-23-relatorios-sem-conseguir-falar-com-o-banco-inc-11](postmortems/2026-12-23-relatorios-sem-conseguir-falar-com-o-banco-inc-11.md): relatorios sem conseguir falar com o banco
- [2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-9](postmortems/2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-9.md): relatorios não responde (health pelo HTTPS ou coleta de métricas)
- [2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-16](postmortems/2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-16.md): relatorios não responde (health pelo HTTPS ou coleta de métricas)
- [2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-10](postmortems/2026-12-23-relatorios-nao-responde-health-pelo-https-ou-coleta-de-metri-inc-10.md): relatorios não responde (health pelo HTTPS ou coleta de métricas)
- [2026-12-23-relatorios-lento-p95-acima-de-1-s-ou-probe-acima-de-1-5-s-inc-19](postmortems/2026-12-23-relatorios-lento-p95-acima-de-1-s-ou-probe-acima-de-1-5-s-inc-19.md): relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)
- [2026-12-23-relatorios-lento-p95-acima-de-1-s-ou-probe-acima-de-1-5-s-inc-18](postmortems/2026-12-23-relatorios-lento-p95-acima-de-1-s-ou-probe-acima-de-1-5-s-inc-18.md): relatorios lento (p95 acima de 1 s ou probe acima de 1,5 s)
- [2026-12-23-oom-killer-matou-processo-no-app-legado-inc-14](postmortems/2026-12-23-oom-killer-matou-processo-no-app-legado-inc-14.md): OOM killer matou processo no app-legado
- [2026-12-23-mais-de-20-das-respostas-do-relatorios-com-5xx-inc-8](postmortems/2026-12-23-mais-de-20-das-respostas-do-relatorios-com-5xx-inc-8.md): Mais de 20% das respostas do relatorios com 5xx
- [2026-12-23-inodes-esgotados-em-var-cache-relatorios-no-app-legado-inc-15](postmortems/2026-12-23-inodes-esgotados-em-var-cache-relatorios-no-app-legado-inc-15.md): Inodes esgotados em /var/cache/relatorios no app-legado
- [2026-12-23-certificado-tls-do-app-legado-vencido-inc-13](postmortems/2026-12-23-certificado-tls-do-app-legado-vencido-inc-13.md): Certificado TLS do app-legado vencido
- [2026-12-23-app-legado-perto-do-limite-de-pids-inc-17](postmortems/2026-12-23-app-legado-perto-do-limite-de-pids-inc-17.md): app-legado perto do limite de PIDs
- [2026-12-22-postgres-do-servico-de-notificacoes-fora-do-ar-inc-4](postmortems/2026-12-22-postgres-do-servico-de-notificacoes-fora-do-ar-inc-4.md): Postgres do serviço de notificações fora do ar
- [2026-12-22-orcamento-de-erro-do-slo-queimando-rapido-5xx-na-borda-inc-3](postmortems/2026-12-22-orcamento-de-erro-do-slo-queimando-rapido-5xx-na-borda-inc-3.md): Orçamento de erro do SLO queimando rápido (5xx na borda)
- [2026-12-22-latencia-alta-na-borda-inc-5](postmortems/2026-12-22-latencia-alta-na-borda-inc-5.md): Latência alta na borda
- [2026-12-22-fila-de-notificacoes-acumulando-inc-6](postmortems/2026-12-22-fila-de-notificacoes-acumulando-inc-6.md): Fila de notificações acumulando
- [2026-12-21-orcamento-de-erro-do-slo-queimando-rapido-5xx-na-borda-inc-2](postmortems/2026-12-21-orcamento-de-erro-do-slo-queimando-rapido-5xx-na-borda-inc-2.md): Orçamento de erro do SLO queimando rápido (5xx na borda)
- [2026-12-21-nenhum-worker-de-notificacoes-rodando-inc-1](postmortems/2026-12-21-nenhum-worker-de-notificacoes-rodando-inc-1.md): Nenhum worker de notificações rodando

## Mudanças

- [2026-12-24-9](mudancas/2026-12-24-9.md): Mudança #9: prometheus (aplicar)
- [2026-12-24-10](mudancas/2026-12-24-10.md): Mudança #10: alertmanager (aplicar)
- [2026-12-23-8](mudancas/2026-12-23-8.md): Mudança #8: alertmanager (aplicar)
- [2026-12-23-7](mudancas/2026-12-23-7.md): Mudança #7: prometheus (aplicar)
- [2026-12-23-6](mudancas/2026-12-23-6.md): Mudança #6: alertmanager (aplicar)
- [2026-12-23-5](mudancas/2026-12-23-5.md): Mudança #5: prometheus (aplicar)
- [2026-12-21-4](mudancas/2026-12-21-4.md): Mudança #4: gateway (reverter)
- [2026-12-21-3](mudancas/2026-12-21-3.md): Mudança #3: gateway (deploy)
- [2026-12-21-2](mudancas/2026-12-21-2.md): Mudança #2: gateway (aplicar)
- [2026-12-21-1](mudancas/2026-12-21-1.md): Mudança #1: gateway (aplicar)

## Ensaios de DR

- [2026-12-24-1](ensaios-dr/2026-12-24-1.md): Ensaio de DR #1 — aprovado
