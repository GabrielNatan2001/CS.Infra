# CS.Infra — Conexão Solidária

Orquestração da plataforma (Docker Compose + Kubernetes + Prometheus/Grafana + Zabbix).

## Repositórios

- https://github.com/GabrielNatan2001/CS.Identity
- https://github.com/GabrielNatan2001/CS.Campaigns
- https://github.com/GabrielNatan2001/CS.Donations
- https://github.com/GabrielNatan2001/CS.Infra

## Diagrama de arquitetura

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

| Serviço | Responsabilidade |
|---|---|
| CS.Identity | Cadastro de doador, login JWT, RBAC |
| CS.Campaigns | Campanhas, painel público, intenção de doação |
| CS.Donations | Worker que atualiza `ValorTotalArrecadado` |
| CS.Infra | Compose, K8s, observabilidade |

## Fluxo de doação (assíncrono)

```mermaid
sequenceDiagram
  participant Doador
  participant Campaigns as CS.Campaigns_API
  participant RMQ as RabbitMQ
  participant Worker as CS.Donations_Worker
  participant DB as PostgreSQL_cs_campaigns

  Doador->>Campaigns: POST /api/doacoes JWT
  Campaigns->>DB: cria doacao Pendente
  Campaigns->>RMQ: publica DoacaoRecebidaEvent
  Campaigns-->>Doador: 202 Accepted doacaoId
  Note over Campaigns: API NAO atualiza ValorTotalArrecadado
  RMQ->>Worker: consome fila
  Worker->>DB: incrementa ValorTotalArrecadado
  Worker->>DB: marca doacao Processada
  Doador->>Campaigns: GET /api/campanhas/ativas
  Campaigns->>DB: le campanhas Ativa
  Campaigns-->>Doador: titulo meta valorTotalArrecadado
```

## Pré-requisitos

- Docker Desktop (Compose v2+)
- (Opcional) Kubernetes habilitado no Docker Desktop + `kubectl`

## Subir com Docker Compose

Clone os 4 repositórios como pastas **irmãs**:

```text
hackathon/
  CS.Identity/
  CS.Campaigns/
  CS.Donations/
  CS.Infra/   ← você está aqui
```

```bash
cd CS.Infra
docker compose up -d --build
```

### URLs

| Serviço | URL |
|---|---|
| Identity API | http://localhost:8081 |
| Campaigns API | http://localhost:8082 |
| Swagger Identity | http://localhost:8081/swagger |
| Swagger Campaigns | http://localhost:8082/swagger |
| RabbitMQ UI | http://localhost:15672 (`admin`/`admin`) |
| Grafana | http://localhost:3000 (`admin`/`admin`) |
| Prometheus | http://localhost:9090 |
| Zabbix Web | http://localhost:8088 (`Admin`/`zabbix`) |

### Seeds

| Email | Senha | Role |
|---|---|---|
| gestor@ong.com | Teste@123 | GestorONG |
| doador@ong.com | Teste@123 | Doador |

### Fluxo de demonstração

```bash
# 1) Login gestor
curl -s -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"gestor@ong.com","senha":"Teste@123"}'

# 2) Criar campanha (use o token do gestor)
curl -s -X POST http://localhost:8082/api/campanhas \
  -H "Authorization: Bearer <TOKEN_GESTOR>" \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Natal Solidário","descricao":"Cestas","dataInicio":"2026-11-15T00:00:00Z","dataFim":"2026-12-24T23:59:59Z","metaFinanceira":50000,"status":"Ativa"}'

# 3) Login doador + doar
curl -s -X POST http://localhost:8081/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"doador@ong.com","senha":"Teste@123"}'

curl -s -X POST http://localhost:8082/api/doacoes \
  -H "Authorization: Bearer <TOKEN_DOADOR>" \
  -H "Content-Type: application/json" \
  -d '{"campanhaId":"<ID>","valorDoacao":100}'

# 4) Painel público
curl -s http://localhost:8082/api/campanhas/ativas
```

Abra o RabbitMQ Management e verifique a fila `donations.doacao-recebida-queue`.

## Kubernetes

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/postgres.yaml
kubectl apply -f k8s/rabbitmq.yaml
kubectl apply -f k8s/apps.yaml
kubectl apply -f k8s/observability.yaml
kubectl get pods -n conexao-solidaria
```

NodePorts: Identity `30081`, Campaigns `30082`, Grafana `30300`, Prometheus `30090`, RabbitMQ UI `31672`.

As imagens das apps vêm do **Docker Hub** (`gabrielnatan2001/cs-*-*:latest` / tag do commit) com `imagePullPolicy: Always`.

### Deploy automático após o CI

O pipeline de cada app (Identity / Campaigns / Donations), depois do push da imagem, tenta atualizar o Deployment no cluster (`kubectl set image` + rollout).

Para isso funcionar, cadastre o secret **`KUBE_CONFIG`** em cada repo (Settings → Secrets → Actions):

```bash
# No PC com acesso ao cluster (kubeconfig válido):
[Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\.kube\config"))
```

Cole o resultado em `KUBE_CONFIG`.

> **Importante:** o runner do GitHub Actions precisa **alcançar a API do Kubernetes**. Docker Desktop local na sua máquina **não** é acessível pela internet. Use um cluster público (AKS/EKS/GKE) ou um self-hosted runner na mesma rede do cluster.
>
> Sem `KUBE_CONFIG`, o job de deploy é pulado (CI continua verde) e você atualiza manualmente:
>
> ```bash
> kubectl rollout restart deployment/cs-identity-api -n conexao-solidaria
> kubectl rollout restart deployment/cs-campaigns-api -n conexao-solidaria
> kubectl rollout restart deployment/cs-donations-worker -n conexao-solidaria
> ```

## Documentação

- [Diagrama de arquitetura](docs/ARQUITETURA.md)
- [Justificativa dos bancos](docs/JUSTIFICATIVA_BANCOS.md) (PDF em `docs/JUSTIFICATIVA_BANCOS.pdf`)
