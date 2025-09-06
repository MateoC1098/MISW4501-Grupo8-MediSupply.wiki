
[dominio.md](https://github.com/user-attachments/files/22189141/dominio.md)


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