# CU-SYS-03: Gestionar roles y permisos (RBAC)

## 1. Identificación y Alcance
* **Identificador:** CU-SYS-03
* **Issue de GitHub:** [#21](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/21)
* **Nombre:** Gestionar roles y permisos del sistema (Role-Based Access Control - RBAC)
* **Requisito Funcional asociado:** RF-SYS-03 (Gestionar roles y permisos)
* **Fase PUD / Iteración:** Elaboración / It04 - Ronda 2 (Línea Base de la Arquitectura)
* **Módulos implicados:** `servidor`, `cliente-desktop`, `cliente-web`
* **Actor Principal:** Administrador del Sistema
* **Actores Secundarios / Sistemas Externos:** Servidor Backend (API REST Spring Boot)

---

## 2. Descripción General
Permite al Administrador del Sistema definir, consultar, modificar y dar de baja los roles de usuario y sus correspondientes privilegios de acceso (RBAC) sobre las funcionalidades y recursos de la plataforma de radiodiagnóstico. Asimismo, permite la asignación y reasignación de roles a los usuarios registrados para garantizar la seguridad granular en el consumo de los endpoints de la API del backend y en las interfaces cliente.

---

## 3. Condiciones de Ejecución

### Precondiciones
1. El Administrador del Sistema debe contar con una sesión activa y un token JWT válido con rol `ROLE_ADMIN` (obtenido a través de [[CU-COM-01]]).
2. El catálogo de permisos base del sistema debe estar inicializado en la base de datos relacional.
3. La aplicación cliente debe disponer de conectividad de red con la API REST del módulo servidor.

### Postcondiciones
* **Postcondición de Éxito:**
  * El nuevo rol o las modificaciones sobre roles existentes quedan persistidos en la base de datos con su asociación de permisos actualizada.
  * Los cambios en políticas de acceso entran en vigor de forma inmediata en las autorizaciones del backend (`@PreAuthorize`).
  * En caso de baja lógica de un rol, este pasa a estado inactivo impidiendo nuevas asignaciones, o se elimina si no posee usuarios vinculados.
  * Se registra la operación administrativa en el log de auditoría del sistema para trazabilidad.
* **Postcondición de Fallo:**
  * El sistema no realiza cambios en la base de datos (rollback transaccional).
  * Se devuelve un mensaje de error explicativo indicando la causa (nombre duplicado, rol protegido del sistema, rol con usuarios asignados o datos fuera de límites).
  * Queda registrado el intento fallido o anómalo en la auditoría.

---

## 4. Flujo de Eventos

### Flujo Principal (Creación de un nuevo rol con permisos)
1. El **Administrador** accede a la sección de "Gestión de Roles y Permisos" desde la consola de administración.
2. La **Aplicación Cliente** realiza una petición `GET /api/v1/roles` y `GET /api/v1/permissions` al servidor enviando el token Bearer JWT.
3. El **Servidor** valida el token, comprueba la autoridad `ROLE_ADMIN`, recupera el listado de roles y el catálogo de permisos, y devuelve la respuesta con código `200 OK`.
4. La **Aplicación Cliente** muestra la tabla de roles y el panel de permisos disponibles.
5. El **Administrador** pulsa el botón "Crear Nuevo Rol", introduce el nombre del rol (ej. `ROLE_TECNICO_SALA`), una descripción y selecciona los permisos deseados mediante los checkboxes.
6. El **Administrador** pulsa "Guardar".
7. La **Aplicación Cliente** valida en local que el nombre cumpla el formato `ROLE_[A-Z0-9_]+` (longitud entre 3 y 50 caracteres) y que haya al menos un permiso seleccionado, enviando una petición `POST /api/v1/roles` al servidor.
8. El **Servidor** valida el DTO (`@Valid`), comprueba que el nombre no exista previamente en la base de datos y que los identificadores de permisos sean válidos.
9. El **Servidor** persiste la nueva entidad `Role` junto a sus relaciones en la tabla intermedia `role_permissions` dentro de una transacción.
10. El **Servidor** responde con código HTTP `201 Created`, cabecera `Location` y el payload JSON del rol generado.
11. La **Aplicación Cliente** muestra un mensaje de confirmación de éxito y actualiza reactivamente la tabla de roles.

### Flujos Alternativos y Excepciones

* **5a. Edición de un rol existente:**
  1. El administrador selecciona un rol de la tabla y pulsa "Editar".
  2. Modifica la descripción, el estado (activo/inactivo) o la selección de permisos y pulsa "Guardar".
  3. El cliente envía `PUT /api/v1/roles/{id}`.
  4. El servidor actualiza la entidad y sincroniza los permisos asociados, respondiendo con `200 OK`.

* **5b. Eliminación / Baja de un rol:**
  1. El administrador selecciona un rol y pulsa "Eliminar".
  2. La aplicación cliente solicita confirmación explícita al usuario.
  3. Al confirmar, el cliente envía `DELETE /api/v1/roles/{id}`.
  4. Si el rol no es un rol protegido del sistema (`ROLE_ADMIN`) y no tiene usuarios activos asignados, el servidor elimina o desactiva lógicamente el rol y responde con `204 No Content`.

* **7a. Validación de formulario fallida en cliente:**
  * Si el nombre está vacío, tiene menos de 3 caracteres, excede 50 caracteres o no se ha seleccionado ningún permiso, el cliente bloquea el envío, resalta los campos afectados y muestra un aviso al usuario.

* **8a. Nombre de rol duplicado en el servidor:**
  * Si ya existe un rol registrado con el mismo nombre:
    1. El servidor aborta la transacción y responde con código HTTP `409 Conflict` (`ROLE_ALREADY_EXISTS`).
    2. El cliente muestra un cuadro de diálogo informando de la duplicidad y mantiene los datos del formulario para su corrección.

* **8b. Intento de eliminar un rol protegido del sistema:**
  * Si se intenta borrar un rol base esencial (ej. `ROLE_ADMIN`):
    1. El servidor rechaza la operación con código HTTP `400 Bad Request` o `409 Conflict` indicando que los roles del sistema no pueden eliminarse.
    2. El cliente muestra una alerta de operación no permitida.

* **8c. Intento de eliminar un rol asignado a usuarios activos:**
  * Si el rol cuenta con usuarios activos asociados en la base de datos:
    1. El servidor intercepta la violación de integridad y responde con `409 Conflict` (`ROLE_IN_USE`).
    2. El cliente muestra un mensaje informando de que debe reasignarse a los usuarios antes de poder dar de baja el rol.

* **Token expirado o no autorizado (401 / 403):**
  * Si el token JWT ha expirado o el usuario carece de privilegios de administración, el servidor rechaza la petición (401 Unauthorized o 403 Forbidden). El cliente redirige a la pantalla de login o muestra aviso de acceso denegado.

---

## 5. Puntos de Extensión y Relaciones
* **Dependencia previa obligatoria:** [[CU-COM-01]] (Autenticación e Inicio de Sesión). Requiere que el usuario cuente con sesión activa y rol verificado.
* **Impacto transversal en la arquitectura:** Proporciona el modelo de autorización y las políticas de privilegios sobre las que se sustentan los casos de uso asistenciales y de gestión:
  * Parametrización: `CU-SYS-01` (Configurar parámetros) y `CU-SYS-02` (Catálogo de pruebas).
  * Asistencia clínica: `CU-MED-01` (Prescripción) y `CU-MED-06` (Dictámenes).
  * Admisión: `CU-ADM-01` (Alta paciente) y `CU-ADM-04` (Citas).

---

## 6. Prototipo de Interfaz (Mockup)
* **Elementos principales:** Tabla interactiva de roles con indicador de estado y protección, panel lateral de asignación de permisos agrupados por ámbito funcional (SISTEMA, CLÍNICO, ASISTENCIAL, IMAGEN), controles de filtrado/búsqueda y botones de acción rápida.
* **Archivo fuente:** [cu-sys-03-mockup.puml](diagramas/cu-sys-03-mockup.puml)

![Mockup de Gestión de Roles y Permisos](img/cu-sys-03-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):** `RoleManagementBoundary` — Captura de comandos administrativos, renderizado de roles y permisos y gestión de diálogos modales.
* **Control (`<<control>>`):** `RoleManagementControl` — Orquestación de validaciones de unicidad, reglas de protección de roles base y transacciones de asignación.
* **Entidades (`<<entity>>`):**
  * `Role` — Modelo conceptual del rol (`id`, `name`, `description`, `active`, `isProtected`).
  * `Permission` — Privilegio atómico de acceso sobre recursos o funciones del sistema (`id`, `key`, `name`, `module`).
  * `User` — Asociación entre la cuenta y el perfil de acceso concedido (`id`, `username`, `currentRole`, `status`).
  * `AuditLog` — Registro inmutable de operaciones administrativas y cambios de privilegios.

### Diagrama de Clases de Análisis (BCE)
* Archivo fuente: [cu-sys-03-bce.puml](diagramas/cu-sys-03-bce.puml)

![Diagrama de Clases de Análisis](img/cu-sys-03-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)
* Archivo fuente: [cu-sys-03-sequence.puml](diagramas/cu-sys-03-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-sys-03-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)

### Diagrama de Clases de Diseño
* Archivo fuente: [cu-sys-03-classes.puml](diagramas/cu-sys-03-classes.puml)

![Diagrama de Clases de Diseño](img/cu-sys-03-classes.png)

* **Endpoints API REST:** `/api/v1/roles`, `/api/v1/permissions`, `/api/v1/users/{id}/role`.
* **Seguridad:** Autorización basada en claims JWT sin estado (`D-020`) con `@PreAuthorize("hasRole('ADMIN')")`.
* **Servicio e Interfaces:** `IRoleService`, `RoleServiceImpl`, `RoleController`, `RoleRepository`, `PermissionRepository`.

### Esquema Relacional de Persistencia (JPA / H2)

Conforme a la decisión de arquitectura `D-021`, la persistencia se gestiona mediante Spring Data JPA sobre base de datos relacional H2. El modelo relacional consta de las siguientes tablas y restricciones:

```sql
-- Catálogo de roles
CREATE TABLE IF NOT EXISTS roles (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(255),
    active BOOLEAN NOT NULL DEFAULT TRUE,
    is_protected BOOLEAN NOT NULL DEFAULT FALSE
);

-- Catálogo granular de permisos del sistema
CREATE TABLE IF NOT EXISTS permissions (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    permission_key VARCHAR(50) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    module VARCHAR(50) NOT NULL
);

-- Tabla intermedia de asociación muchos a muchos (@ManyToMany)
CREATE TABLE IF NOT EXISTS role_permissions (
    role_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    PRIMARY KEY (role_id, permission_id),
    CONSTRAINT fk_rp_role FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE,
    CONSTRAINT fk_rp_permission FOREIGN KEY (permission_id) REFERENCES permissions(id) ON DELETE CASCADE
);
```

#### Catálogo Semilla de Datos Iniciales (DML)

```sql
-- Inserción de permisos iniciales del sistema
INSERT INTO permissions (id, permission_key, name, module) VALUES
  (1, 'ROLES_GESTION', 'Gestión de roles y permisos del sistema', 'SISTEMA'),
  (2, 'PARAM_CONFIG', 'Configuración de parámetros globales', 'SISTEMA'),
  (3, 'AUDIT_VIEW', 'Consulta de logs de auditoría', 'SISTEMA'),
  (4, 'PACIENTE_CENSO', 'Gestión y consulta del censo de pacientes', 'ADMISION'),
  (5, 'CITA_ASIGNAR', 'Asignación y reprogramación de citas', 'ADMISION'),
  (6, 'PRESCRIPCION_CREAR', 'Prescripción de pruebas diagnósticas', 'CLINICO'),
  (7, 'INFORME_FIRMAR', 'Firma digital de dictámenes e informes clínicos', 'CLINICO'),
  (8, 'SALA_REGISTRO', 'Registro de ejecución de prueba en sala', 'ASISTENCIAL'),
  (9, 'INCIDENCIA_CREAR', 'Registro de incidencias operativas de sala', 'ASISTENCIAL'),
  (10, 'DICOM_VIEW', 'Visualización de imágenes médicas DICOM', 'IMAGEN');

-- Inserción del rol protegido de administración y roles por defecto
INSERT INTO roles (id, name, description, active, is_protected) VALUES
  (1, 'ROLE_ADMIN', 'Administrador total del sistema radiológico', TRUE, TRUE),
  (2, 'ROLE_MEDICO', 'Facultativo clínico y radiólogo', TRUE, FALSE),
  (3, 'ROLE_ADMINISTRATIVO', 'Personal de admisiones y citaciones', TRUE, FALSE),
  (4, 'ROLE_PACIENTE', 'Usuario asistencial y portal de citas', TRUE, FALSE);

-- Asignación de todos los permisos administrativos al rol base ROLE_ADMIN
INSERT INTO role_permissions (role_id, permission_id) VALUES
  (1, 1), (1, 2), (1, 3);

-- Asignación de permisos al rol facultativo ROLE_MEDICO
INSERT INTO role_permissions (role_id, permission_id) VALUES
  (2, 6), (2, 7), (2, 10);
```
