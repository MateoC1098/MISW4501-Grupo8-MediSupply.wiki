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

# Modelo de Dominio — MediSupply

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