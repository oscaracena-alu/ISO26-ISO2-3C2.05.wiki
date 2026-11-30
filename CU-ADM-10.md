# CU-ADM-10: Buscar y consultar pacientes

## 1. Identificación y Alcance
* **Identificador:** CU-ADM-10
* **Issue de GitHub:** [#50](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/50)
* **Nombre:** Buscar y consultar pacientes
* **Requisito Funcional asociado:** RF-ADM-10 (Buscar y consultar fichas de pacientes)
* **Fase PUD / Iteración:** Elaboración / It05 - Ronda 2 (Línea Base de la Arquitectura)
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`
* **Actores Principales:** Personal Administrativo / Admisión, Médico, Administrador del Sistema
* **Actores Secundarios / Sistemas Externos:** Servidor Backend (API REST Spring Boot), Sistema de Admisión / HIS (adaptador simulado según D-013)

---

## 2. Descripción General
Permite al personal autorizado (Admisión, Médicos y Administradores) localizar pacientes registrados en el censo hospitalario mediante búsqueda directa por identificador (`id`, `dni`, `sip`) o mediante filtros multicriterio combinables (DNI exacto, SIP exacto, coincidencia parcial por nombre o apellidos, fecha de nacimiento y estado activo/inactivo), así como consultar la ficha completa del paciente seleccionado con sus datos de filiación, contacto y marcas temporales.

---

## 3. Condiciones de Ejecución

### Precondiciones
1. El usuario debe estar autenticado ([[CU-COM-01]]) y disponer de un token JWT válido con rol `ADMISSION`, `DOCTOR` o `ADMIN` (D-020, RNF-07).
2. La aplicación cliente (web o desktop) debe disponer de conectividad de red con la API REST del módulo servidor.

### Postcondiciones
* **Postcondición de Éxito:**
  * El cliente muestra la lista de pacientes que cumplen los criterios de búsqueda (o un aviso informativo si no hay coincidencias).
  * Si el usuario solicita el detalle de un paciente, se muestra su ficha completa con datos demográficos, contacto, dirección, estado y fechas de creación/actualización.
  * La consulta de datos clínicos/censales sensibles queda registrada en el log de auditoría (`AuditLog`) para trazabilidad (RNF-06).
* **Postcondición de Fallo:**
  * No se modifica ningún dato en el sistema (operación de solo lectura).
  * El cliente muestra el mensaje de error correspondiente (criterios inválidos `400`, sesión expirada `401`, rol no autorizado `403`, paciente inexistente `404` o fallo de conexión/servidor `500`).

---

## 4. Flujo de Eventos

### Flujo Principal (Búsqueda multicriterio y consulta de ficha)
1. El **Actor** (Admisión, Médico o Administrador) accede a la vista de "Buscar y consultar pacientes" desde el panel principal de la aplicación cliente (web o desktop).
2. La **Aplicación Cliente** verifica localmente la sesión activa y el rol autorizado en el token JWT.
3. El **Actor** introduce uno o varios criterios de filtrado (DNI, SIP, Nombre/Apellidos, Fecha de nacimiento y/o Estado activo) y pulsa **Buscar**.
4. La **Aplicación Cliente** valida el formato de los criterios en local (por ejemplo, que la fecha de nacimiento no sea futura) y envía la petición `GET /api/v1/patients` con los parámetros informados y la cabecera `Authorization: Bearer <token>`.
5. El **Servidor** valida el token JWT y comprueba que el rol pertenezca a `ADMISSION`, `DOCTOR` o `ADMIN`.
6. El **Servidor** valida y sanea los parámetros de entrada (aplicando `trim()` y escapado de comodines SQL), consulta el repositorio de pacientes (y sincroniza/consulta con el adaptador simulado del HIS si procede) y registra el acceso en `AuditLog`.
7. El **Servidor** responde con código HTTP `200 OK` y una lista JSON de resúmenes de pacientes (`PatientSummaryResponseDTO`).
8. La **Aplicación Cliente** renderiza la tabla de resultados con los pacientes encontrados.
9. El **Actor** selecciona un paciente de la tabla y pulsa **Ver Ficha** (o hace doble clic en desktop).
10. La **Aplicación Cliente** envía `GET /api/v1/patients/{id}` con el token Bearer.
11. El **Servidor** recupera el paciente por su identificador, registra la consulta de detalle en `AuditLog` y responde con `200 OK` y `PatientDetailResponseDTO`.
12. La **Aplicación Cliente** abre el panel/diálogo modal con la ficha completa del paciente.

### Flujos Alternativos y Excepciones
* **3a. Búsqueda sin filtros:**
  * Si el actor deja todos los campos vacíos y pulsa **Buscar**, el cliente envía `GET /api/v1/patients` sin parámetros y el servidor devuelve el listado de pacientes disponibles.
* **3b. Consulta directa por DNI o SIP exacto:**
  * El cliente o sistema puede invocar directamente `GET /api/v1/patients/by-dni/{dni}` o `GET /api/v1/patients/by-sip/{sip}`. Si existe, devuelve `200 OK` con `PatientDetailResponseDTO`; si no existe, `404 Not Found`.
* **3c. Limpiar filtros:**
  * El actor pulsa **Limpiar filtros**, restableciendo los campos del formulario y vaciando la tabla de resultados.
* **4a. Validación local fallida:**
  * Si la fecha de nacimiento es posterior a la fecha actual o el formato de búsqueda es inválido, el cliente bloquea la petición, resalta el campo y muestra un aviso en pantalla.
* **5a. Sesión ausente, expirada o inválida (401 Unauthorized):**
  * Si falta la cabecera `Authorization` o el token JWT es inválido/expirado, el servidor responde `401 Unauthorized`. El cliente limpia la sesión y redirige al inicio de sesión ([[CU-COM-01]]).
* **5b. Rol no autorizado (403 Forbidden):**
  * Si el usuario autenticado tiene un rol sin permiso (por ejemplo, `PATIENT`), el servidor bloquea la petición y responde `403 Forbidden`. El cliente muestra un aviso de acceso restringido.
* **6a. Parámetros de consulta inválidos en servidor (400 Bad Request):**
  * Si algún parámetro incumple formato o restricciones (fecha futura, formato no analizable, `id <= 0`, DNI/SIP mal formado en endpoint específico o `name` > 100 caracteres), el servidor responde `400 Bad Request`.
* **7a. Búsqueda sin coincidencias:**
  * Si ningún paciente cumple los filtros, el servidor responde `200 OK` con una lista vacía `[]` y la aplicación cliente muestra un estado vacío informativo (*"No se encontraron pacientes coincidentes"*).
* **11a. Paciente no encontrado en consulta de detalle (404 Not Found):**
  * Si el `id`, `dni` o `sip` solicitado no existe, el servidor responde `404 Not Found` (`PATIENT_NOT_FOUND`) y el cliente muestra un aviso al usuario.
* **11b. Error de conectividad o error interno (500 Internal Server Error):**
  * Ante un fallo de red o error inesperado en el servidor, el cliente restaura el estado de los controles y muestra una alerta informativa.

---

## 5. Reglas de Negocio y Filtrado
* **RN-ADM-10-01 (Seguridad y privacidad):** Solo los roles `ADMISSION`, `DOCTOR` y `ADMIN` pueden buscar en el censo de pacientes. El rol `PATIENT` tiene estrictamente prohibido consultar fichas de terceros (`403 Forbidden`).
* **RN-ADM-10-02 (Combinación de filtros):** Todos los filtros de `GET /api/v1/patients` son opcionales y se combinan mediante conjunción lógica (`AND`).
* **RN-ADM-10-03 (Coincidencia exacta vs. parcial):** `dni` y `sip` se evalúan por coincidencia exacta tras `trim()`; `name` se evalúa por coincidencia parcial insensible a mayúsculas/minúsculas sobre nombre y apellidos (`firstName`, `lastName`) escapando comodines SQL (`%`, `_`).
* **RN-ADM-10-04 (Validación de fechas e identificadores):** `birthDate` no puede ser posterior a la fecha actual; `id` debe ser un entero positivo ($\ge 1$).
* **RN-ADM-10-05 (Auditoría):** Toda búsqueda o consulta de ficha de paciente genera un registro en `AuditLog` (RNF-06).

---

## 6. Diagrama de Caso de Uso y Prototipo de Interfaz (Mockup)

### Diagrama de Caso de Uso
* **Archivo fuente:** [cu-adm-10.puml](diagramas/cu-adm-10.puml)

![Diagrama de Caso de Uso CU-ADM-10](img/cu-adm-10.png)

### Mockup de Interfaz
* **Elementos principales:** Barra de filtros multicriterio (DNI, SIP, Nombre/Apellidos, Fecha de nacimiento, Estado activo), acciones (*Buscar*, *Limpiar filtros*, *Nuevo paciente*), tabla de resultados con botón *Ver Ficha* y panel/diálogo modal con la ficha detallada del paciente.
* **Archivo fuente:** [cu-adm-10-mockup.puml](diagramas/cu-adm-10-mockup.puml)

![Mockup de Búsqueda y Consulta de Pacientes](img/cu-adm-10-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)
Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos independientes de la tecnología mediante el patrón **BCE (Boundary - Control - Entity)**:

* **Frontera (`<<boundary>>`):**
  * `PatientSearchBoundary` — Captura los criterios de búsqueda, valida entradas básicas, muestra la tabla de resultados, estados vacíos/errores y la ficha detallada del paciente.
  * `AdaptadorHIS` — Frontera hacia el sistema hospitalario externo de Admisión / HIS (simulado según D-013) para contraste o sincronización censal.
* **Control (`<<control>>`):**
  * `PatientSearchControl` — Coordina el caso de uso: valida y sanea los criterios, verifica la autorización del usuario, ejecuta la búsqueda multicriterio o consulta directa, invoca el adaptador HIS si procede y registra la auditoría.
* **Entidades (`<<entity>>`):**
  * `Patient` — Entidad de dominio que hereda de `User` (D-026) con datos de filiación (`dni`, `sip`, `firstName`, `lastName`, `birthDate`, `gender`), contacto (`phone`, `email`, `address`), estado (`active`) y auditoría temporal (`createdAt`, `updatedAt`).
  * `AuditLog` — Registro inmutable de las consultas realizadas sobre datos de pacientes.

### Diagrama de Clases de Análisis (BCE)
* **Archivo fuente:** [cu-adm-10-bce.puml](diagramas/cu-adm-10-bce.puml)

![Diagrama de Clases de Análisis BCE](img/cu-adm-10-bce.png)

### Diagrama de Secuencia de Análisis
* **Archivo fuente:** [cu-adm-10-sequence.puml](diagramas/cu-adm-10-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-adm-10-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC, Contratos REST y Persistencia)

En la disciplina de Diseño se traducen los conceptos de análisis a componentes tecnológicos concretos por módulo:

* **Módulo Servidor (`servidor/`):**
  * **Controlador (`PatientSearchController`):** Expone `GET /api/v1/patients`, `GET /api/v1/patients/{id}`, `GET /api/v1/patients/by-dni/{dni}` y `GET /api/v1/patients/by-sip/{sip}`, restringidos a los roles `ADMISSION`, `DOCTOR` y `ADMIN` (`D-020`, `RNF-07`).
  * **DTOs (`D-028`):**
    * `PatientSummaryResponseDTO`: `id`, `dni`, `sip`, `firstName`, `lastName`, `birthDate`, `gender`, `phone`, `active`.
    * `PatientDetailResponseDTO`: añade `email`, `address`, `createdAt` y `updatedAt` (`D-040`).
  * **Servicios (`D-025`, `D-013`):** Interfaz `IPatientSearchService` implementada por `PatientSearchServiceImpl` (`@Transactional(readOnly = true)`), con saneamiento de comodines SQL, validación de criterios (`InvalidSearchCriteriaException` -> `400`, `PatientNotFoundException` -> `404`), adaptador simulado `IHisAdapter` (`SimulatedHisAdapter`) y registro en `AuditLogRepository` (`RNF-06`).
  * **Persistencia H2/JPA (`D-021`, `D-026`, `D-040`):** Se reutiliza la entidad `Patient` (heredando de `User`, tabla `patients`) añadiendo `updatedAt` (`updated_at`) y definiendo índices JPA (`idx_patients_dni`, `idx_patients_sip`, `idx_patients_names`, `idx_patients_birth_date`, `idx_patients_active`).
* **Módulo Cliente Web (`cliente-web/`):**
  * Arquitectura MPA (`D-024`) con `patients.html`, `css/patients.css` heredando tokens de `css/theme.css` (`D-029`), `PatientSearchView.js` y `PatientSearchController.js` (Bearer JWT desde `sessionStorage`, *debounce* de 300 ms, protección XSS con `textContent`).
* **Módulo Cliente Desktop (`cliente-desktop/`):**
  * Patrón Humble View (`D-030`, `D-031`): interfaz `PatientSearchView`, implementación `SwingPatientSearchView`, modal `PatientDetailDialog`, controlador `PatientSearchController` con ejecutores asíncronos, `PatientTableModel`, modelos inmutables y cliente HTTP `PatientApiClient` / `HttpPatientApiClient` (`D-032`).

### Diagrama de Clases de Diseño
* **Archivo fuente:** [cu-adm-10-classes.puml](diagramas/cu-adm-10-classes.puml)

![Diagrama de Clases de Diseño](img/cu-adm-10-classes.png)

### Diagrama de Secuencia de Diseño
* **Archivo fuente:** [cu-adm-10-design-sequence.puml](diagramas/cu-adm-10-design-sequence.puml)

![Diagrama de Secuencia de Diseño](img/cu-adm-10-design-sequence.png)

