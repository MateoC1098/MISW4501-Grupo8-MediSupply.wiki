# [JIRA - HA-23 — Consulta del estado de pedidos - Latencia](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-23)

La lectura del estado va al API GATEWAY → Pedidos (Cloud Run). El servicio responde desde caché (Memorystore/adapter) y usa Cloud SQL (fallback/refresh). El estado se mantiene fresco con eventos de Pub/Sub (asíncrono), evitando fan-out sincrónico.
Visibles: API Gateway, Pedidos con cache, Pub/Sub para actualizaciones, Cloud SQL privado, VPC Access.

```mermaid
flowchart LR
%% HA-23 — Consulta del estado de pedidos - Latencia

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef queue fill:#fff3e0,stroke:#e67e22,stroke-width:1px,stroke-dasharray:3 2;
classDef cache fill:#f0f4ff,stroke:#4c6ef5,stroke-width:1px;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_PED[Pedidos MS — Cloud Run]
  direction TB
  PED_API[API Pedidos]
  PED_MGR[Gestor orden]
  PED_CACHE[Adaptador cache]
end

PUBSUB[Google Pub Sub]:::queue
DB[Cloud SQL privado]:::db
REDIS[Memorystore Redis]:::cache

NOTE["Tacticas de latencia:<br/>• Cache Redis para lecturas<br/>• Event driven para mantener estado fresco<br/>• Cloud Run autoscaling"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|REST| PED_API
PED_API -->|Lectura | PED_CACHE
PED_CACHE -->|Cache| REDIS
PED_API -->|Fallback o refresh| DB

%% Actualizacion de estado por eventos
PUBSUB -.->|Eventos de actualizacion asincrono| PED_MGR

NOTE --- MS_PED
```