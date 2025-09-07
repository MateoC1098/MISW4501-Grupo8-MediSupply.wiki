# [JIRA HA-38 — Cerrar sesión en la plataforma (Seguridad)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-38)

El logout llega a Autenticación (Cloud Run, ≥2) vía API GATEWAY. El servicio ejecuta revocación/rotación de tokens y persiste el estado de sesión por VPC Access a Cloud SQL. Con esto, la invalidez del token se hace efectiva sin depender de otras capas, reduciendo el tiempo de exposición.
Visibles: API Gateway con auth/rate-limit, Autenticación (revocación), Cloud SQL privado, VPC Access.

```mermaid
flowchart LR
%% HA-38 — Cerrar sesión en la plataforma (Seguridad)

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
  AUTH_REVOKE[Revocacion de tokens]
end

DB[Cloud SQL privado]:::db
VPCACC[Serverless VPC Access]

NOTE["Patrones y Tacticas:<br/>• Gateway con auth y rate limit<br/>• Tokens de corta vida y revocacion<br/>• Acceso a datos por red privada<br/>• Min instancias para evitar cold start"]:::note

User -->|HTTPS| EDGE
EDGE -->|HTTPS| APIGW
APIGW -->|Logout| AUTH_API
AUTH_API -->|Invalida refresh y rotacion| AUTH_REVOKE
AUTH_API --> VPCACC
VPCACC -->|Persiste revocaciones y sesiones| DB

NOTE --- MS_AUTH

```