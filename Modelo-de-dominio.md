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