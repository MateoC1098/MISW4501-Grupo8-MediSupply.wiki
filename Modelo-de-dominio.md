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


# Modelo de Dominio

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