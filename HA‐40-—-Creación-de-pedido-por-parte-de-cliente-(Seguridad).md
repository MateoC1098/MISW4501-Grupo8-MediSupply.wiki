# [JIRA HA-40 - Creación de pedido por parte de cliente (Seguridad)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-40)

El flujo Crear Pedido está protegido en el borde por Apigee (TLS, rate-limit, verificación de token/rol). Ventas (Orquestador) consulta Inventarios (gRPC/REST) y registra el evento en Outbox para publicarlo a Pub/Sub; Pedidos consume y persiste por VPC Access a Cloud SQL sin exposición pública. Esto minimiza la superficie, mantiene principio de menor exposición y asegura propagación confiable del estado.
Visibles: API Gateway con controles, Orquestador (Ventas), Outbox → Pub/Sub, Pedidos consumidor, VPC Access, Cloud SQL privado.

```mermaid
flowchart LR
%% HA-40 — Creación de pedido por parte de cliente (Seguridad)

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef queue fill:#fff3e0,stroke:#e67e22,stroke-width:1px,stroke-dasharray:3 2;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_SALES[Ventas MS — Orquestador]
  direction TB
  SALES_API[API Ventas]
  SALES_OUT[Outbox]
end

subgraph MS_PED[Pedidos MS]
  direction TB
  PED_API[API Pedidos]
  PED_MGR[Gestor orden]
end

subgraph MS_INV[Inventarios MS]
  direction TB
  INV_API[API Inventario]
  INV_INV[Inventario]
end

subgraph MS_AUTH[Autenticación MS]
  direction TB
  AUTH_API[API Autenticación]
  AUTH_ROLES[Roles]
end

PUBSUB[Google Pub Sub]:::queue
DB[Cloud SQL privado]:::db

NOTE["Patrones y Tácticas de seguridad:<br/>• Borde autenticación y rate limit<br/>• Menor superficie servicios privados via VPC<br/>• Outbox y Pub Sub no expone DB"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|Validación token y rol| AUTH_API
APIGW -->|Crear pedido REST| SALES_API
SALES_API -->|Disponibilidad gRPC o REST| INV_API
SALES_API -->|Registro evento| SALES_OUT
SALES_OUT -->|Publica CrearOrden| PUBSUB
PUBSUB -->|Evento para procesar| PED_API
PED_MGR -->|Crea orden| DB

NOTE --- APIGW

```