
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
      +recurso: string
      +recursoId: UUID
      +estadoAntes: string
      +estadoDespues: string
      +timestamp: datetime
    }

    

    class Cliente {
      +id: UUID
      +nombre: string
      +tipoInstitucion: string
      +pais: string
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
      +observaciones: string
      +registrarEvidencia()
    }

    %% ===== Proveedores / Inventario / Productos =====
    class Proveedor {
      +id: UUID
      +nombre: string
      +pais: string
    }
    class Producto {
      <<abstract>>
      +id: UUID
      +nombre: string
      +descripcion: string
      +sku: string
    }
    class Medicamento {
      +formaFarmaceutica: string
      +concentracion: string
      +requiereCadenaFrio: boolean
    }
    class EquipoMedico {
      +marca: string
      +modelo: string
      +numeroSerie: string
      +garantiaMeses: int
    }
    class InsumoMedico {
      +material: string
      +medidaOTalla: string
      +esteril: boolean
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
      +cantidadInicial: int
      +cantidadDisponible: int
      +generarAlertaVencimiento()
    }
    class Bodega {
      +id: UUID
      +nombre: string
      +ubicacion: string
      +capacidad: int
    }
    class Inventario {
      +id: UUID
      +cantidadDisponible: int
      +reservado: int
      +puntoReorden: int
      +ubicacionInterna: string
      +fechaUltimoConteo: date
    }

    %% ===== Órdenes y logística =====
    class Pedido {
      +id: UUID
      +fecha: date
      +estado: string
      +registrarEntrega()
      +registrarDevolucion()
      +consultarEstado()
    }

    class Direccion {
      +id: UUID
      +alias: string
      +linea1: string
      +ciudad: string
      +estadoProvincia: string
      +pais: string
      +codigoPostal: string
      +lat: float
      +lon: float
      +uso: string
      +esPrincipal: boolean
    }

    class Entrega {
      +id: UUID
      +estado: string
      +fechaEstimada: date
      +fechaEntrega: date
      +monitorearVehiculo()
    }
    class Ruta {
      +id: UUID
      +codigo: string
      +fecha: date
      +estado: string
      +trayectoria: string
      +inicioLat: float
      +inicioLon: float
      +finLat: float
      +finLon: float
      +asignarVehiculo()
      +calcularItinerario()
    }
    class Vehiculo {
      +id: UUID
      +placa: string
      +tipo: string
      +ubicacion: string
      +cadenaFrio: boolean
      +monitorearUbicacion()
    }

    %% ===== Herencias =====
    Usuario <|-- Cliente
    Usuario <|-- Vendedor
    Usuario <|-- Administrador
    Producto <|-- Medicamento
    Producto <|-- EquipoMedico
    Producto <|-- InsumoMedico

    %% ===== Relaciones =====
    Usuario "1" -- "0..*" Auditoria : registra
    Usuario "0..*" -- "0..*" Rol
    Rol "0..*" -- "0..*" Permiso

    Proveedor "0..*" -- "0..*" Producto : ofrece
    Producto "0..*" -- "1" CondicionAlmacenamiento : requiere
    Producto "1" -- "0..*" Lote : tiene
    Bodega  "1" -- "0..*" Lote : contiene
    Bodega  "1" -- "0..*" Inventario : gestiona
    Producto "1" -- "0..*" Inventario : stock
    Inventario "1" -- "0..*" Lote : por_lote

    %% Direccion solo ligada a Cliente y Pedido

    Entrega  "1" -- "1"   Direccion : entrega_en

    Cliente "1" -- "0..*" Pedido : realiza
    Vendedor "1" -- "0..*" Cliente : atiende
    Vendedor "1" -- "0..*" Visita : realiza
    Visita "1" -- "0..1" Pedido : puede_generar

    Pedido "0..*" -- "0..*" Inventario : reserva/consume
    Pedido "1" -- "1" Entrega : tiene
    Entrega "0..*" -- "1" Ruta : sigue
    Ruta "0..*" -- "1" Vehiculo : usa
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

<div hidden>
```

@startuml
title Sistema de Pedidos — Diagrama de Componentes (PlantUML)

actor "Cliente" as User

[API Gateway] as APIGW

' ===== Microservicios (cada package = microservicio) =====
package "Autenticación (MS)" as MS_AUTH {
  [Autenticación] as AUTH_AUTH
  [Roles] as AUTH_ROLES
}

package "Perfiles (MS)" as MS_PERF {
  [Gestionar perfiles] as PERF_GPERF
  [Gestionar clientes] as PERF_GCLI
  [Gestionar colaboradores] as PERF_GCOL
}

package "Inventarios (MS)" as MS_INV {
  [Proveedor] as INV_PROV
  [Producto] as INV_PROD
  [Adaptador cache] as INV_CACHE
  [Inventario] as INV_INV
  [Bodega] as INV_BOD
  [Gestor inventario] as INV_MGR
}

package "Pedidos (MS)" as MS_PED {
  [Gestor orden] as PED_MGR
  [Orden] as PED_ORD
  [Adaptador cache] as PED_CACHE
  [Entrega] as PED_ENT
  [Rutas] as PED_RUT
}

package "Ventas (MS)" as MS_SALES {
  [Orquestador pedido] as SALES_ORQ
}

[Queue] as MSGQ

package "Sistemas externos" as EXT {
  [Sistema regulatorio] as EXT_REG
  [Sistema contable y bancario] as EXT_ACC
  [Sistema de geolocalización] as EXT_GEO
}

' ===== Relaciones =====
User --> APIGW : Usa / HTTPS
APIGW --> AUTH_AUTH : Autentica y verifica una petición
AUTH_AUTH --> AUTH_ROLES : Consulta permisos

' Rutas del gateway a microservicios
APIGW --> PERF_GPERF : Enruta solicitudes de perfiles
APIGW --> SALES_ORQ : Enruta solicitudes de ventas
APIGW --> INV_MGR : Enruta solicitudes de inventarios
APIGW --> PED_MGR : Enruta solicitudes de pedidos

' Internas Perfiles
PERF_GCLI --> PERF_GPERF : Sincroniza perfiles
PERF_GCOL --> PERF_GPERF : Sincroniza perfiles

' Internas Inventarios
INV_PROV --> INV_PROD : Referencia proveedor
INV_MGR --> INV_INV : Opera sobre inventario
INV_MGR --> INV_BOD : Opera sobre bodegas
INV_CACHE --> INV_INV : Lecturas en cache

' Internas Pedidos
PED_MGR --> PED_ORD : Crea / actualiza
PED_MGR --> PED_ENT : Gestiona entrega
PED_ENT --> PED_RUT : Planifica ruta
PED_ORD --> PED_CACHE : Lecturas en cache

' Ventas orquesta y activa la cola -> Pedidos
SALES_ORQ --> MSGQ : Publica CrearOrden
MSGQ --> PED_MGR : Desencadena procesamiento

' Interacciones entre microservicios
SALES_ORQ --> INV_INV : Consulta / reserva stock
SALES_ORQ --> PERF_GCLI : Obtiene datos de cliente
PED_MGR --> INV_INV : Ajusta stock tras despacho

' Sistemas externos
MS_INV --> EXT_REG : Reportes / cumplimiento
MS_PED --> EXT_ACC : Liquidación / conciliación
PED_RUT --> EXT_GEO : Cálculo / validación de rutas

@enduml
```
</div>
![](firstDiagram.svg)

# Modelo de despliegue

## Detalle de la arquitectura

### 1. Latencia
La latencia en MediSupply se gestiona mediante el uso de caché en los componentes críticos (Inventario y Pedidos) y el desacoplamiento de operaciones pesadas a través de colas de mensajería. Estas decisiones buscan cumplir de manera explícita con las historias de arquitectura MISW-86, MISW-93 y MISW-116, garantizando tiempos de respuesta adecuados para clientes y vendedores en operaciones sensibles.

El microservicio de Inventario es responsable de consultas de disponibilidad, localización y detalle de productos. Para evitar que cada consulta implique un acceso a la base de datos transaccional, se implementa un caché en memoria (Redis) que almacena la información más solicitada. Cuando un cliente consulta el detalle de un producto (MISW-116) o un vendedor solicita su localización (MISW-93), la respuesta se entrega desde caché con un tiempo de acceso ≤ 200 ms, lo que permite mantener los límites de latencia establecidos (≤ 1 segundo y ≤ 2 segundos, respectivamente). La base de datos se consulta únicamente en caso de cache miss, y en esos escenarios la respuesta se añade al caché para futuras consultas.

El microservicio de Pedidos sigue una estrategia similar: los estados de pedidos activos se almacenan en caché para responder rápidamente a solicitudes frecuentes de clientes (MISW-86). Cada cambio de estado en la orden actualiza el caché, asegurando que los clientes puedan recibir confirmaciones en ≤ 2 segundos el 99% de las veces. Este patrón evita que las consultas repetitivas de estados saturen la base de datos y mantiene la percepción de inmediatez en la aplicación móvil.

Para operaciones de mayor complejidad, como la gestión completa de una orden (creacion de pedido), se emplea una cola de mensajería asíncrona. De esta forma, el cliente recibe de inmediato una confirmación de “pedido recibido” mientras el sistema procesa las tareas de backend de manera desacoplada. Este enfoque asegura que la latencia percibida por el usuario se mantenga dentro de los límites deseados, incluso si el procesamiento total de la orden requiere más tiempo.

Con esta arquitectura, la combinación de caché en Inventario y Pedidos junto con procesamiento asíncrono de órdenes permite compensar la latencia inherente de la comunicación entre microservicios y cumplir de forma explícita las historias de arquitectura de latencia, garantizando tiempos de respuesta dentro de los límites definidos en los escenarios de calidad.

  #### 3. Seguridad
La seguridad de MediSupply se implementa en capas y comienza en el API Gateway, que actúa como único punto de entrada para clientes web y móviles. El gateway valida que cada solicitud lleve un token de acceso válido, aplica límites de tasa por IP y por usuario para frenar intentos de fuerza bruta y, en caso de anomalías o picos, rechaza la petición sin involucrar a los microservicios de negocio. Este primer filtro reduce la superficie de ataque y asegura que solo tráfico autenticado y dentro de umbrales llegue al backend.

El servicio de Autenticación (NestJS) es responsable del inicio y cierre de sesión, así como de la emisión y validación de tokens. Las credenciales se almacenan con hash fuerte y comparación constante. Para cumplir la HA MISW-117 (solo credenciales válidas el 100% de las veces), el servicio controla intentos fallidos por usuario en una ventana de tiempo; al quinto intento fallido en quince minutos marca la cuenta como bloqueada y no vuelve a emitir tokens hasta que un administrador intervenga o expire el bloqueo. Paralelamente, el gateway mantiene el rate-limit por IP/usuario, de modo que la contención de ataques se ejerce tanto en el borde como en el núcleo de autenticación. Los tokens incluyen los claims necesarios (identidad del usuario, rol, estado de la cuenta y tiempos de emisión/expiración) y están firmados para impedir alteraciones.

Para la autorización ligada a la HA MISW-101 (solo el cliente o su asesor pueden crear pedidos), el sistema usa RBAC con permisos finos. Los roles principales son Cliente, Asesor y Administrador. Los claims del token incluyen el rol y, cuando aplica, el identificador del cliente al que un asesor está autorizado a representar. El microservicio de Pedidos valida estas condiciones en cada operación: un cliente puede crear pedidos únicamente para sí mismo; un asesor solo para el cliente que le fue delegado; cualquier intento fuera de esas reglas se rechaza. Este chequeo de permisos ocurre después de la validación de token en el gateway, de modo que se combinan control en el borde con control contextual dentro del dominio de pedidos.

El cierre de sesión y la revocación inmediata dan cumplimiento a la HA MISW-118. Cuando un usuario hace logout, Autenticación registra el identificador del token en una lista de revocados con el mismo tiempo de vida que le quedaba al token. El gateway consulta esa lista en memoria compartida antes de aceptar una petición; si el token fue revocado, la solicitud se rechaza de inmediato. Este mecanismo también se activa ante eventos administrativos o de seguridad, garantizando que un token no pueda reutilizarse tras el cierre de sesión o un cambio de estado.

Las acciones administrativas sensibles se gestionan en el microservicio de Gestión de Perfiles y quedan registradas en el servicio de Auditoría, lo que satisface la HA MISW-105. Al cambiar un rol o desactivar una cuenta, el sistema realiza una operación atómica que actualiza el estado del usuario, persiste una entrada de auditoría de solo anexado con el actor que ejecutó la acción, el recurso afectado y las imágenes antes/después, y publica un evento de dominio (“UserDeactivated”, “RoleChanged”). Autenticación escucha estos eventos y revoca las sesiones activas del usuario afectado para que el bloqueo sea efectivo de inmediato. El gateway, por su parte, comprueba en cada solicitud tanto la validez criptográfica del token como el estado actual de la cuenta; si la cuenta está desactivada o bloqueada, la petición se corta en el borde.

Operacionalmente, los componentes críticos para seguridad Gateway y Autenticación, se despliegan con réplica mínima para evitar ventanas de indisponibilidad durante cold starts. La observabilidad registra métricas de intentos fallidos, tasas de rechazo por rate-limit, eventos de revocación y entradas de auditoría, permitiendo alertas tempranas y trazabilidad completa. La mensajería event-driven asegura que los cambios de estado de usuarios y roles se propaguen de forma rápida y desacoplada a los servicios que lo requieren. Con esta arquitectura, la autenticación robusta, la autorización contextual, la revocación inmediata y la auditoría verificable se integran de extremo a extremo, cumpliendo de manera explícita las historias de arquitectura de seguridad del proyecto.