[JIRA - HA-55 / https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-55](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-55)

El registro se atiende vía Apigee y se procesa en Perfiles (Cloud Run, ≥2 instancias). Autenticación valida identidad/roles antes de crear el cliente. La persistencia usa Cloud SQL; validaciones/lecturas pueden ir a la réplica para no bloquear escrituras. La disponibilidad proviene del desacoplo por microservicio, autoscaling y réplica multi-zona.
Visibles: Microservicios (Autenticación, Perfiles), API Gateway con auth/rate-limit, Cloud SQL primaria + réplica, VPC Access, LB.

```mermaid
flowchart LR
%% HA-55 — Registro de cliente institucional (Disponibilidad)

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_AUTH[Autenticacion MS ]
  direction TB
  AUTH_API[API Autenticacion]
  AUTH_ROLES[Roles]
end

subgraph MS_PERF[Perfiles MS — Cloud Run min 2]
  direction TB
  PERF_API[API Perfiles]
  PERF_GCLI[Gestionar clientes]
end

DB_REPLICA[Cloud SQL replica multizona]:::db
NOTE["Estilos, Patrones y Tacticas:<br/>• Microservicios en Cloud Run con min replicas<br/>• API Gateway con auth y rate limit<br/>• Cloud SQL con replica multizona<br/>"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|Validacion de identidad| AUTH_API
APIGW -->|Registro de cliente| PERF_API
PERF_API --> PERF_GCLI
PERF_API -->|escritura| DB_REPLICA

NOTE --- MS_PERF
```