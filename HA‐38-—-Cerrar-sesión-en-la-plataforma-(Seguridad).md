# [JIRA HA-38 — Cerrar sesión en la plataforma (Seguridad)](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-38)

El logout llega a Autenticación (Cloud Run, ≥2) vía API GATEWAY. El servicio ejecuta revocación/rotación de tokens y persiste el estado de sesión por VPC Access a Cloud SQL. Con esto, la invalidez del token se hace efectiva sin depender de otras capas, reduciendo el tiempo de exposición.
Visibles: API Gateway con auth/rate-limit, Autenticación (revocación), Cloud SQL privado, VPC Access.