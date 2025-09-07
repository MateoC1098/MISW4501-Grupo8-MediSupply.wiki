## HA-51 — Consulta de entregas programadas (Disponibilidad)

```mermaid
flowchart LR
%% HA-51 — Consulta de entregas programadas (Disponibilidad)

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef queue fill:#fff3e0,stroke:#e67e22,stroke-width:1px,stroke-dasharray:3 2;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User([Cliente])
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_PED[Pedidos  — Cloud Run - >=2 instancias ]
  direction TB
  PED_API[API Pedidos]
  PED_CACHE[Adaptador cache]
end

DB_REPLICA[(Cloud SQL )]:::db
PUBSUB([Google Pub/Sub]):::queue
NOTE["Estilos/Patrones/Tácticas:<br/>• Microservicios en Cloud Run con min. réplicas<br/>• Cache para lecturas de entregas<br/>• Conectividad privada a Cloud SQL<br/>• Réplica multi-zona para alta disponibilidad<br/>• LB + DNS gestionan entrada"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|REST| PED_API
PED_API -->|Lecturas| PED_CACHE
PED_API -->|Lecturas - escrituras| DB_REPLICA

%% Eventos que actualizan estados (no en el camino crítico de lectura)
PUBSUB -.->|Actualizaciones de estado - asíncrono | PED_API

NOTE --- MS_PED
```