# [HA-8 — Consultar detalle de un producto (PDV) (Latencia)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-8)

Desde el portal de trabajadores, el API GATEWAY enruta a Inventarios. Se sirve por caché y solo en cache-miss se consulta Cloud SQL por VPC Access. El patrón es idéntico al del cliente, garantizando consistencia de performance en PDV.
Visibles: API Gateway, Inventarios con cache, Memorystore, Cloud SQL privado, VPC Access.

```mermaid
@startuml
title HA-8 — Consultar detalle de un producto (Latencia)

actor "Trabajador PDV" as Staff
[API Gateway] as APIGW
package "Inventarios (MS) — Cloud Run" as MS_INV {
  [API Inventario] as INV_API
  [Producto] as INV_PROD
  [Adaptador cache] as INV_CACHE
}
rectangle "Memorystore (Redis)" as REDIS
database "Cloud SQL (privado)" as DB
cloud "Cloud Load Balancing + Cloud DNS" as EDGE

Staff --> EDGE : HTTPS (app web)
EDGE --> APIGW : HTTPS
APIGW --> INV_API : REST
INV_API --> INV_CACHE : Lectura
INV_CACHE --> REDIS : Cache
INV_API --> INV_PROD : Consulta producto
INV_PROD --> DB : Lectura

@enduml
```