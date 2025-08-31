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

## 1) Identidad & Acceso

Entidades: Usuario, Rol, Permiso

Usuario: credenciales básicas (email, passwordHash) y un atributo rol para resolver el 80/20 de autorización en la app.

Rol: agrupador lógico de permisos (p. ej., Administrador, Vendedor, Auditor).

Permiso: capacidad atómica (p. ej., inventario.leer, pedido.crear).
Propósito: autenticar y autorizar acciones de forma simple y auditable.

## 2) Auditoría (transversal)

Entidad: Auditoria

Registra “quién hizo qué, sobre qué y cuándo”, con estadoAntes/estadoDespues y timestamp.
Propósito: trazabilidad de cambios relevantes (usuarios, roles, pedidos, inventario, etc.).

## 3) Clientes & Ventas

Entidades: Cliente, Direccion, Pedido, Vendedor, Visita

Cliente: personas/organizaciones que compran; atributos de identificación (nombre, tipoInstitucion, pais).

Direccion: modelo minimalista de ubicación del cliente (multi-sede), con datos postales y uso (Entrega/Facturación/Sede).

Relaciones clave: un Cliente puede tener varias direcciones; un Pedido referencia una Direccion de entrega.

Pedido: intención/orden de compra con fecha y estado (p. ej., Creado, Confirmado, EnPreparación, EnRuta, Entregado). Expone métodos para registrar entrega/devolución y consultar estado.

Vendedor: fuerza comercial; puede planificar rutas de visitas, registrar visitas y levantar pedidos.

Visita: interacción comercial con fecha y observaciones; puede derivar en un pedido (opcional).
Propósito: capturar demanda, soportar multi-sede y habilitar el ciclo comercial desde la visita hasta el pedido.

## 4) Catálogo & Inventario

Entidades: Producto (abstracto), subtipos Medicamento, EquipoMedico, InsumoMedico, más CondicionAlmacenamiento, Proveedor, Bodega, Lote, Inventario

Producto (abstracto): base común con sku, nombre, descripcion.

Medicamento: añade formaFarmaceutica, concentracion, requiereCadenaFrio.

EquipoMedico: marca, modelo, numeroSerie, garantiaMeses.

InsumoMedico: material, medidaOTalla, esteril.

Proveedor: múltiples proveedores pueden ofrecer múltiples productos (relación N..N).

CondicionAlmacenamiento: normaliza requisitos ambientales; se reutiliza entre productos (p. ej., rangos de temperatura/humedad).

Bodega: ubicación física de almacenamiento con capacidad.

Lote: control por número y fechaVencimiento; soporta alertas y políticas FEFO.

Inventario: existencias por Producto × Bodega, con cantidadDisponible, reservado, puntoReorden y ubicacionInterna; se vincula a Lote para disponibilidad por lote.
Propósito: garantizar trazabilidad (por lote), condiciones de conservación (cadena de frío) y disponibilidad en tiempo real (disponible vs reservado).

## 5) Logística

Entidades: Entrega, Ruta, Vehiculo

Entrega: instancia logística asociada 1:1 a Pedido, con estado, fechaEstimada y fechaEntrega.

Ruta: planificación/seguimiento del trayecto; incluye coordenadas de inicio/fin e estado.

Vehiculo: medio de transporte con placa, tipo, ubicacion y flag cadenaFrio para productos sensibles.
Propósito: orquestar y monitorear el despacho hasta la entrega, respetando restricciones de cadena de frío cuando aplique.