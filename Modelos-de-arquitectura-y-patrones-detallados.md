# Modelo de contexto

```mermaid
flowchart TB
  %% ===== Estilos =====
  classDef box fill:#f9f9ff,stroke:#335,stroke-width:1px,color:#111;
  classDef ext fill:#eef7ff,stroke:#1c6dd0,color:#0b3d91;
  classDef actor fill:#fff,stroke:#777,stroke-dasharray: 3 2;
  classDef bus fill:#f5f0ff,stroke:#6c71c4,color:#333;
  classDef note fill:#fff,stroke:#bbb,stroke-dasharray: 5 3,color:#333;

  %% ===== Actores =====
  subgraph ACTORES[Actores]
    Cliente[Cliente]:::actor
    Fuerza[Fuerza de Ventas]:::actor
    Trabajador[Backoffice]:::actor
  end

  %% ===== Sistema MediSupply =====
  subgraph MEDISUPPLY[Sistema MediSupply]
    APIGW[API Gateway]:::box
    subgraph CORE[Servicios de Negocio - Cloud Run]
      Auth[Autenticación]:::box
      Profiles[Perfiles]:::box
      Sales[Ventas - Orquestador]:::box
      Orders[Pedidos]:::box
      Inventory[Inventarios]:::box
    end
    EventBus[Mensajería — Google Pub/Sub]:::bus
  end

  %% ===== Sistemas externos =====
  subgraph EXTERNOS[Sistemas Externos]
    Reg[Regulatorio]:::ext
    Acc[Contable y Bancario]:::ext
    Geo[Geolocalización]:::ext
  end

  %% ===== Relaciones de actores =====
  Cliente -->|Consulta pedidos / entregas| APIGW
  Fuerza -->|Registra visitas / pedidos| APIGW
  Trabajador -->|Gestiona pedidos| APIGW

  %% ===== Flujo interno =====
  APIGW --> Auth
  APIGW --> Profiles
  APIGW --> Sales
  APIGW --> Orders
  APIGW --> Inventory

  Sales -- Publica eventos --> EventBus
  EventBus -- Activa procesos asíncronos --> Orders
  EventBus -- Actualizaciones de dominio --> Inventory

  %% ===== Integraciones externas =====
  Inventory -->|Reportes| Reg
  Orders -->|Liquidación / Conciliación| Acc
  Orders -->|Cálculo de rutas| Geo

  %% ===== Nota de despliegue =====
  NoteGCP[Despliegue en GCP  Cloud Run - servicios - Cloud Load Balancing   Pub/Sub - mensajería]:::note
  APIGW -. Referencia .- NoteGCP
```
<img alt="image" src="https://github.com/user-attachments/assets/82c0b8ab-f9a9-4b2a-b13f-e1111e269bf3" />


***
# Modelo de dominio
<!-- ![Modelo de dominio (2)](https://github.com/user-attachments/assets/9a4e3cd9-b2fd-4707-ae7d-7a4ee3553faa) -->
```mermaid
classDiagram
    %% ===== Personas y cuentas =====
    class Usuario {
      +id: UUID
      +email: string
      +passwordHash: string
      +rol: string
      +autenticar()
    }

    class Rol {
      +id: UUID
      +nombre: string
      +descripcion: string
    }

    class Permiso {
      +id: UUID
      +codigo: string
      +descripcion: string
    }

    class Administrador {
      +desactivarUsuario()
      +cambiarRol()
      +editarUsuario()
    }

    class Auditoria {
      +id: UUID
      +actorId: UUID
      +accion: string
      +ubicacionActor: string
      +timestamp: datetime
    }

    class EncargadoInventario {
      +gestionarInventario()
      +asignarLote()
      +generarAlertaStock()
      +coordinarEntrega()
    }

    %% ===== Geografía =====
    class Pais {
      +id: UUID
      +codigoISO: string
      +nombre: string
      +moneda: string
      +simboloMoneda: string
      +zonaHoraria: string
      +idiomaOficial: string
      +reguladorSanitario: string
    }

    %% ===== Clientes y ventas =====
    class Cliente {
      +id: UUID
      +nombre: string
      +tipoInstitucion: string
      +clasificacion: string
      +responsableContacto: string
    }

    class Vendedor {
      +id: UUID
      +nombre: string
      +territorio: string
      +programarRutaVisitas()
      +registrarVisita()
      +registrarPedido()
    }

    class Visita {
      +id: UUID
      +fecha: date
      +estado: VisitaEstado
      +comentarios: string
      +geolocalizacion: string
      +registrarEvidencia()
    }

    class VisitaEstado {
      <<enumeration>>
      PROGRAMADA
      REALIZADA
      CANCELADA
      REPROGRAMADA
    }

    %% ===== Proveedores / Productos =====
    class Proveedor {
      +id: UUID
      +nombre: string
      +contacto: string
    }

    class ProductoGlobal {
      <<abstract>>
      +id: UUID
      +sku: string
      +nombre: string
      +descripcion: string
    }

    class Medicamento {
      +formaFarmaceutica: string
      +concentracion: string
      +principioActivo: string
    }

    class InsumoMedico {
      +material: string
      +esteril: boolean
      +usoUnico: boolean
    }

    class EquipoMedico {
      +marca: string
      +modelo: string
      +vidaUtil: int
      +requiereMantenimiento: boolean
    }

    class ProductoRegional {
      +id: UUID
      +precio: float
      +moneda: string
      +disponible: boolean
      +estadoRegistroSanitario: string
    }

    class Regulacion {
      +id: UUID
      +nombre: string
      +descripcion: string
      +tipoNorma: string
    }

    class CondicionAlmacenamiento {
      +id: UUID
      +temperaturaMin: float
      +temperaturaMax: float
      +humedadMin: float
      +humedadMax: float
      +otrasCondiciones: string
    }

    class Lote {
      +id: UUID
      +numero: string
      +fechaVencimiento: date
      +cantidadDisponible: int
      +estado: string
    }

    class Bodega {
      +id: UUID
      +nombre: string
      +ubicacion: string
      +capacidad: int
      +responsable: string
    }

    class Inventario {
      +id: UUID
      +cantidadDisponible: int
      +reservado: int
      +puntoReorden: int
      +fechaUltimoMovimiento: date
    }

    %% ===== Órdenes y logística =====
    class Pedido {
      +id: UUID
      +fecha: date
      +estado: PedidoEstado
      +prioridad: string
      +tipoPago: string
      +observaciones: string
      +registrarEntrega()
      +registrarDevolucion()
      +consultarEstado()
    }

    class PedidoEstado {
      <<enumeration>>
      CREADO
      EN_PROCESO
      COMPLETADO
      CANCELADO
    }

    class ItemPedido {
      +id: UUID
      +cantidad: int
      +precioUnitario: float
      +descuentoAplicado: float
      +loteAsignado: UUID
    }

    class Direccion {
      +id: UUID
      +alias: string
      +linea1: string
      +ciudad: string
      +estadoProvincia: string
      +codigoPostal: string
      +lat: float
      +lon: float
      +esPrincipal: boolean
    }

    class Entrega {
      +id: UUID
      +estado: EntregaEstado
      +fechaEstimada: date
      +fechaEntrega: date
      +evidenciaFotografica: string[]
      +firmaDigital: string
    }

    class EntregaEstado {
      <<enumeration>>
      PROGRAMADA
      EN_RUTA
      ENTREGADA
      FALLIDA
      DEVUELTA
    }

    class Ruta {
      +id: UUID
      +codigo: string
      +fecha: date
      +estado: string
      +tiempoEstimado: float
      +distanciaTotal: float
    }

    class Ubicacion {
      +id: UUID
      +lat: float
      +lon: float
      +timestamp: datetime
    }

    class Vehiculo {
      +id: UUID
      +placa: string
      +tipo: string
      +capacidadVolumen: float
      +capacidadPeso: float
      +cadenaFrio: boolean
      +ubicacionActual: Ubicacion
    }

    %% ===== Herencias =====
    Usuario <|-- Cliente
    Usuario <|-- Vendedor
    Usuario <|-- Administrador
    Usuario <|-- EncargadoInventario

    ProductoGlobal <|-- Medicamento
    ProductoGlobal <|-- InsumoMedico
    ProductoGlobal <|-- EquipoMedico

    %% ===== Relaciones =====
    Usuario "1" -- "0..*" Auditoria : registra
    Usuario "0..*" -- "0..*" Rol
    Rol "0..*" -- "0..*" Permiso

    Proveedor "1" -- "0..*" ProductoGlobal : suministra
    ProductoGlobal "1" -- "0..*" ProductoRegional : variante
    ProductoRegional "1" -- "0..*" Regulacion : cumple
    ProductoRegional "1" -- "0..*" Lote : tiene
    ProductoRegional "1" -- "1" CondicionAlmacenamiento : requiere
    ProductoRegional "1" -- "0..*" Inventario : stock
    Bodega "1" -- "0..*" Inventario : gestiona

    Cliente "1" -- "0..*" Pedido : realiza
    Pedido "1" -- "1..*" ItemPedido : contiene
    ItemPedido "1" -- "1" ProductoRegional : referencia
    Pedido "1" -- "1" Entrega : tiene
    Entrega "1" -- "1" Direccion : entrega_en

    Vendedor o-- Cliente : atiende
    Vendedor -- Visita : realiza
    Visita *-- Cliente : asociada_a
    Visita -- Pedido : puede_generar

    Entrega "0..*" -- "1" Ruta : sigue
    Ruta "0..*" -- "0..*" Ubicacion : trayectoria
    Ruta "0..*" -- "1" Vehiculo : usa

    Pedido --> PedidoEstado
    Visita --> VisitaEstado
    Entrega --> EntregaEstado

    %% ===== Relaciones con Pais =====
    Pais "1" -- "0..*" Cliente : pertenece_a
    Pais "1" -- "0..*" Vendedor : trabaja_en
    Pais "1" -- "0..*" ProductoRegional : regula
    Pais "1" -- "0..*" Regulacion : aplica
    Pais "1" -- "0..*" Bodega : ubicada_en
    Pais "1" -- "0..*" EncargadoInventario : gestiona
```
## Resumen general
Este modelo organiza el negocio en cinco dominios: **Identidad & Acceso**, **Auditoría**, **Clientes & Ventas**, **Catálogo & Inventario** y **Logística**. Las entidades se definen para:
- Capturar la **demanda** (visitas y pedidos) y asociarla a **direcciones** del cliente.
- Gestionar **catálogo**, **lotes** y **existencias por bodega** con condiciones de almacenamiento (cadena de frío).
- Orquestar la **entrega** mediante rutas y vehículos (con o sin cadena de frío).
- Asegurar **acceso** (roles/permisos) y **trazabilidad** (auditoría) de las operaciones.

---

## Dominios de negocio

### 1) Identidad & Acceso
**Objetivo:** Autenticar usuarios y autorizar acciones con un modelo simple de roles y permisos.  
**Entidades:**
- **Usuario**: credenciales (`email`, `passwordHash`) y atributo `rol` para cubrir el 80/20 de autorización en la app.
- **Rol**: agrupador de permisos (p. ej., *Administrador*, *Vendedor*, *Auditor*).
- **Permiso**: capacidad atómica (p. ej., `inventario.leer`, `pedido.crear`).
**Relaciones clave:** muchos-a-muchos entre `Usuario–Rol` y `Rol–Permiso`.

---

### 2) Auditoría (transversal)
**Objetivo:** Proveer trazabilidad de cambios críticos a nivel de negocio y seguridad.  
**Entidades:**
- **Auditoria**: registra *quién, qué, cuándo y sobre qué* (actor, acción, recurso, estado antes/después, `timestamp`).
**Relaciones clave:** cualquier acción relevante en otros dominios debe generar entradas en `Auditoria`.

---

### 3) Clientes & Ventas
**Objetivo:** Gestionar clientes, sus sedes/direcciones, la fuerza de ventas y el ciclo comercial desde la visita hasta el pedido.  
**Entidades:**
- **Cliente**: persona/organización que compra; atributos de identificación y segmentación.
- **Direccion**: **minimalista** y **solo relacionada a Cliente y Pedido**; permite multi-sede y usos (Entrega/Facturación/Sede).
- **Pedido**: intención/orden de compra con `fecha` y `estado`; métodos para registrar entrega/devolución/consulta.
- **Vendedor**: fuerza comercial; planifica visitas, levanta pedidos.
- **Visita**: interacción comercial con `fecha` y `observaciones`; puede derivar en `Pedido` (opcional).
**Relaciones clave:**
- `Cliente 1..* Direccion` (multi-sede).  
- `Pedido 1..1 Direccion` (dirección de entrega elegida del cliente).  
- `Cliente 1..* Pedido`, `Vendedor 1..* Cliente`, `Vendedor 1..* Visita`, `Visita 0..1 Pedido`.

---

### 4) Catálogo & Inventario
**Objetivo:** Asegurar disponibilidad en tiempo real, control por lote y cumplimiento de condiciones de almacenamiento.  
**Entidades:**
- **Producto (abstracto)**: base común (`sku`, `nombre`, `descripcion`).
  - **Medicamento**: `formaFarmaceutica`, `concentracion`, `requiereCadenaFrio`.
  - **EquipoMedico**: `marca`, `modelo`, `numeroSerie`, `garantiaMeses`.
  - **InsumoMedico**: `material`, `medidaOTalla`, `esteril`.
- **CondicionAlmacenamiento**: normaliza rangos de temperatura/humedad; reutilizable entre productos.
- **Proveedor**: múltiples proveedores pueden ofrecer múltiples productos (N..N).
- **Bodega**: ubicación física con `capacidad`.
- **Lote**: control por número y `fechaVencimiento`; habilita FEFO y alertas.
- **Inventario**: existencias por `Producto × Bodega` con `disponible`, `reservado`, `puntoReorden`, `ubicacionInterna`; se vincula a `Lote` para disponibilidad por lote.
**Relaciones clave:**
- `Proveedor N..N Producto`.  
- `Producto 1 CondicionAlmacenamiento` (reutilizable).  
- `Producto 1..* Lote`, `Bodega 1..* Lote`.  
- `Bodega 1..* Inventario`, `Producto 1..* Inventario`, `Inventario 1..* Lote`.  
- `Pedido N..N Inventario` (para **reservar/consumir** stock; en implementación, se recomienda `PedidoItem` para granularidad por línea).

---

### 5) Logística
**Objetivo:** Planificar y monitorear el despacho hasta la entrega, respetando cadena de frío cuando aplique.  
**Entidades:**
- **Entrega**: instancia logística asociada **1:1** a `Pedido` con `estado`, `fechaEstimada` y `fechaEntrega`.
- **Ruta**: planificación/seguimiento con coordenadas de inicio/fin e `estado`.
- **Vehiculo**: `placa`, `tipo`, `ubicacion` y `cadenaFrio` (para productos sensibles).
**Relaciones clave:** `Pedido 1..1 Entrega`, `Entrega 1..1 Ruta`, `Ruta 1..1 Vehiculo`.

---


# Modelo de componentes
![Project Components Diagram-Modelo de Componentes drawio](https://github.com/user-attachments/assets/69a0759b-c50d-44b0-ab5c-bb9beb7e3966)


## 1. Contexto de solución
- **Clientes:** App móvil (Java) y Portal Web (Angular) consumen servicios a través del **API Gateway**.
- **Backend:** Microservicios de **Autenticación**, **Perfiles**, **Inventarios**, **Ventas** (orquestador) y **Pedidos** (gestor de orden).
- **Mensajería:** **Google Pub/Sub** como bus de eventos/colas; **DLQ** para mensajes no procesados.
- **Integraciones externas:** Sistemas **Regulatorio**, **Contable/Bancario** y **Geolocalización**.

## 2. Vista de componentes
- **API Gateway:** `APIGW`, con módulos `Rate Limit`, `Auth Filter` y `Routing`.
- **Autenticación (MS):** `Autenticación`, `Roles`.
- **Perfiles (MS):** `Gestionar clientes`, `Gestionar colaboradores`, `Gestionar perfiles`.
- **Inventarios (MS):** `Proveedor`, `Producto`, `Inventario`, `Bodega`, `Gestor inventario`, `Adaptador cache`.
- **Ventas (MS):** `Orquestador pedido`, `Outbox`.
- **Pedidos (MS):** `Gestor orden`, `Orden`, `Entrega`, `Rutas`, `Adaptador cache`.
- **Mensajería:** `Cola de Mensajes` con `DLQ`.

## 3. Estilos

### 3.1 Microservicios
- **Intención:** Aislar capacidades de negocio en servicios independientes con módulos internos.
- **Implementación visible:** Paquetes `Autenticación (MS)`, `Perfiles (MS)`, `Inventarios (MS)`, `Ventas (MS)`, `Pedidos (MS)` y sus componentes.

### 3.2 Event-Driven con Google Pub/Sub
- **Intención:** Desacoplar productor/consumidor y soportar picos de tráfico.
- **Implementación visible:** `Cola de Mensajes` y `DLQ`; origen de eventos desde **Ventas** hacia **Pedidos** (p. ej., *CrearOrden*).

## 4. Patrones
### 4.1 API Gateway
- **Intención:** Punto único de entrada para control de acceso, protección de capacidad y enrutamiento.
- **Implementación visible:** Paquete “API Gateway” con `APIGW`, `RATE`, `AUTHF`, `ROUT`.
- **Responsabilidades:** Validación de tokens y roles (Auth Filter), limitación de peticiones (Rate Limit) y ruteo a microservicios (Routing).


### 4.2 Orquestador de microservicios
- **Intención:** Coordinar el flujo de un pedido a través de múltiples servicios.
- **Implementación visible:** `Orquestador pedido` en **Ventas**.
- **Notas:** La coordinación se refleja además por la interacción con **Inventarios**/**Perfiles** y la activación de **Pedidos** vía Pub/Sub.



### 4.3 Outbox
- **Intención:** Publicación confiable de eventos, evitando pérdidas entre la operación local y la emisión del evento.
- **Implementación visible:** `Outbox` en **Ventas**, de donde se publica a **Google Pub/Sub**.

### 4.4 Integraciones con sistemas externos
- **Intención:** Interoperabilidad con dominios no cubiertos (regulatorio, contable/bancario, geolocalización).
- **Implementación visible:** Conexiones desde **Inventarios**/**Pedidos**/**Rutas** hacia `EXT_REG`, `EXT_ACC`, `EXT_GEO`.

### 4.5 gRPC (tentativo)
- **Intención:** Reducir latencia y overhead en llamadas internas críticas.
- **Implementación visible:** Etiqueta en las relaciones **Ventas → Inventarios** (consulta/reserva stock).

## 5. Tácticas
### 5.1 Rate Limiting
- **Objetivo:** Proteger contra abuso y controlar el consumo por cliente/app.
- **Implementación visible:** `RATE` dentro del paquete **API Gateway**.

### 5.2 Autenticación/Autorización en el borde
- **Objetivo:** Rechazar temprano solicitudes no autorizadas, antes del enrutamiento.
- **Implementación visible:** `AUTHF` (Auth Filter) → `AUTH_AUTH` / `AUTH_ROLES`.

### 5.3 Uso de colas (Google Pub/Sub)
- **Objetivo:** Desacoplar, balancear carga y permitir reintentos controlados.
- **Implementación visible:** `MSGQ` (Pub/Sub) activando **Pedidos**; `DLQ` para mensajes fallidos.

### 5.4 Outbox en origen de eventos
- **Objetivo:** Garantizar la emisión de eventos de negocio desde **Ventas**.
- **Implementación visible:** `SALES_OUT` → `MSGQ`.

### 4.5 Cache de lecturas
- **Objetivo:** Reducir latencia y aliviar carga en operaciones de alta frecuencia.
- **Implementación visible:** `INV_CACHE` en **Inventarios** y `PED_CACHE` en **Pedidos**.

### 4.6 gRPC tentativo entre servicios
- **Objetivo:** Mejorar latencia en interacciones clave.
- **Implementación visible:** Relación etiquetada entre **Ventas** y **Inventarios**.

## 6. Implicaciones de diseño 
- **Consistencia eventual:** La activación de **Pedidos** por eventos implica aceptar consistencia eventual entre Ventas/Inventarios/Pedidos.
- **Idempotencia de consumidores:** Los manejadores en **Pedidos** deben ser idempotentes frente a reintentos de Pub/Sub y DLQ.
- **Contratos de eventos:** Requiere esquemas versionados para eventos de negocio (p. ej., `CrearOrden`).
- **Políticas de reintentos:** Deben definirse backoff y límites de reentrega para Pub/Sub y DLQ.
- **Seguridad perimetral:** La validación en **API Gateway** unifica políticas de acceso.


# Modelo de despliegue

<img alt="Diagramas-de-Despliegue-Semana6" src="https://github.com/user-attachments/assets/7fb144cd-af9a-4368-95cf-062a9f0ccc8e" />


El diagrama de despliegue se evidencia la arquitectura de **microservicios** y **event‑driven** definida en el diagrama de componentes, utilizando servicios nativos de **Google Cloud Platform (GCP)**:
- **Entrada:** dominio público (GoDaddy) delegado a **Cloud DNS**; tráfico HTTP(S) por **Cloud Load Balancing** hacia **API Gateway** (Apigee).
- **Cómputo:** microservicios en **Cloud Run** (Autenticación, Perfiles, Ventas, Pedidos, Inventario) con **autoscaling** y **mínimo de réplicas**.
- **Mensajería:** **Google Pub/Sub** (TopicPedidos) para activar procesamiento asíncrono; **DLQ/retención** en **Cloud Storage**.
- **Datos operacionales:** **Cloud SQL** (instancia primaria) con **réplica** en zona distinta (alta disponibilidad).
- **Red y seguridad:** **VPC** dedicada, **subred** regional, **Firewall**, **Serverless VPC Access** para acceso privado de Cloud Run a Cloud SQL.
- **Soporte operativo:** **Artifact Registry** para imágenes de contenedor, **Memorystore (Redis)** como caché, **Compute Engine** (web‑server/replica) detrás de **Cloud Load Balancing** para frontends.

---

## 1) Mapeo con la arquitectura de componentes
| Dominio/Componente (lógico) | Implementación en despliegue (GCP) |
|---|---|
| API Gateway (rate‑limit, auth, routing) | **Apigee** detrás de **Cloud Load Balancing** |
| Autenticación (MS) | **Cloud Run**: API Autenticación con acceso privado a Cloud SQL |
| Perfiles (MS) | **Cloud Run**: API Perfiles |
| Inventarios (MS) | **Cloud Run**: API Inventario + **Memorystore (Redis)** para caché |
| Ventas (MS, Orquestador + Outbox) | **Cloud Run**: API Ventas publicando a **Pub/Sub (TopicPedidos)** |
| Pedidos (MS, consumidor) | **Cloud Run**: API Pedidos suscrita a **Pub/Sub** |
| Event store / DLQ | **Pub/Sub** + **Cloud Storage** para retención de mensajes fallidos |
| Base de datos transaccional | **Cloud SQL** (primaria) + **réplica** en otra zona (HA) |
| Acceso privado a datos | **Serverless VPC Access** + **Private IP** de Cloud SQL |
| Frontends | **Compute Engine** (web‑server/replica) tras **Cloud Load Balancing**; apps móviles por Internet seguro |

---

## 2) Estilos, patrones y tácticas implementadas (visibles en el diagrama)

### Estilos
- **Microservicios en Cloud Run:** despliegue independiente por dominio con escalado automático y **mínimo de instancias** para evitar arranque en frío.
- **Event‑driven:** **Ventas** publica eventos a **Google Pub/Sub**; **Pedidos** consume y procesa asíncronamente.

### Patrones
- **API Gateway:** **Apigee** aplica **autenticación/autorización**, **rate‑limit** y **enrutamiento** hacia los servicios de Cloud Run.
- **Load Balancer global:** **Cloud Load Balancing** distribuye tráfico HTTP(S) y ofrece terminación TLS.
- **Orquestador de microservicios (Sagas):** el servicio de **Ventas** coordina el flujo de pedido y emite eventos al bus (**Pub/Sub**).
- **Outbox (en Ventas):** persistencia y publicación confiable al **tópico de Pub/Sub**.
- **Cache per‑service:** **Memorystore (Redis)** acelera lecturas de **Inventario** (consulta de stock/catálogo).

### Tácticas
- **Réplicas mínimas / HA:**
  - **Cloud Run:** configurar *min instances* por servicio crítico (Ventas, Pedidos, Inventario).
  - **Cloud SQL:** **réplica** en zona alternativa (p. ej. `us‑east1‑a` / `us‑east1‑b`) y pruebas de failover.
- **Uso de colas (Google Pub/Sub):** desacopla productor/consumidor y absorbe picos; **Pedidos** se suscribe a `TopicPedidos`.
- **DLQ/retención de eventos:** **Cloud Storage** almacena mensajes no procesados para reproceso/auditoría.
- **Rate‑limit en el borde:** reglas en **Apigee** protegen el backend y controlan consumo por cliente/app.
- **Conectividad privada:** **Serverless VPC Access** + **Cloud SQL Private IP** minimizan exposición.
- **Separación por VPC/Subred/Zona:** reduce blast‑radius y habilita **replicación multi‑zona**.

---

## 4) Seguridad y red
- **DNS y dominio:** GoDaddy delega el dominio a **Cloud DNS** para resolución y cambios rápidos.  
- **Perímetro de red:** **VPC** dedicada con **Firewall** y **subred** regional; **VPC Peering**/IPs externas gestionadas cuando aplica.  
- **Acceso a BBDD:** administración mediante **bastion/gateway** en **Compute Engine** y acceso privado desde Cloud Run (sin exponer Cloud SQL a Internet).

# Detalle de la arquitectura

La priorización de los escenarios de calidad se encuentra en el [Backlog de Arquitectua](https://uniandes-grupo-8-proyecto-final.atlassian.net/jira/software/projects/HA/boards/100/backlog), donde solo las historias con la prioridad mas alta serán tomadas en cuenta para el "scope" del diseño del sistema

## 1. Latencia
La latencia en MediSupply se gestiona mediante el uso de caché en los componentes críticos (Inventario y Pedidos) y el desacoplamiento de operaciones pesadas a través de colas de mensajería. Estas decisiones buscan cumplir de manera explícita con las historias de arquitectura [HA-23](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-23), [HA-26](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-26) y [HA-10](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-10), garantizando tiempos de respuesta adecuados para clientes y vendedores en operaciones sensibles.

El microservicio de Inventario es responsable de consultas de disponibilidad, localización y detalle de productos. Para evitar que cada consulta implique un acceso a la base de datos transaccional, se implementa un caché en memoria (Redis) que almacena la información más solicitada. Cuando un cliente consulta el detalle de un producto [HA-10](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-10) o un vendedor solicita su localización [HA-26](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-26), la respuesta se entrega desde caché con un tiempo de acceso ≤ 200 ms, lo que permite mantener los límites de latencia establecidos (≤ 1 segundo y ≤ 2 segundos, respectivamente). La base de datos se consulta únicamente en caso de cache miss, y en esos escenarios la respuesta se añade al caché para futuras consultas.

El microservicio de Pedidos sigue una estrategia similar: los estados de pedidos activos se almacenan en caché para responder rápidamente a solicitudes frecuentes de clientes [HA-23](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-23). Cada cambio de estado en la orden actualiza el caché, asegurando que los clientes puedan recibir confirmaciones en ≤ 2 segundos el 99% de las veces. Este patrón evita que las consultas repetitivas de estados saturen la base de datos y mantiene la percepción de inmediatez en la aplicación móvil.

Para operaciones de mayor complejidad, como la gestión completa de una orden (creacion de pedido), se emplea una cola de mensajería asíncrona. De esta forma, el cliente recibe de inmediato una confirmación de “pedido recibido” mientras el sistema procesa las tareas de backend de manera desacoplada. Este enfoque asegura que la latencia percibida por el usuario se mantenga dentro de los límites deseados, incluso si el procesamiento total de la orden requiere más tiempo.

Con esta arquitectura, la combinación de caché en Inventario y Pedidos junto con procesamiento asíncrono de órdenes permite compensar la latencia inherente de la comunicación entre microservicios y cumplir de forma explícita las historias de arquitectura de latencia, garantizando tiempos de respuesta dentro de los límites definidos en los escenarios de calidad.

## 2. Disponibilidad

Para [HU-51](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-51) y [HU-55](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-55), la disponibilidad se garantiza porque el diseño propuesto combina microservicios en Cloud Run (cada uno con min instances ≥2 y despliegue multi-zona) detrás de Cloud Load Balancing y API Gateway (Apigee) con rate-limit y autenticación en el borde: la consulta de entregas programadas viaja por Gateway→Pedidos (Entrega/Rutas), donde las lecturas pueden servirse desde cache (Memorystore) y, si se requiere persistencia, se hace sobre Cloud SQL con réplica en zona alterna, cumpliendo el objetivo de entrega de datos “el 100% de las veces” en operación normal; el registro de cliente institucional recorre Gateway→Autenticación/Perfiles, aislado del resto por el estilo microservicios, con la misma táctica de réplicas mínimas y HA-55 en Cloud Run/Cloud SQL para sostener el 99%; además, el patrón event-driven con Pub/Sub y Outbox en Ventas no está en el camino crítico de estas solicitudes de lectura/registro (evitando dependencias innecesarias), pero sí asegura propagación asíncrona confiable del estado, mientras que las llamadas internas críticas pueden optar por gRPC de baja latencia; en conjunto, Gateway + LB, réplica multi-zona, cache, rate-limit y desacoplo por microservicios alinean los escenarios HA con los estilos, patrones y tácticas de la arquitectura.

## 3. Seguridad
La seguridad de MediSupply se implementa en capas y comienza en el API Gateway, que actúa como único punto de entrada para clientes web y móviles. El gateway valida que cada solicitud lleve un token de acceso válido, aplica límites de tasa por IP y por usuario para frenar intentos de fuerza bruta y, en caso de anomalías o picos, rechaza la petición sin involucrar a los microservicios de negocio. Este primer filtro reduce la superficie de ataque y asegura que solo tráfico autenticado y dentro de umbrales llegue al backend.

El servicio de Autenticación (NestJS) es responsable del inicio y cierre de sesión, así como de la emisión y validación de tokens. Las credenciales se almacenan con hash fuerte y comparación constante. Para cumplir la [HA-37](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-37) (solo credenciales válidas el 100% de las veces), el servicio controla intentos fallidos por usuario en una ventana de tiempo; al quinto intento fallido en quince minutos marca la cuenta como bloqueada y no vuelve a emitir tokens hasta que un administrador intervenga o expire el bloqueo. Paralelamente, el gateway mantiene el rate-limit por IP/usuario, de modo que la contención de ataques se ejerce tanto en el borde como en el núcleo de autenticación. Los tokens incluyen los claims necesarios (identidad del usuario, rol, estado de la cuenta y tiempos de emisión/expiración) y están firmados para impedir alteraciones.

Para la autorización ligada a la [HA-40](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-40) (solo el cliente o su asesor pueden crear pedidos), el sistema usa RBAC con permisos finos. Los roles principales son Cliente, Asesor y Administrador. Los claims del token incluyen el rol y, cuando aplica, el identificador del cliente al que un asesor está autorizado a representar. El microservicio de Pedidos valida estas condiciones en cada operación: un cliente puede crear pedidos únicamente para sí mismo; un asesor solo para el cliente que le fue delegado; cualquier intento fuera de esas reglas se rechaza. Este chequeo de permisos ocurre después de la validación de token en el gateway, de modo que se combinan control en el borde con control contextual dentro del dominio de pedidos.

El cierre de sesión y la revocación inmediata dan cumplimiento a la HA MISW-118. Cuando un usuario hace logout, Autenticación registra el identificador del token en una lista de revocados con el mismo tiempo de vida que le quedaba al token. El gateway consulta esa lista en memoria compartida antes de aceptar una petición; si el token fue revocado, la solicitud se rechaza de inmediato. Este mecanismo también se activa ante eventos administrativos o de seguridad, garantizando que un token no pueda reutilizarse tras el cierre de sesión o un cambio de estado.

Las acciones administrativas sensibles se gestionan en el microservicio de Gestión de Perfiles y quedan registradas en el servicio de Auditoría, lo que satisface la [HA-34](https://uniandes-grupo-8-proyecto-final.atlassian.net/browse/HA-34). Al cambiar un rol o desactivar una cuenta, el sistema realiza una operación atómica que actualiza el estado del usuario, persiste una entrada de auditoría de solo anexado con el actor que ejecutó la acción, el recurso afectado y las imágenes antes/después, y publica un evento de dominio (“UserDeactivated”, “RoleChanged”). Autenticación escucha estos eventos y revoca las sesiones activas del usuario afectado para que el bloqueo sea efectivo de inmediato. El gateway, por su parte, comprueba en cada solicitud tanto la validez criptográfica del token como el estado actual de la cuenta; si la cuenta está desactivada o bloqueada, la petición se corta en el borde.

Operacionalmente, los componentes críticos para seguridad Gateway y Autenticación, se despliegan con réplica mínima para evitar ventanas de indisponibilidad durante cold starts. La observabilidad registra métricas de intentos fallidos, tasas de rechazo por rate-limit, eventos de revocación y entradas de auditoría, permitiendo alertas tempranas y trazabilidad completa. La mensajería event-driven asegura que los cambios de estado de usuarios y roles se propaguen de forma rápida y desacoplada a los servicios que lo requieren. Con esta arquitectura, la autenticación robusta, la autorización contextual, la revocación inmediata y la auditoría verificable se integran de extremo a extremo, cumpliendo de manera explícita las historias de arquitectura de seguridad del proyecto.

## Vistas de Arquitectura

* [HA‐8 — Consultar detalle de un producto](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%908-%E2%80%94-Consultar-detalle-de-un-producto)
* [HA‐10 — Consultar detalle de producto (cliente)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9010-%E2%80%94-Consultar-detalle-de-producto-(cliente))
* [HA‐23 — Consulta del estado de pedidos ‐ Latencia](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9023-%E2%80%94-Consulta-del-estado-de-pedidos-%E2%80%90-Latencia)
* [HA‐34 — Gestión de roles de acceso (Seguridad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9034-%E2%80%94-Gesti%C3%B3n-de-roles-de-acceso-(Seguridad))
* [HA‐37 — Iniciar sesión en la plataforma (Seguridad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9037-%E2%80%94-Iniciar-sesi%C3%B3n-en-la-plataforma-(Seguridad))
* [HA‐38 — Cerrar sesión en la plataforma (Seguridad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9038-%E2%80%94-Cerrar-sesi%C3%B3n-en-la-plataforma-(Seguridad))
* [HA‐40 — Creación de pedido por parte de cliente (Seguridad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9040-%E2%80%94-Creaci%C3%B3n-de-pedido-por-parte-de-cliente-(Seguridad))
* [HA‐51 — Consulta de entregas programadas (Disponibilidad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9051-%E2%80%94-Consulta-de-entregas-programadas-(Disponibilidad))
* [HA‐55 — Registro de cliente institucional (Disponibilidad)](https://github.com/MateoC1098/MISW4501-Grupo8-MediSupply/wiki/HA%E2%80%9055-%E2%80%94-Registro-de-cliente-institucional-(Disponibilidad))