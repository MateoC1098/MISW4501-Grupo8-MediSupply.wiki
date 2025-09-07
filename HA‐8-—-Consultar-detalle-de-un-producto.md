# [HA-8 — Consultar detalle de un producto (PDV) (Latencia)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-8)

Desde el portal de trabajadores, el API GATEWAY enruta a Inventarios. Se sirve por caché y solo en cache-miss se consulta Cloud SQL por VPC Access. El patrón es idéntico al del cliente, garantizando consistencia de performance en PDV.
Visibles: API Gateway, Inventarios con cache, Memorystore, Cloud SQL privado, VPC Access.

```mermaid
flowchart LR
%% HA-8 — Consultar detalle de un producto - Latencia

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef cache fill:#f0f4ff,stroke:#4c6ef5,stroke-width:1px;

Staff[[Trabajador PDV]]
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

Staff -->|HTTPS app web| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|REST| INV_API
INV_API -->|Lectura| INV_CACHE
INV_CACHE -->|Cache| REDIS
INV_API -->|Consulta producto| INV_PROD
INV_PROD -->|Lectura| DB

```