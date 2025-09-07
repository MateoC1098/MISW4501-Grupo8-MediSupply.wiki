# [JIRA - HA-10 — Consultar detalle de producto (cliente) (Latencia)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-10)

El detalle de producto se atiende en Inventarios (Cloud Run), priorizando caché para lecturas de catálogo y usando Cloud SQL por VPC Access cuando sea necesario. Autoscaling y caché reducen latencia percibida desde clientes móviles.
Visibles: API Gateway, Inventarios con Adaptador cache, Memorystore, Cloud SQL privado, VPC Access.

```mermaid
flowchart LR
%% HA-10 — Consultar detalle de producto desde un cliente - Latencia

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef cache fill:#f0f4ff,stroke:#4c6ef5,stroke-width:1px;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_INV[Inventarios MS — Cloud Run]
  direction TB
  INV_API[API Inventario]
  INV_PROD[Producto]
  INV_CACHE[Adaptador cache]
end

REDIS[Memorystore Redis]:::cache
DB[Cloud SQL privado]:::db

NOTE["Tácticas de latencia:<br/>• Cache por producto<br/>• Autoscaling en Cloud Run<br/>• Acceso privado a datos"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|REST| INV_API
INV_API -->|Lectura| INV_CACHE
INV_CACHE -->|Cache| REDIS
INV_API -->|Fallback o refresh| DB

NOTE --- MS_INV

```