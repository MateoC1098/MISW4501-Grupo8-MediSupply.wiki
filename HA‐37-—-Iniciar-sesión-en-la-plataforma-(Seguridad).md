# [JIRA - HA-37 — Iniciar sesión en la plataforma (Seguridad)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-37)

El login termina TLS en Load Balancer, pasa por API GATEWAY (rate-limit, validación de flujo), y Autenticación verifica credenciales y Roles. La información de sesión/usuario se accede por VPC Access a Cloud SQL. El patrón de borde seguro + servicio dedicado limita el blast-radius y estandariza controles.
Visibles: Load Balancer, API Gateway (auth/rate-limit), Autenticación/ Roles, VPC Access, Cloud SQL.

```mermaid
flowchart LR
%% HA-37 — Iniciar sesion en la plataforma - Seguridad

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

User[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_AUTH[Autenticacion MS — Cloud Run min 2]
  direction TB
  AUTH_API[API Autenticacion]
  AUTH_ROLES[Roles]
end

DB[Cloud SQL privado]:::db
VPCACC[Serverless VPC Access]

NOTE["Patrones y Tacticas:<br/>• Rate limit por IP o cliente<br/>• TLS terminacion en LB<br/>• Autenticacion en el borde"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|Login OAuth OIDC| AUTH_API
AUTH_API -->|Determina permisos| AUTH_ROLES
AUTH_API --> VPCACC
VPCACC -->|Validaciones y sesiones| DB

NOTE
```