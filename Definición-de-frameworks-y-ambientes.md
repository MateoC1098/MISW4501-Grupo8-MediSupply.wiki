# MediSupply – Technology Stack Overview

Este documento resume los frameworks, ambientes y herramientas seleccionadas para el desarrollo, pruebas y despliegue de la solución MediSupply.

---

## 1. Capas y Tecnologías

| Layer / Dominio       | Tecnología principal      | Propósito                                      | Notas clave |
|------------------------|---------------------------|------------------------------------------------|-------------|
| **Web Frontend**       | **Angular**              | SPA para backoffice y portal clientes          | i18n nativo, modular, Jest/Playwright para testing |
| **Mobile App**         | **Kotlin (Android nativo)** | App de fuerza de ventas y clientes           | Rendimiento nativo, Espresso/JUnit para pruebas |
| **API Backend**        | **NestJS (Node.js)**     | APIs REST y lógica de negocio                  | Arquitectura modular, DI, Jest |
| **Mensajería Async**   | **GCP Pub/Sub**          | Comunicación desacoplada y eventos             | Escalable, resiliente, nativo en GCP |
| **Base de Datos**      | **Cloud SQL (PostgreSQL)** | Persistencia relacional gestionada           | HA, backups automáticos, pooling |
| **Despliegue Backend** | **Cloud Run**            | Containers serverless                          | Autoescalado (0→N), menos ops que Kubernetes |
| **Hosting Web**        | **Nginx**                | Servir Angular + reverse proxy                 | Control de headers, caché, performance |
| **TLS/Certificados**   | **Let’s Encrypt**        | Certificados SSL/TLS                           | Renovación automática (certbot) |
| **Dominios/DNS**       | **GoDaddy**              | Gestión de dominio                             | Delegación DNS + soporte a TLS |
| **Static/Media**       | **Cloud Storage (+CDN)** | Assets estáticos y media                       | Bajo costo, baja latencia |
| **CI/CD**              | **Cloud Build + GitHub Actions** | Integración y despliegue continuo       | Pipelines con validación de calidad |
| **Testing Web**        | **Jest, Playwright**     | Unit y E2E web                                 | Cobertura unitaria + flujos críticos |
| **Testing Mobile**     | **JUnit, Espresso**      | Unit y E2E móvil                               | Validación de rutas, pedidos, visitas |
| **Testing Performance**| **k6**                   | Pruebas de carga y estrés                      | SLAs: ≤2s consultas, ≤1s localización |
| **Distribución móvil** | **Firebase App Distribution** | Entrega interna QA/UAT                     | Previo a Play Store |
| **Observabilidad**     | **Cloud Logging / Monitoring** | Métricas, logs, alertas                   | Trazabilidad, detección temprana |
| **Gestión de secretos**| **Secret Manager (GCP)** | Manejo de credenciales                         | Rotación segura |
| **Local Dev**          | **Docker Compose**       | Orquestación local                             | API + DB stub + Nginx |

---

## 2. Environments & Topology

| Entorno | Objetivo | Deploy | Datos |
|---------|----------|--------|-------|
| **Dev** | Desarrollo diario, integración temprana | Cloud Run + Cloud SQL (instancia pequeña) | Datos sintéticos |
| **Stage/UAT** | Validación negocio y performance | Cloud Run (stage), Cloud SQL HA, Pub/Sub | Datos enmascarados |
| **Prod** | Operación 24/7 | Cloud Run (multi-región), Cloud SQL HA, Pub/Sub | Datos reales + backups |

**Notas clave:**
- Angular puede servirse vía **Nginx** (Opción A) o **Cloud Storage + CDN** (Opción B).
- Nginx puede actuar como **reverse proxy** a Cloud Run.
- TLS gestionado con **Let’s Encrypt** en Nginx, o con certificados administrados en GCP.
- **GoDaddy** como registrador y gestión de DNS.

---

## 3. Estrategia de Pruebas

| Nivel | Tipo | Herramienta | Objetivo |
|-------|------|-------------|----------|
| **Unit** | Funcional | Jest (web/backend), JUnit (móvil) | Validar lógica aislada |
| **E2E** | Funcional | Playwright (web), Espresso (móvil) | Validar flujos críticos de usuario |
| **UI/UX** | Usabilidad | Heurísticas y exploratorias | Claridad, accesibilidad y consistencia |
| **Performance** | No Funcional | k6 | Validar SLAs (consultas ≤2s, tracking ≤500ms) |
| **UAT** | Negocio | Pruebas de aceptación | Confirmar cumplimiento de criterios de negocio |

---

## 4. Seguridad y Cumplimiento

- TLS end-to-end con **Let’s Encrypt** (o certificados GCP).  
- **IAM GCP** con principio de menor privilegio.  
- **Secret Manager** para credenciales y llaves.  
- **Nginx** configurado con headers de seguridad (HSTS, CSP, X-Frame-Options).  
- **Cloud Logging** con auditoría de operaciones sensibles.  
- MFA para usuarios administrativos.  

---

## 5. Operación y Escalabilidad

- **Cloud Run:** autoescalado por concurrencia; cold starts mitigados con instancias mínimas.  
- **Cloud SQL (PostgreSQL):** replicación HA, backups y pooling de conexiones.  
- **Pub/Sub:** desacoplamiento y retries automáticos en eventos críticos.  
- **Docker Compose:** entorno reproducible en local para desarrolladores.  

---

## 6. Flujo de Despliegue

1. Push a `main` → GitHub Actions ejecuta lint + unit tests.  
2. Cloud Build genera Docker image y ejecuta tests (Jest, Playwright, Espresso, k6).  
3. Deploy a **Cloud Run**.  
4. Angular servido en **Nginx** o **Cloud Storage + CDN**.  
5. Mobile App publicada en **Firebase App Distribution** (QA/UAT) → Play Store (prod).  

---

## 7. Diagrama de Arquitectura (alto nivel)

```mermaid
flowchart LR
  A[Usuarios Web y Movil] --> B[DNS/HTTPS Gateway]
  B --> C["Angular Frontend"]
  B --> D["Cloud Run - NestJS API"]
  D --> E[("Cloud SQL - PostgreSQL")]
  D --> F["Pub/Sub"]
  D --> G["Cloud Logging & Monitoring"]

  subgraph Local_Dev ["Local Dev"]
    H["Docker Compose: Nginx, API, Workers"]
  end
```

## 8. Riesgos y Mitigaciones

* Cold starts: configurar min instances en Cloud Run.

* Picos de tráfico: balanceados con Pub/Sub + autoescalado Cloud Run.

* TLS/renovación: automatizado con Let’s Encrypt o certificados GCP.

* Conexiones DB: usar pooling y retries; monitorear límites.