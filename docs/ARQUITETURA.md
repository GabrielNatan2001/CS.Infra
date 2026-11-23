# Diagrama de Arquitetura — Conexão Solidária

```mermaid
flowchart LR
  Client[Postman_Swagger] -->|:8081| Identity[CS.Identity_API]
  Client -->|:8082| Campaigns[CS.Campaigns_API]
  Identity --> PgId[(PostgreSQL_cs_identity)]
  Campaigns --> PgCamp[(PostgreSQL_cs_campaigns)]
  Campaigns -->|DoacaoRecebidaEvent| RMQ[(RabbitMQ)]
  RMQ --> Worker[CS.Donations_Worker]
  Worker --> PgCamp
  Identity --> Metrics["/metrics_/health"]
  Campaigns --> Metrics
  Metrics --> Prom[Prometheus]
  Prom --> Grafana[Grafana]
  Zabbix[Zabbix] --> Hosts[CPU_Memoria]
```

## Microsserviços

| Serviço | Responsabilidade | Porta local |
|---|---|---|
| CS.Identity | Cadastro de doador, login JWT, RBAC | 8081 |
| CS.Campaigns | Campanhas, painel público, intenção de doação | 8082 |
| CS.Donations | Worker que atualiza ValorTotalArrecadado | — |
| CS.Infra | Compose, K8s, observabilidade | — |
