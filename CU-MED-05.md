# CU-MED-05: Registrar realización de prueba e incidencias

## 1. Identificación y Alcance
* **Identificador:** CU-MED-05
* **Issue de GitHub:** [#63](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/63)
* **Nombre:** Registrar realización de prueba e incidencias
* **Requisito Funcional asociado:** RF-MED-05 (Registrar realización de la prueba e incidencias)
* **Fase PUD / Iteración:** Elaboración / It08
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`
* **Actores Principales:** Médico / Personal facultativo en sala (usuario autenticado con rol `DOCTOR`)
* **Actores Secundarios / Sistemas Externos:** Servidor Backend (API REST Spring Boot), RIS / PACS (puerto simulado `RES-12`)

---

## 2. Descripción General
Permite al facultativo autorizado dejar constancia de la ejecución técnica efectiva de una prueba diagnóstica previamente citada (`Appointment` en estado `SCHEDULED`), registrando la fecha y hora de realización, el identificador único del estudio radiológico (`dicomStudyUid`), las notas técnicas opcionales y, en caso de haberse producido anomalías durante el procedimiento, la descripción detallada de las incidencias. Al confirmarse el registro, tanto la cita como la prescripción asociada pasan a estado `COMPLETED` y se notifica la ejecución al puerto simulado RIS (`RES-12`).

---

## 3. Condiciones de Ejecución

### Precondiciones
1. El usuario debe estar autenticado ([[CU-COM-01]]) y disponer de un token JWT válido con rol `DOCTOR` (`D-020`).
2. Debe existir una cita diagnóstica en el sistema (`appointmentId`) en estado `SCHEDULED` (generada previamente mediante [[CU-ADM-04]]).
3. No debe existir una ejecución previa registrada para dicha cita ni otro estudio con el mismo `dicomStudyUid`.
4. La aplicación cliente (web o desktop) debe disponer de conectividad de red con la API REST del módulo servidor y el puerto simulado RIS (`RES-12`).

### Postcondiciones
* **Postcondición de Éxito:**
  * Se persiste un registro `StudyExecution` con `status = COMPLETED` (si `hasIncidents = false`) o `COMPLETED_WITH_INCIDENTS` (si `hasIncidents = true`), marca temporal `executedAt` y usuario `recordedBy`.
  * El estado de la cita (`Appointment`) y el de su prescripción asociada (`Prescription`) pasan a `COMPLETED`.
  * Se notifica la ejecución al puerto simulado RIS (`RES-12`).
  * El servidor responde `201 Created` con `StudyExecutionResponseDTO` y el cliente muestra la confirmación al usuario.
* **Postcondición de Fallo:**
  * No se persiste ninguna ejecución ni se altera el estado de la cita o de la prescripción.
  * El cliente conserva los datos introducidos y muestra el error correspondiente (`400`, `401`, `403`, `404`, `409` o `500`).

---

## 4. Flujo de Eventos

### Flujo Principal (Registro de realización sin o con incidencias)
1. El **Actor** (Médico) accede a la vista "Registrar realización de prueba" desde el panel principal de la aplicación cliente (web o desktop).
2. La **Aplicación Cliente** verifica localmente la sesión activa y el rol `DOCTOR` en el token JWT.
3. El **Actor** introduce o selecciona el identificador de la cita (`appointmentId`), la fecha y hora de ejecución (`executedAt`), el identificador del estudio DICOM (`dicomStudyUid`), las notas técnicas opcionales (`technicalNotes`) y marca si hubo incidencias (`hasIncidents`).
4. Si el **Actor** marca `hasIncidents = true`, la **Aplicación Cliente** habilita el campo obligatorio de descripción de incidencia (`incidentDescription`) y el actor introduce el detalle.
5. La **Aplicación Cliente** valida en local los campos obligatorios, formatos y longitudes máximas, y envía `POST /api/v1/appointments/{appointmentId}/execution` con la cabecera `Authorization: Bearer <token>`.
6. El **Servidor** valida el token JWT y comprueba que el usuario tiene rol `DOCTOR`.
7. El **Servidor** comprueba que la cita existe, que su estado actual es `SCHEDULED`, que no tiene una ejecución previa y que el `dicomStudyUid` es único.
8. El **Servidor** determina el estado de ejecución (`COMPLETED` o `COMPLETED_WITH_INCIDENTS`), persiste la entidad `StudyExecution`, actualiza a `COMPLETED` tanto la cita como la prescripción asociada, y notifica al puerto simulado RIS (`RES-12`).
9. El **Servidor** responde con código HTTP `201 Created` y el DTO `StudyExecutionResponseDTO`.
10. La **Aplicación Cliente** muestra la confirmación con el identificador de ejecución y el estado resultante.

### Flujos Alternativos y Excepciones
* **5a. Validación local fallida:**
  * Si `appointmentId` no es un entero positivo, `executedAt` es nulo/inválido, `dicomStudyUid` está vacío o supera 128 caracteres, `technicalNotes` supera 2000 caracteres, o `hasIncidents = true` con `incidentDescription` vacía o superior a 2000 caracteres, el cliente bloquea el envío y muestra los errores de validación.
* **6a. Sesión ausente, expirada o inválida (`401 Unauthorized`):**
  * Si falta la cabecera `Authorization` o el token JWT es inválido o está expirado, el servidor responde `401 Unauthorized`. El cliente limpia la sesión y redirige al inicio de sesión ([[CU-COM-01]]).
* **6b. Rol no autorizado (`403 Forbidden`):**
  * Si el usuario autenticado no tiene rol `DOCTOR`, el servidor responde `403 Forbidden` y el cliente muestra un aviso de permisos insuficientes.
* **7a. Cita inexistente (`404 Not Found`):**
  * Si `appointmentId` no existe en base de datos, el servidor responde `404 Not Found`.
* **7b. Cita no `SCHEDULED`, ejecución duplicada o `dicomStudyUid` repetido (`409 Conflict`):**
  * Si la cita no se encuentra en estado `SCHEDULED`, ya posee una ejecución registrada o el `dicomStudyUid` ya existe en otro estudio, el servidor responde `409 Conflict` sin modificar el estado.
* **7c. Datos inválidos en servidor (`400 Bad Request`):**
  * Si algún campo obligatorio es nulo o incumple las restricciones de formato/longitud o la obligatoriedad condicional de `incidentDescription`, el servidor responde `400 Bad Request`.
* **9a. Error de conectividad o error interno (`500 Internal Server Error`):**
  * Ante un fallo de red o error inesperado del servidor, el cliente restaura el estado de los controles y muestra una alerta informativa.

---

## 5. Reglas de Negocio y Puntos de Extensión
* **RN-MED-05-01 (Seguridad y RBAC):** Solo los usuarios autenticados con rol `DOCTOR` pueden registrar la ejecución de una prueba (`D-020`).
* **RN-MED-05-02 (Estado de cita y prescripción):** Solo una cita en estado `SCHEDULED` admite el registro de ejecución. Al completarse, tanto la cita como la prescripción pasan a `COMPLETED`.
* **RN-MED-05-03 (Unicidad):** Cada cita admite como máximo una `StudyExecution` (`UNIQUE (appointment_id)`) y cada estudio DICOM se identifica de forma única (`UNIQUE (dicom_study_uid)`).
* **RN-MED-05-04 (Incidencias condicionales):** Si `hasIncidents` es `true`, `incidentDescription` es obligatorio (1 a 2000 caracteres no blancos) y el estado de la ejecución pasa a `COMPLETED_WITH_INCIDENTS`.
* **RN-MED-05-05 (Integración RIS):** Tras persistir la ejecución, se notifica al puerto simulado RIS (`IRisStudyPort`, `RES-12`).
* **Relaciones:** Requiere [[CU-ADM-04]] (cita en estado `SCHEDULED`) y habilita [[CU-MED-06]] (redacción de informe diagnóstico) y [[CU-PAC-06]] (encuesta de satisfacción).

---

## 6. Prototipo de Interfaz (Mockup)
* **Elementos principales:** Campo `ID de Cita` (`appointmentId`), selector/entrada de fecha y hora de ejecución (`executedAt`), identificador DICOM (`dicomStudyUid`), casilla/toggle de incidencias (`hasIncidents`), área de texto condicional para descripción de incidencia (`incidentDescription`), notas técnicas opcionales (`technicalNotes`), acciones (*Registrar ejecución*, *Limpiar*) y banda de estado/confirmación.
* **Archivo fuente:** [cu-med-05-mockup.puml](diagramas/cu-med-05-mockup.puml)

![Mockup de la Interfaz de Registro de Realización](img/cu-med-05-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo la disciplina de Análisis del Proceso Unificado, se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):**
  * `StudyExecutionForm` — Interfaz abstracta con el facultativo para capturar los datos de realización, gestionar la obligatoriedad condicional de la descripción de incidencia y mostrar confirmaciones o errores.
  * `RisStudyAdapter` — Puerto de frontera hacia el sistema externo RIS (`RES-12`) para notificar la realización del estudio radiológico.
* **Control (`<<control>>`):**
  * `StudyExecutionManager` — Coordina la validación de los datos de entrada, la comprobación del estado `SCHEDULED` de la cita y unicidad de `dicomStudyUid`, la creación de `StudyExecution`, la transición de `Appointment` y `Prescription` a `COMPLETED`, y la notificación al RIS.
* **Entidades (`<<entity>>`):**
  * `StudyExecution` — Registro persistente de la realización técnica (`appointmentId`, `prescriptionId`, `dicomStudyUid`, `status`, `hasIncidents`, `incidentDescription`, `technicalNotes`, `executedAt`, `recordedBy`).
  * `Appointment` — Cita diagnóstica previamente programada cuyo estado pasa a `COMPLETED`.
  * `Prescription` — Prescripción asociada a la cita cuyo estado pasa a `COMPLETED`.

### Diagrama de Clases de Análisis (BCE)
* Archivo fuente: [cu-med-05-bce.puml](diagramas/cu-med-05-bce.puml)

![Diagrama de Clases de Análisis CU-MED-05](img/cu-med-05-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)
* Archivo fuente: [cu-med-05-sequence.puml](diagramas/cu-med-05-sequence.puml)

![Diagrama de Secuencia de Análisis CU-MED-05](img/cu-med-05-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC, Contratos REST y Persistencia)

En la disciplina de Diseño, los conceptos del modelo BCE se concretan sobre los tres módulos siguiendo la arquitectura MVC y las decisiones del proyecto (`D-020`, `D-021`, `D-025`, `D-028`, `D-030`, `D-032`, `D-033`, `D-044`):

### 8.1 Backend (`servidor`)
* **Controlador REST:** `StudyExecutionController` (`@RestController`) expone `POST /api/v1/appointments/{appointmentId}/execution`, protegido por autenticación JWT y autorización de rol `DOCTOR` (`D-020`).
* **DTOs segregados (`D-028`):**
  * `StudyExecutionRequestDTO`: `executedAt` (`@NotNull`), `hasIncidents` (`@NotNull`), `incidentDescription` (`@Size(max = 2000)`), `technicalNotes` (`@Size(max = 2000)`), `dicomStudyUid` (`@NotBlank`, `@Size(max = 128)`).
  * `StudyExecutionResponseDTO`: `id`, `appointmentId`, `prescriptionId`, `dicomStudyUid`, `status` (`ExecutionStatus`), `hasIncidents`, `incidentDescription`, `technicalNotes`, `executedAt`, `recordedBy`.
* **Códigos HTTP:** `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `500 Internal Server Error`.
* **Servicios y Puertos (`D-025`):**
  * `IStudyExecutionService` / `StudyExecutionServiceImpl`: valida estado `SCHEDULED` de `Appointment`, ausencia de ejecución previa, unicidad de `dicomStudyUid`, obligatoriedad de `incidentDescription` si `hasIncidents == true`, persiste `StudyExecution`, transiciona `Appointment` y `Prescription` a `COMPLETED` (`D-044`), y notifica a `IRisStudyPort`.
  * `IRisStudyPort` / `SimulatedRisStudyAdapter` (`RES-12`).
* **Persistencia H2 (`D-021`):** Tabla `study_executions` con `UNIQUE (appointment_id)` y `UNIQUE (dicom_study_uid)`:
  ```sql
  CREATE TABLE IF NOT EXISTS study_executions (
      id BIGINT AUTO_INCREMENT PRIMARY KEY,
      appointment_id BIGINT NOT NULL UNIQUE,
      prescription_id BIGINT NOT NULL,
      dicom_study_uid VARCHAR(128) NOT NULL UNIQUE,
      status VARCHAR(30) NOT NULL,
      has_incidents BOOLEAN NOT NULL,
      incident_description VARCHAR(2000),
      technical_notes VARCHAR(2000),
      executed_at TIMESTAMP NOT NULL,
      recorded_by VARCHAR(100) NOT NULL
  );
  ```

### 8.2 Clientes (`cliente-web` y `cliente-desktop`)
* **`cliente-web` (MPA + ES6, `D-023`, `D-024`, `D-029`):** `study-execution.html`, `StudyExecutionView.js`, `StudyExecutionController.js` (`validateExecution`, `submitExecution`), reutilizando `theme.css` y enlazado desde `dashboard.html` para rol `DOCTOR`.
* **`cliente-desktop` (Swing *Humble View*, `D-030`, `D-031`, `D-032`, `D-033`):** `StudyExecutionView`, `SwingStudyExecutionView` (con `UiTheme` y `RoundedButton`), `StudyExecutionController`, `StudyExecutionApiClient`, `HttpStudyExecutionApiClient` (`HttpClient` JDK 21 + Jackson + `TokenStore`) y `StudyExecutionApiException`.

### Diagrama de Clases de Diseño
* Archivo fuente: [cu-med-05-classes.puml](diagramas/cu-med-05-classes.puml)

![Diagrama de Clases de Diseño CU-MED-05](img/cu-med-05-classes.png)
