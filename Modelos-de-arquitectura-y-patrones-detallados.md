
***
### Modelo de dominio
![Modelo de dominio (2)](https://github.com/user-attachments/assets/9a4e3cd9-b2fd-4707-ae7d-7a4ee3553faa)

### Modelo de componentes


### Modelo de despliegue

### Detalle de la arquitectura

  #### 1. Seguridad
La seguridad de MediSupply se implementa en capas y comienza en el API Gateway, que actúa como único punto de entrada para clientes web y móviles. El gateway valida que cada solicitud lleve un token de acceso válido, aplica límites de tasa por IP y por usuario para frenar intentos de fuerza bruta y, en caso de anomalías o picos, rechaza la petición sin involucrar a los microservicios de negocio. Este primer filtro reduce la superficie de ataque y asegura que solo tráfico autenticado y dentro de umbrales llegue al backend.

El servicio de Autenticación (NestJS) es responsable del inicio y cierre de sesión, así como de la emisión y validación de tokens. Las credenciales se almacenan con hash fuerte y comparación constante. Para cumplir la HA MISW-117 (solo credenciales válidas el 100% de las veces), el servicio controla intentos fallidos por usuario en una ventana de tiempo; al quinto intento fallido en quince minutos marca la cuenta como bloqueada y no vuelve a emitir tokens hasta que un administrador intervenga o expire el bloqueo. Paralelamente, el gateway mantiene el rate-limit por IP/usuario, de modo que la contención de ataques se ejerce tanto en el borde como en el núcleo de autenticación. Los tokens incluyen los claims necesarios (identidad del usuario, rol, estado de la cuenta y tiempos de emisión/expiración) y están firmados para impedir alteraciones.

Para la autorización ligada a la HA MISW-101 (solo el cliente o su asesor pueden crear pedidos), el sistema usa RBAC con permisos finos. Los roles principales son Cliente, Asesor y Administrador. Los claims del token incluyen el rol y, cuando aplica, el identificador del cliente al que un asesor está autorizado a representar. El microservicio de Pedidos valida estas condiciones en cada operación: un cliente puede crear pedidos únicamente para sí mismo; un asesor solo para el cliente que le fue delegado; cualquier intento fuera de esas reglas se rechaza. Este chequeo de permisos ocurre después de la validación de token en el gateway, de modo que se combinan control en el borde con control contextual dentro del dominio de pedidos.

El cierre de sesión y la revocación inmediata dan cumplimiento a la HA MISW-118. Cuando un usuario hace logout, Autenticación registra el identificador del token en una lista de revocados con el mismo tiempo de vida que le quedaba al token. El gateway consulta esa lista en memoria compartida antes de aceptar una petición; si el token fue revocado, la solicitud se rechaza de inmediato. Este mecanismo también se activa ante eventos administrativos o de seguridad, garantizando que un token no pueda reutilizarse tras el cierre de sesión o un cambio de estado.

Las acciones administrativas sensibles se gestionan en el microservicio de Gestión de Perfiles y quedan registradas en el servicio de Auditoría, lo que satisface la HA MISW-105. Al cambiar un rol o desactivar una cuenta, el sistema realiza una operación atómica que actualiza el estado del usuario, persiste una entrada de auditoría de solo anexado con el actor que ejecutó la acción, el recurso afectado y las imágenes antes/después, y publica un evento de dominio (“UserDeactivated”, “RoleChanged”). Autenticación escucha estos eventos y revoca las sesiones activas del usuario afectado para que el bloqueo sea efectivo de inmediato. El gateway, por su parte, comprueba en cada solicitud tanto la validez criptográfica del token como el estado actual de la cuenta; si la cuenta está desactivada o bloqueada, la petición se corta en el borde.

Operacionalmente, los componentes críticos para seguridad Gateway y Autenticación, se despliegan con réplica mínima para evitar ventanas de indisponibilidad durante cold starts. La observabilidad registra métricas de intentos fallidos, tasas de rechazo por rate-limit, eventos de revocación y entradas de auditoría, permitiendo alertas tempranas y trazabilidad completa. La mensajería event-driven asegura que los cambios de estado de usuarios y roles se propaguen de forma rápida y desacoplada a los servicios que lo requieren. Con esta arquitectura, la autenticación robusta, la autorización contextual, la revocación inmediata y la auditoría verificable se integran de extremo a extremo, cumpliendo de manera explícita las historias de arquitectura de seguridad del proyecto.