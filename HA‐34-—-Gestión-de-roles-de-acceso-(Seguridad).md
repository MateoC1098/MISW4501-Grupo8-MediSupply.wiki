# [JIRA - HA-34 — Gestión de roles de acceso (Seguridad)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-34)

El cliente entra por API GATEWAY, que exige credenciales/rol admin; luego Perfiles gestiona colaboradores/roles. Separar Autenticación y Perfiles (microservicios) permite gobernanza clara y despliegue independiente de políticas.
Visibles: API Gateway (auth/routing), Perfiles (Gestión de colaboradores), Autenticación, Cloud SQL privado, VPC Access.

```mermaid
flowchart TB
%% HA-34 — Gestion de roles de acceso - Seguridad

classDef cloud fill:#eef,stroke:#5B8DEF,stroke-width:1px;
classDef db fill:#e8f6e8,stroke:#2b8a3e,stroke-width:1px;
classDef note fill:#f7f7f7,stroke:#999,stroke-dasharray:2 2,color:#333;

Staff[[Cliente]]
EDGE[[Cloud Load Balancing + Cloud DNS]]:::cloud
APIGW[API Gateway]

subgraph MS_AUTH[Autenticacion MS]
  direction TB
  AUTH_API[API Autenticacion]
  AUTH_ROLES[Roles]
end

subgraph MS_PERF[Perfiles MS]
  direction TB
  PERF_API[API Perfiles]
  PERF_GCOL[Gestionar colaboradores]
end


NOTE["Estilos, Patrones y Tacticas:<br/>• Microservicio dedicado de perfiles<br/>• Control de acceso central en Gateway<br/>• Conectividad privada a datos"]:::note

Staff -->|HTTPS backoffice| EDGE
EDGE -->|HTTPS backoffice| APIGW
APIGW -->|Verifica rol admin| AUTH_API
APIGW -->|Mantencion de roles| PERF_API
PERF_API --> PERF_GCOL


NOTE --- MS_PERF
```