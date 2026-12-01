# CU-COM-01: Autenticación / Inicio de sesión

## 1. Identificación y Alcance
* **Identificador:** CU-COM-01
* **Issue de GitHub:** [#13](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/13)
* **Nombre:** Autenticación e inicio de sesión en el sistema
* **Requisito Funcional asociado:** RF-COM-01 (Autenticación de usuarios)
* **Fase PUD / Iteración:** Elaboración / It1 (Línea Base de la Arquitectura)
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`
* **Actor Principal:** Usuario (actor genérico especializado por Paciente, Médico, Personal Administrativo y Administrador)
* **Actores Secundarios / Sistemas Externos:** Servidor Backend

---

## 2. Descripción General
Permite a cualquier usuario con credenciales activas identificarse en la plataforma a través de un canal seguro, validar su identidad y obtener un token de sesión con sus privilegios/rol asociados para operar en las aplicaciones cliente.

---

## 3. Condiciones de Ejecución

### Precondiciones
1. El usuario debe existir previamente registrado en la base de datos local del sistema.
2. El usuario debe poseer una cuenta en estado "Activa" (no suspendida ni bloqueada).
3. La aplicación cliente debe contar con conectividad de red con el módulo servidor.

### Postcondiciones
* **Postcondición de Éxito:**
  * Se genera una sesión autenticada segura mediante un token de acceso (JWT).
  * El cliente almacena el token y redirige al usuario a la interfaz principal de su rol funcional.
  * Queda registrado el evento de acceso exitoso en la auditoría de seguridad del sistema.
* **Postcondición de Fallo:**
  * El sistema deniega el acceso y no emite token de sesión.
  * Se incrementa el contador de intentos fallidos para la cuenta.
  * Queda registrado el intento de acceso no autorizado en el registro de auditoría.

---

## 4. Flujo de Eventos

### Flujo Principal (Escenario de éxito)
1. El **Usuario** accede a la pantalla de autenticación desde el cliente (desktop o web).
2. El **Usuario** introduce su identificador único (DNI/SIP/usuario) y su contraseña, y pulsa el botón "Iniciar Sesión".
3. La **Aplicación Cliente** valida en local que los campos requeridos no estén vacíos y envía una petición segura de autenticación (`POST /api/v1/auth/login`) al servidor.
4. El **Servidor** verifica las credenciales recibidas contrastando el hash criptográfico seguro (BCrypt) almacenado en la base de datos local.
5. El **Servidor** verifica el estado activo de la cuenta y extrae los roles y permisos concedidos.
6. El **Servidor** genera un token de autenticación (JWT) firmado y retorna un código HTTP 200 (OK) con el token, rol y datos de presentación básicos del usuario.
7. El **Servidor** registra el acceso en el log de auditoría.
8. La **Aplicación Cliente** recibe y almacena de forma segura el token y redirige al usuario al panel de inicio correspondiente a su perfil.

### Flujos Alternativos y Excepciones

* **3a. Formato de datos local inválido:**
  * Si el usuario deja un campo en blanco o introduce caracteres inválidos antes de enviar, el cliente muestra un mensaje de advertencia y no lanza la petición de red.

* **4a. Credenciales incorrectas:**
  * Si el identificador no existe o la contraseña no coincide:
    1. El servidor registra el intento fallido.
    2. El servidor responde con código HTTP 401 (Unauthorized) y el mensaje genérico: *"Credenciales no válidas"*.
    3. El cliente muestra el mensaje de error y permite al usuario reintentar la operación manteniendo el campo de usuario.

* **5a. Cuenta bloqueada o inactiva:**
  * Si la cuenta ha superado el número máximo de intentos fallidos o figura dada de baja:
    1. El servidor responde con código HTTP 403 (Forbidden) indicando la situación administrativa.
    2. El cliente muestra un aviso de bloqueo y facilita el enlace a la función de recuperación de credenciales ([[CU-COM-05]]) o contacto con soporte.

---

## 5. Puntos de Extensión y Relaciones
* **Precondición general:** Este caso de uso es precondición obligatoria de ejecución para el resto de casos de uso de negocio del sistema (módulos Paciente, Médico, Administrativo y Administrador).
* **Enlace a excepciones:** Desde la vista de este caso de uso se ofrece enlace directo a:
  * `CU-COM-05: Restablecer credenciales`.

---

## 6. Prototipo de Interfaz (Mockup)
* **Campos:** `Username`, `Password` (enmascarada), Botón "Iniciar sesión", Enlace "¿Olvidó su contraseña?".
* **Comportamiento:** Indicador de carga durante la verificación y visualización de errores inline bajo el formulario.
* **Archivo fuente:** [cu-com-01-mockup.puml](diagramas/cu-com-01-mockup.puml)

![Mockup de la Interfaz de Login](img/cu-com-01-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):** `LoginBoundary` — Interfaz abstracta con el usuario para capturar credenciales, mostrar mensajes/errores y redirigir según el rol.
* **Control (`<<control>>`):** `AuthenticationControl` — Coordina la lógica del caso de uso, validación de formato, comprobación de estado de cuenta, emisión del token y registro de auditoría.
* **Entidades (`<<entity>>`):**
  * `User` — Datos persistentes del usuario, credenciales, rol RBAC, estado y contador de intentos fallidos.
  * `AuditLog` — Registro inmutable de eventos de acceso (éxito, fallo o intentos sobre cuenta inactiva).
  * `SessionToken` — Concepto de sesión autenticada con token emitido, rol asociado y tiempo de expiración.

### Diagrama de Clases de Análisis (BCE)
* Archivo fuente: [cu-com-01-bce.puml](diagramas/cu-com-01-bce.puml)

![Diagrama de Clases de Análisis](img/cu-com-01-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)
* Archivo fuente: [cu-com-01-sequence.puml](diagramas/cu-com-01-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-com-01-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)

En la disciplina de Diseño del Proceso Unificado (PUD), los conceptos abstractos de análisis se traducen a la arquitectura de componentes físicos y tecnológicos:

* **Cliente Frontend (`cliente-web` / `cliente-desktop`):** Vista desacoplada (`LoginView`) y controlador de presentación (`LoginController`) que gestionan la interacción local y la invocación HTTP asíncrona.
* **Backend (`servidor`):**
  * **Capa API & DTOs:** Endpoint `POST /api/v1/auth/login`, objetos DTO de transferencia (`LoginRequest`, `AuthResponse`) e interfaz `AuthServiceContract`.
  * **Capa de Servicios:** `AuthService` (lógica de negocio, validación criptográfica y tokens JWT sin estado según `D-020`).
  * **Capa de Persistencia:** Repositorios (`UserRepository`, `AuditLogRepository`) y entidades del modelo relacional (`User`, `AuditLog`).

### Diagrama de Clases de Diseño
* Archivo fuente: [cu-com-01-classes.puml](diagramas/cu-com-01-classes.puml)

![Diagrama de Clases de Diseño](img/cu-com-01-classes.png)

