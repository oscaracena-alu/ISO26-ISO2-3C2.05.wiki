# CU-ADM-04: Asignar cita para prueba solicitada

## 1. Identificación y Alcance

* **Identificador:** CU-ADM-04
* **Issue de GitHub:** [#59](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/59)
* **Nombre:** Asignación de cita para una prueba diagnóstica solicitada.
* **Requisito Funcional asociado:** RF-ADM-04 (Asignar cita para prueba solicitada).
* **Fase PUD / Iteración:** Elaboración / It7 (Ronda 03, hito `v0.3.0-alpha`).
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`.
* **Actor Principal:** Personal de Admisión (rol `ADMISSION`).
* **Actores Secundarios / Sistemas Externos:** Administrador del Sistema (rol `ADMIN`, también autorizado); Médico (origen de la prescripción, CU-MED-01); sistema de Admisión / HIS (adaptador simulado, `RES-12`).

---

## 2. Descripción General

Permite al personal de admisión programar una cita para una prueba diagnóstica previamente prescrita por un facultativo. El sistema valida que la prescripción esté pendiente de cita, que la sala esté operativa y libre, calcula la hora de fin a partir de la duración del catálogo de pruebas (CU-SYS-02), persiste la cita, actualiza la prescripción y notifica al HIS simulado.

El caso de uso resuelve además el problema de concurrencia sobre la agenda de salas: dos peticiones simultáneas para el mismo hueco no pueden prosperar ambas.

---

## 3. Condiciones de Ejecución

### Precondiciones

1. El usuario ha iniciado sesión mediante CU-COM-01 y dispone de un JWT válido con rol `ADMISSION` o `ADMIN`.
2. Existe una prescripción en estado `PENDING_APPOINTMENT` (CU-MED-01) asociada a un paciente activo.
3. El tipo de prueba de la prescripción está activo en el catálogo (CU-SYS-02) y tiene `estimatedDuration` definida.
4. Existe al menos una sala diagnóstica activa para la modalidad de la prueba (modelo de salas de CU-MED-04 / CU-SYS-08).
5. El servidor está operativo y la base de datos H2 accesible; el cliente tiene conectividad.

### Postcondiciones

* **Postcondición de Éxito:**
  * La cita queda persistida en estado `SCHEDULED`, con `scheduledStart`, `scheduledEnd` calculado, sala, paciente, notas, `createdAt` y `assignedBy`.
  * La prescripción pasa de `PENDING_APPOINTMENT` a `SCHEDULED`.
  * Se registra la operación en el log de auditoría.
  * Se notifica al puerto simulado del HIS (`RES-12`).
  * El cliente confirma la cita y muestra el fin previsto.

* **Postcondición de Fallo:**
  * No se crea ninguna cita ni se modifica la prescripción (rollback de la transacción).
  * No se notifica al HIS.
  * El cliente muestra el error y conserva el formulario para corregirlo.

---

## 4. Flujo de Eventos

### Flujo Principal (Escenario de éxito)

1. El **Personal de Admisión** abre la opción "Asignar cita" en el cliente (web o desktop).
2. El cliente carga las prescripciones pendientes de cita y las salas activas disponibles.
3. El usuario selecciona una prescripción, una fecha/hora de inicio, una sala compatible y, opcionalmente, unas notas.
4. El cliente valida en local los campos (prescripción y sala seleccionadas, fecha futura, hora dentro de la franja operativa, notas de hasta 500 caracteres) y muestra el fin previsto calculado con la duración del catálogo.
5. El cliente envía `POST /api/v1/appointments` con el token Bearer.
6. El servidor valida la petición y comprueba que la prescripción existe y está en `PENDING_APPOINTMENT`.
7. El servidor comprueba que la sala existe, está activa y es compatible con la modalidad de la prueba.
8. El servidor calcula `scheduledEnd = scheduledStart + estimatedDuration`.
9. El servidor bloquea la sala para la comprobación de solapamientos y verifica que no existe otra cita activa que se cruce con el intervalo `[scheduledStart, scheduledEnd)`.
10. El servidor persiste la cita en estado `SCHEDULED` y actualiza la prescripción a `SCHEDULED` en la misma transacción.
11. El servidor registra la operación en auditoría y notifica al puerto simulado del HIS.
12. El servidor responde `201 Created` con la cita creada.
13. El cliente muestra la confirmación (ID de cita, sala y hora de fin) y refresca la lista de prescripciones pendientes.

### Flujos Alternativos y Excepciones

* **1a. Sesión no válida o sin permiso:**
  * Si el token falta, no es válido o ha caducado, el servidor responde `401 Unauthorized` y el cliente redirige al inicio de sesión (CU-COM-01).
  * Si el rol no es `ADMISSION` ni `ADMIN`, el servidor responde `403 Forbidden` y el cliente muestra un aviso.

* **2a. Sin prescripciones pendientes o sin salas disponibles:**
  * El cliente muestra un estado vacío informativo y no permite enviar la petición.

* **4a. Validación local incorrecta:**
  * Campos vacíos, fecha pasada, hora fuera de la franja operativa, notas demasiado largas o fin previsto que cruza el cierre: el cliente marca los campos y no envía la petición.

* **6a. Prescripción inexistente o inactiva:** el servidor responde `404 Not Found`.

* **6b. Prescripción ya citada o en otro estado:** el servidor responde `409 Conflict`.

* **7a. Sala inexistente, inactiva o bloqueada:** el servidor responde `404 Not Found`.

* **7b. Modalidad incompatible:** el servidor rechaza la petición con `409 Conflict` (criterio a fijar en el contrato).

* **9a. Solapamiento con otra cita de la sala:** el servidor responde `409 Conflict` y no modifica nada.

* **9b. Concurrencia:** dos peticiones simultáneas para el mismo hueco; el bloqueo pesimista de la sala serializa la comprobación y la segunda recibe `409 Conflict`.

* **10a. Error de persistencia:** rollback de la transacción y `500 Internal Server Error`.

* **11a. Fallo del HIS simulado:** se registra la incidencia; la cita persiste (notificación *best-effort*, decisión a registrar en `DECISIONS.md`).

---

## 5. Puntos de Extensión y Relaciones

* **Depende de:** CU-COM-01 (autenticación), CU-MED-01 (prescripción en `PENDING_APPOINTMENT`), CU-SYS-02 (duración del catálogo), CU-SYS-08 / CU-MED-04 (salas y agendas).
* **Es precondición de:** CU-ADM-05 (reprogramar cita), CU-ADM-06 (cancelar cita), CU-MED-05 (registrar ejecución en sala), CU-PAC-02 (gestionar cita programada).
* **Relacionado con:** CU-ADM-10 (consulta de pacientes) por la identificación del paciente.

---

## 6. Prototipo de Interfaz (Mockup)

* **Zona izquierda:** tabla de prescripciones pendientes (ID, paciente, prueba, prioridad y duración).
* **Zona derecha:** formulario con prescripción y paciente en solo lectura, prueba y duración en solo lectura, fecha, hora de inicio, sala (filtrada por modalidad), notas y fin previsto calculado.
* **Acciones:** botones "Asignar cita" y "Cancelar".
* **Comportamiento:** validación en línea, cálculo del fin previsto al cambiar la hora o la sala, bloqueo del botón durante el envío, confirmación con ID y hora de fin, y mensajes claros para `400`, `401`, `403`, `404`, `409` y `500`.
* **Archivo fuente:** [cu-adm-04-mockup.puml](diagramas/cu-adm-04-mockup.puml)
* **Imagen:** `img/cu-adm-04-mockup.png`

![Mockup de la interfaz de asignación de cita](img/cu-adm-04-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):**
  * `AppointmentAssignmentForm`: interfaz con el usuario para seleccionar la prescripción, la fecha/hora y la sala, mostrar el fin previsto y los errores.
  * `HisAppointmentAdapter`: puerto hacia el sistema externo de Admisión / HIS (simulado, `RES-12`).

* **Control (`<<control>>`):** `AppointmentManager`: coordina la validación, la comprobación de la prescripción y de la sala, el cálculo de `scheduledEnd`, la detección de solapamientos, la persistencia, la auditoría y la notificación al HIS.

* **Entidades (`<<entity>>`):**
  * `Appointment`: cita diagnóstica (fecha/hora de inicio y fin, estado, notas, autor y fecha de creación).
  * `Prescription`: prescripción médica que origina la cita (estado y prioridad).
  * `DiagnosticRoom`: sala diagnóstica (código, modalidad y estado).
  * `Procedure`: tipo de prueba del catálogo (nombre y duración estimada).
  * `Patient`: paciente citado.
  * `AuditLog`: registro de la operación.

* **Relaciones:** `Prescription 1 — 0..1 Appointment`; `DiagnosticRoom 1 — * Appointment`; `Patient 1 — * Appointment`; `Procedure 1 — * Prescription`.

### Diagramas

* Clases de análisis (BCE): [cu-adm-04-bce.puml](diagramas/cu-adm-04-bce.puml) · `img/cu-adm-04-bce.png`
* Secuencia de análisis: [cu-adm-04-sequence.puml](diagramas/cu-adm-04-sequence.puml) · `img/cu-adm-04-sequence.png`

![Diagrama de clases de análisis (BCE)](img/cu-adm-04-bce.png)

![Diagrama de secuencia de análisis](img/cu-adm-04-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)

### 8.1 Contrato del endpoint

`POST /api/v1/appointments` (requiere JWT con rol `ADMISSION` o `ADMIN`).

**Request (JSON):**

```json
{
  "prescriptionId": 1001,
  "roomId": 5,
  "scheduledStart": "2026-12-01T10:30:00",
  "notes": "Paciente requiere acceso en silla de ruedas."
}
```

**Response `201 Created` (JSON):**

```json
{
  "id": 5001,
  "prescriptionId": 1001,
  "patientId": 101,
  "roomId": 5,
  "scheduledStart": "2026-12-01T10:30:00",
  "scheduledEnd": "2026-12-01T10:45:00",
  "status": "SCHEDULED",
  "notes": "Paciente requiere acceso en silla de ruedas.",
  "createdAt": "2026-11-24T12:00:00Z",
  "assignedBy": "admision1"
}
```

**Respuestas de error:**

* `400 Bad Request`: campos nulos, `scheduledStart` en el pasado o fuera de la franja horaria operativa, notas demasiado largas.
* `401 Unauthorized`: token JWT ausente, malformado o expirado (`D-020`).
* `403 Forbidden`: usuario autenticado sin rol `ADMISSION` ni `ADMIN`.
* `404 Not Found`: `prescriptionId` o `roomId` inexistente o inactivo.
* `409 Conflict`: la prescripción no está en `PENDING_APPOINTMENT`, la sala no es compatible o existe solapamiento horario.
* `500 Internal Server Error`: error inesperado de persistencia.

**Consultas de apoyo (dependencias, no forman parte del `POST`):**

* `GET /api/v1/prescriptions?status=PENDING_APPOINTMENT` (**propuesta a acordar con CU-MED-01**).
* `GET /api/v1/rooms?active=true&modality={modality}` (**propuesta a acordar con CU-MED-04**).

> Mientras esos endpoints no existan, el formulario puede aceptar los identificadores numéricos y el servidor los valida con `404`. No se deben inventar datos en el cliente.

### 8.2 Cliente web

* **Vista:** `appointment-assign.html` (MPA, D-024) con la tabla de pendientes y el formulario.
* **Estilos:** `theme.css` (D-029) y estilos específicos de la pantalla.
* **Controlador:** `AppointmentAssignController.js` (ES6) con `fetch`, `sessionStorage` (D-020) y mapeo de errores HTTP.
* **Mensajes:** `400`, `401`/`403`, `404`, `409` y `500`.

### 8.3 Cliente de escritorio

* **Vista (Humble View, D-030):** interfaz `AppointmentAssignView` y clase pasiva `SwingAppointmentAssignView`.
* **Controlador:** `AppointmentAssignController` (validación, cálculo del fin previsto y gestión de errores).
* **Cliente HTTP (D-032):** interfaz `AppointmentApiClient` y clase `HttpAppointmentApiClient` con `HttpClient`, Jackson y `TokenStore`.
* **Excepción tipada:** `AppointmentApiException` con el código HTTP y el mensaje del servidor.
* **DTOs:** `AppointmentCreateRequest`, `AppointmentResponse`, `PendingPrescriptionResponse` y `RoomResponse`.

### 8.4 Servidor

* **API:** `AppointmentController` expone `POST /api/v1/appointments` y las consultas de apoyo cuando existan.
* **Seguridad (patrón vigente en `develop`):** `AppointmentAuthInterceptor` implementa `HandlerInterceptor`, valida el `Authorization: Bearer` con `JwtTokenProvider` (también en `POST`, no solo en `GET`), exige rol `ADMISSION` o `ADMIN` y publica el usuario autenticado como atributo de la petición (`authUsername`). Se registra mediante `AppointmentWebConfig` para `/api/v1/appointments`. Los errores se traducen con las excepciones ya existentes `UnauthorizedException` (401) y `ForbiddenAccessException` (403), mapeadas en `GlobalExceptionHandler`. No se usa `@PreAuthorize` porque `@EnableMethodSecurity` no está habilitado en el proyecto; el interceptor es la defensa real, igual que en CU-ADM-10.
* **Servicio:** interfaz `IAppointmentService` (convención D-025) e implementación `AppointmentService`. Recibe `staffUsername` desde el controlador y lo persiste en `assignedBy`.
* **Puerto HIS:** interfaz `IHisAppointmentPort` y adaptador simulado `SimulatedHisAppointmentAdapter` (registro en log, `RES-12`). No se reutiliza `IHisAdapter`, que está especializado en consultas al censo de pacientes.
* **Persistencia:** `AppointmentRepository`, `PrescriptionRepository`, `DiagnosticRoomRepository`, `ProcedureRepository`, `PatientRepository` y `AuditLogRepository`.
* **DTOs:** `AppointmentCreateRequestDTO` (Bean Validation: `@NotNull`, `@Future`, `@Size`) y `AppointmentResponseDTO`.
* **Enumerados:** `AppointmentStatus` (`SCHEDULED`, ...), `PrescriptionStatus` (`PENDING_APPOINTMENT`, `SCHEDULED`, ...) y `RoomStatus` (`ACTIVE`, `BLOCKED`, `MAINTENANCE`).
* **Excepciones:** `PrescriptionNotFoundException`, `PrescriptionNotPendingException`, `RoomNotFoundException`, `RoomNotAvailableException` y `AppointmentOverlapException`, traducidas en `GlobalExceptionHandler` a `404`, `409` y `400`.

### 8.5 Esquema relacional de persistencia (JPA / H2)

```sql
CREATE TABLE diagnostic_rooms (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    code VARCHAR(30) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    modality VARCHAR(30) NOT NULL,
    status VARCHAR(30) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE prescriptions (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    doctor_id BIGINT NOT NULL,
    procedure_id BIGINT NOT NULL,
    priority VARCHAR(20) NOT NULL,
    status VARCHAR(30) NOT NULL,
    clinical_data VARCHAR(1000),
    medical_justification VARCHAR(1000),
    observations VARCHAR(1000),
    created_at TIMESTAMP NOT NULL,
    CONSTRAINT fk_prescription_patient FOREIGN KEY (patient_id) REFERENCES patients(id),
    CONSTRAINT fk_prescription_procedure FOREIGN KEY (procedure_id) REFERENCES procedures(id)
);

CREATE TABLE appointments (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    prescription_id BIGINT NOT NULL,
    patient_id BIGINT NOT NULL,
    room_id BIGINT NOT NULL,
    scheduled_start TIMESTAMP NOT NULL,
    scheduled_end TIMESTAMP NOT NULL,
    status VARCHAR(30) NOT NULL,
    notes VARCHAR(500),
    created_at TIMESTAMP NOT NULL,
    assigned_by VARCHAR(100) NOT NULL,
    CONSTRAINT uq_appointment_prescription UNIQUE (prescription_id),
    CONSTRAINT fk_appointment_prescription FOREIGN KEY (prescription_id) REFERENCES prescriptions(id),
    CONSTRAINT fk_appointment_patient FOREIGN KEY (patient_id) REFERENCES patients(id),
    CONSTRAINT fk_appointment_room FOREIGN KEY (room_id) REFERENCES diagnostic_rooms(id)
);

CREATE INDEX idx_appointment_room_start ON appointments (room_id, scheduled_start);
```

**Control de concurrencia:** la comprobación de solapamientos se ejecuta dentro de una transacción con bloqueo pesimista sobre la sala (`@Lock(PESSIMISTIC_WRITE)` en `DiagnosticRoomRepository.findByIdForUpdate`). La consulta de solapamiento es:

```sql
SELECT COUNT(a)
FROM Appointment a
WHERE a.room.id = :roomId
  AND a.status = 'SCHEDULED'
  AND a.scheduledStart < :end
  AND a.scheduledEnd > :start
```

El repositorio compara el resultado con `0`. La restricción `UNIQUE (prescription_id)` es la última línea de defensa contra la doble cita de una misma prescripción.

### 8.6 Diagrama de clases de diseño

* Archivo fuente: [cu-adm-04-classes.puml](diagramas/cu-adm-04-classes.puml)
* Imagen: `img/cu-adm-04-classes.png`

![Diagrama de clases de diseño](img/cu-adm-04-classes.png)
