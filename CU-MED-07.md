# CU-MED-07: Consultar informes e imágenes DICOM

## 1. Identificación y Alcance

* **Identificador:** CU-MED-07
* **Issue de GitHub:** [#67](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/67)
* **Nombre:** Consulta de informes e imágenes DICOM de un paciente.
* **Requisito Funcional asociado:** RF-MED-07 (Consultar informes e imágenes de pacientes).
* **Fase PUD / Iteración:** Elaboración / It09.
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`.
* **Actor Principal:** Médico / Personal facultativo (rol `DOCTOR`).
* **Actores Secundarios / Sistemas Externos:** Servidor Backend (API REST Spring Boot); PACS / servidor WADO (puerto simulado `RES-12`); sistema de autenticación (CU-COM-01).

---

## 2. Descripción General

Permite al facultativo autenticado consultar el historial de estudios radiológicos de un paciente y abrir un estudio concreto para visualizar sus metadatos DICOM, las referencias WADO a las imágenes y el informe diagnóstico asociado. El sistema recupera los estudios del registro de ejecución de pruebas del CU-MED-05 (`StudyExecution`), los enriquece con la cita (`Appointment`), la prescripción (`Prescription`) y el procedimiento (`Procedure`), y completa la información del informe y del PACS mediante el puerto `IPacsClientPort`, implementado en esta iteración por un adaptador simulado y determinista (`SimulatedPacsClientAdapter`, `RES-12`).

Toda consulta autorizada queda registrada de forma inmutable en la tabla `imaging_access_logs`, indicando el paciente, el estudio (cuando aplique), el facultativo, el tipo de acción (`LIST_STUDIES` o `VIEW_DICOM`) y la fecha/hora de acceso. Este registro da cumplimiento al requisito de trazabilidad y auditoría de datos clínicos (`RNF-06`).

El alcance de esta iteración comprende el listado de estudios e informes, la consulta del detalle DICOM/WADO, la visualización del informe y una previsualización simulada del estudio. Quedan fuera del alcance la redacción y emisión del informe diagnóstico (CU-MED-06), su firma digital (CU-MED-11), la descarga y el almacenamiento de ficheros DICOM binarios y el renderizado clínico completo con herramientas de medición, ventana/nivel o reconstrucción 3D.

---

## 3. Condiciones de Ejecución

### Precondiciones

1. El usuario ha iniciado sesión mediante CU-COM-01 y dispone de un token JWT válido con rol `DOCTOR` (`D-020`).
2. El paciente existe en el sistema (`Patient`).
3. El paciente tiene, al menos, una prueba realizada registrada como `StudyExecution` (CU-MED-05), o se acepta un historial vacío como resultado válido.
4. El puerto PACS/WADO simulado está disponible para la consulta del detalle de un estudio.
5. La aplicación cliente (web o desktop) dispone de conectividad con la API REST del servidor.

### Postcondiciones

* **Postcondición de Éxito:**
  * El servidor devuelve `200 OK` con el listado de estudios o con el detalle DICOM solicitado.
  * Se inserta un registro inmutable en `imaging_access_logs`: `LIST_STUDIES` para la consulta del historial (con `study_uid` nulo) y `VIEW_DICOM` para la consulta del detalle (con el `study_uid` consultado).
  * El cliente muestra el listado de estudios o el visor con los metadatos, el informe y la previsualización del estudio.
  * La operación no modifica citas, prescripciones ni ejecuciones de prueba.

* **Postcondición de Fallo:**
  * No se devuelven datos clínicos ni se muestra el visor.
  * No se registra un acceso clínico cuando la petición no está autorizada o no supera la validación.
  * Si falla la persistencia de la auditoría, la transacción se revierte y se devuelve `500 Internal Server Error`; no se entrega contenido sin trazabilidad.
  * Si falla la comunicación con el PACS, el detalle devuelve `502 Bad Gateway` y el cliente muestra un mensaje descriptivo sin bloquear la aplicación.
  * El cliente conserva el contexto de búsqueda para permitir reintentar la consulta.

---

## 4. Flujo de Eventos

### Flujo Principal (Consulta del historial y visualización del estudio DICOM)

1. El **Médico** abre la opción "Informes e imágenes" desde el panel principal de la aplicación cliente (web o desktop).
2. La **Aplicación Cliente** comprueba que existe un token JWT en la sesión; si no existe, redirige al inicio de sesión (CU-COM-01).
3. El **Actor** introduce o selecciona el identificador del paciente (`patientId`).
4. La **Aplicación Cliente** valida en local que `patientId` es un entero positivo y no vacío.
5. La **Aplicación Cliente** envía `GET /api/v1/patients/{patientId}/imaging-studies` con la cabecera `Authorization: Bearer <token>`.
6. El **Servidor** valida el token JWT y comprueba que el usuario tiene rol `DOCTOR`.
7. El **Servidor** valida `patientId` y comprueba que el paciente existe.
8. El **Servidor** recupera las ejecuciones de prueba del paciente (`StudyExecution`), las enriquece con la cita (`Appointment`), la prescripción (`Prescription`) y el procedimiento (`Procedure`), y obtiene del PACS el resumen del informe de cada estudio.
9. El **Servidor** registra el acceso `LIST_STUDIES` en `imaging_access_logs`.
10. El **Servidor** responde `200 OK` con la lista de estudios ordenada por fecha de realización descendente.
11. La **Aplicación Cliente** muestra la tabla de estudios e informes. Si la lista está vacía, muestra un estado vacío informativo ("El paciente no tiene estudios registrados").
12. El **Actor** selecciona un estudio del listado.
13. La **Aplicación Cliente** valida en local que `studyUid` no está vacío y no supera los 128 caracteres.
14. La **Aplicación Cliente** envía `GET /api/v1/imaging-studies/{studyUid}/dicom` con la cabecera `Authorization: Bearer <token>`.
15. El **Servidor** valida el token, comprueba el rol `DOCTOR`, valida `studyUid` y localiza la ejecución de prueba correspondiente.
16. El **Servidor** consulta el puerto PACS (`IPacsClientPort.fetchDicomStudy`) para obtener los metadatos DICOM, las URLs WADO y el informe.
17. El **Servidor** registra el acceso `VIEW_DICOM` en `imaging_access_logs` y responde `200 OK` con el detalle del estudio.
18. La **Aplicación Cliente** muestra los metadatos (modalidad, número de series), el informe (texto, autor y fecha de firma) y la previsualización del estudio con las referencias WADO. Si `instanceUrls` está vacío, muestra el informe y un aviso de "sin imágenes disponibles" sin tratar la respuesta como un error.

### Flujos Alternativos y Excepciones

* **2a. Sesión no válida o token expirado (`401 Unauthorized`):**
  * Si falta la cabecera `Authorization` o el token JWT es inválido o está expirado, el servidor responde `401 Unauthorized` y el cliente redirige al inicio de sesión (CU-COM-01).

* **4a. Validación local incorrecta de `patientId`:**
  * Valores vacíos, no numéricos, `NaN` o menores o iguales que cero: el cliente marca el campo y no envía la petición.

* **6a. Rol no autorizado (`403 Forbidden`):**
  * Si el usuario autenticado no tiene rol `DOCTOR`, el servidor responde `403 Forbidden` y el cliente muestra un aviso de acceso denegado. No se registra acceso clínico.

* **7a. `patientId` inválido en servidor (`400 Bad Request`):**
  * `patientId` nulo o menor o igual que cero: el servidor responde `400 Bad Request`.

* **7b. Paciente inexistente (`404 Not Found`):**
  * El servidor responde `404 Not Found` y el cliente muestra el error correspondiente.

* **8a. Paciente sin estudios:**
  * El servidor responde `200 OK` con una lista vacía `[]` y registra el acceso `LIST_STUDIES`. El cliente muestra el estado vacío.

* **8b. PACS no disponible durante el listado:**
  * El servidor devuelve los estudios locales con `reportStatus = "UNAVAILABLE"` y los campos de informe a `null`, y registra un aviso. El listado no se bloquea por un fallo del PACS. El detalle del estudio sí devolverá `502` si el PACS sigue caído.

* **13a. Validación local incorrecta de `studyUid`:**
  * Cadena vacía, compuesta solo por espacios o de más de 128 caracteres: el cliente marca el campo y no envía la petición.

* **15a. `studyUid` inválido en servidor (`400 Bad Request`):**
  * Cadena vacía, compuesta solo por espacios o de más de 128 caracteres: el servidor responde `400 Bad Request`.

* **15b. Estudio inexistente (`404 Not Found`):**
  * No existe ninguna `StudyExecution` con ese `dicomStudyUid` o el PACS no lo reconoce: el servidor responde `404 Not Found`.

* **16a. Fallo de comunicación o respuesta inválida del PACS (`502 Bad Gateway`):**
  * *Timeout*, error de conexión, respuesta malformada o error del servidor PACS: el servidor responde `502 Bad Gateway` y no entrega datos parciales.

* **17a. Error de persistencia de la auditoría (`500 Internal Server Error`):**
  * La transacción se revierte y el servidor responde `500 Internal Server Error`. No se entrega contenido clínico sin registro de acceso.

* **18a. Error inesperado en el cliente:**
  * El cliente muestra un mensaje genérico, mantiene el contexto y permite reintentar la consulta.

---

## 5. Reglas de Negocio y Puntos de Extensión

* **RN-MED-07-01 (Seguridad y RBAC):** Solo los usuarios autenticados con rol `DOCTOR` pueden consultar informes e imágenes. Cualquier otro rol autenticado recibe `403 Forbidden`; la ausencia o invalidez del token produce `401 Unauthorized` (`D-020`).
* **RN-MED-07-02 (Identificador de paciente):** `patientId` debe ser un entero positivo. Un valor nulo, cero o negativo se rechaza con `400 Bad Request`.
* **RN-MED-07-03 (Identificador de estudio):** `studyUid` debe ser una cadena no vacía, sin espacios en blanco que la dejen vacía y de longitud máxima 128 caracteres. No se impone el patrón numérico DICOM en esta iteración para permitir identificadores simulados; un UID no vacío que no exista se resuelve con `404 Not Found`.
* **RN-MED-07-04 (Pertenencia del estudio):** El detalle se consulta por `studyUid`; el servidor comprueba que existe una ejecución de prueba asociada. No se permite consultar un estudio que no esté registrado en el sistema.
* **RN-MED-07-05 (Trazabilidad obligatoria):** Toda consulta autorizada y completada genera un registro inmutable en `imaging_access_logs` (`RNF-06`). El registro se realiza en la misma transacción que la consulta.
* **RN-MED-07-06 (Estados del informe):** El listado puede devolver `SIGNED`, `PENDING` o `UNAVAILABLE`. El médico puede ver informes firmados y pendientes; el acceso del paciente a informes (CU-PAC-04) queda limitado a los firmados.
* **RN-MED-07-07 (Degradación del listado):** Un fallo del PACS no impide devolver el historial local de estudios; los campos de informe se marcan como no disponibles. El detalle sí exige una respuesta válida del PACS.
* **RN-MED-07-08 (Lista vacía válida):** Un paciente sin estudios devuelve `200 OK` con `[]`, no `404`.
* **RN-MED-07-09 (Orden del historial):** Los estudios se ordenan por `studyDate` descendente (el más reciente primero).
* **RN-MED-07-10 (Visor simulado):** Las `instanceUrls` son referencias WADO; en esta iteración el cliente no descarga binarios DICOM ni implementa un renderizador clínico completo. El visor muestra metadatos, informe y una previsualización/placeholder.
* **RN-MED-07-11 (Sin modificación de datos clínicos):** La consulta es de solo lectura; no altera citas, prescripciones ni ejecuciones.
* **Relaciones:** Depende de CU-COM-01 (autenticación), CU-MED-05 (registro de realización y `dicomStudyUid`), CU-MED-06 (informe diagnóstico), CU-MED-11 (firma del informe) y CU-ADM-04 (cita asociada al estudio). Es precondición de CU-PAC-04 (consulta del historial de pruebas e informes por el paciente, limitada a informes firmados). Está relacionado con CU-MED-01 (prescripción), CU-ADM-10 (consulta de pacientes) y CU-SYS-02 (catálogo de pruebas).

---

## 6. Prototipo de Interfaz (Mockup)

* **Elementos principales:** Campo de identificador de paciente (`patientId`), botón "Buscar", tabla de estudios con fecha, prueba (`testTypeName`), estado del informe (`reportStatus`), resumen (`reportSummary`) y número de imágenes (`dicomImageCount`); panel de detalle con `studyUid`, modalidad, número de series, fecha, informe (`reportText`, `signedBy`, `signedAt`), visor DICOM simulado y referencias WADO (`instanceUrls`); acciones "Buscar", "Abrir estudio", "Actualizar" y "Volver"; estados de carga, listado vacío y errores `400`, `401`, `403`, `404`, `502` y `500`.
* **Archivo fuente:** [cu-med-07-mockup.puml](diagramas/cu-med-07-mockup.puml).

![Mockup de la consulta de informes e imágenes DICOM](img/cu-med-07-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):**
  * `ImagingViewerView`: interfaz con el facultativo para introducir el paciente, mostrar el listado de estudios, seleccionar un estudio y visualizar el informe y la previsualización DICOM.
  * `PacsAdapter`: puerto de frontera hacia el PACS/WADO externo (simulado, `RES-12`) para recuperar metadatos, URLs de instancias e informe.

* **Control (`<<control>>`):** `ImagingStudyManager`: coordina la validación de parámetros, la comprobación del paciente y del estudio, la consulta al PACS, la proyección de DTOs y el registro de auditoría.

* **Entidades (`<<entity>>`):**
  * `StudyExecution`: ejecución registrada de la prueba; aporta `dicomStudyUid`, `appointmentId`, `prescriptionId`, `executedAt` y `recordedBy`.
  * `Appointment`: cita asociada al estudio; aporta el paciente y la fecha programada.
  * `Prescription`: prescripción que originó la prueba; aporta la prioridad y el tipo de prueba.
  * `Procedure`: procedimiento del catálogo; aporta el nombre de la prueba y la modalidad.
  * `Patient`: paciente cuyo historial se consulta.
  * `ImagingStudy` y `DiagnosticReport`: conceptos de análisis del estudio y del informe. En el diseño se materializan en `StudyExecution` y en los DTOs devueltos por el PACS simulado, sin crear nuevas tablas de estudio o informe en esta iteración.
  * `ImagingAccessLog`: registro inmutable de cada acceso clínico.

* **Relaciones:**
  * `Patient 1 — * Appointment`.
  * `Appointment 1 — 1 StudyExecution`.
  * `Prescription 1 — 1 Appointment`.
  * `Procedure 1 — * Prescription`.
  * `StudyExecution 1 — * ImagingAccessLog` (por `studyUid`).
  * `Patient 1 — * ImagingAccessLog`.

### Diagrama de Clases de Análisis (BCE)

* Archivo fuente: [cu-med-07-bce.puml](diagramas/cu-med-07-bce.puml).

![Diagrama de clases de análisis (BCE)](img/cu-med-07-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)

* Archivo fuente: [cu-med-07-sequence.puml](diagramas/cu-med-07-sequence.puml).

![Diagrama de secuencia de análisis](img/cu-med-07-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)

### 8.1 Contrato de los endpoints

#### `GET /api/v1/patients/{patientId}/imaging-studies`

Requiere JWT con rol `DOCTOR`.

**Response `200 OK` (JSON):**

```json
[
  {
    "studyUid": "1.2.840.113619.2.55.3.604688119.868.1700000001.1",
    "appointmentId": 5001,
    "prescriptionId": 1001,
    "testTypeName": "Angio-TC",
    "studyDate": "2026-12-01T10:50:00",
    "reportId": 8001,
    "reportStatus": "SIGNED",
    "reportSummary": "Sin signos de tromboembolismo pulmonar agudo.",
    "dicomImageCount": 124
  }
]
```

* Lista vacía `[]` si el paciente no tiene estudios.
* Ordenada por `studyDate` descendente.

#### `GET /api/v1/imaging-studies/{studyUid}/dicom`

Requiere JWT con rol `DOCTOR`.

**Response `200 OK` (JSON):**

```json
{
  "studyUid": "1.2.840.113619.2.55.3.604688119.868.1700000001.1",
  "patientId": 101,
  "modality": "CT",
  "seriesCount": 3,
  "instanceUrls": [
    "/api/v1/pacs/wado?studyUid=1.2.840.113619.2.55.3.604688119.868.1700000001.1&instance=1"
  ],
  "reportText": "Estudio angio-TC torácico sin defectos de repleción...",
  "signedBy": "dr.martinez",
  "signedAt": "2026-12-01T14:20:00Z"
}
```

**Respuestas de error:**

* `400 Bad Request`: `patientId` nulo o menor o igual que cero; `studyUid` vacío, compuesto solo por espacios o de más de 128 caracteres.
* `401 Unauthorized`: token JWT ausente, malformado o expirado (`D-020`).
* `403 Forbidden`: usuario autenticado sin rol `DOCTOR`.
* `404 Not Found`: paciente inexistente o `studyUid` inexistente en el sistema o en el PACS.
* `502 Bad Gateway`: error de comunicación, *timeout* o respuesta inválida del PACS externo.
* `500 Internal Server Error`: error inesperado de persistencia o de auditoría.

**Interfaces Java (`servidor`):**

```java
public interface IImagingStudyService {
    List<ImagingStudySummaryDTO> getPatientImagingStudies(Long patientId, String doctorUsername);
    DicomStudyDetailDTO getDicomStudyDetail(String studyUid, String doctorUsername);
}

public interface IPacsClientPort {
    ImagingReportSummaryDTO fetchReportSummary(String studyUid);
    DicomStudyDetailDTO fetchDicomStudy(String studyUid);
}
```

> **Nota de diseño:** la issue define `IPacsClientPort` con `fetchDicomStudy`. Se añade `fetchReportSummary` para que el listado no cargue las series completas y se respete `RNF-CAL-05` (carga bajo demanda). El adaptador simulado implementa ambos métodos de forma determinista. Esta ampliación se registrará en `DECISIONS.md` si el equipo la aprueba.

### 8.2 Cliente web

* **Vista:** `imaging-viewer.html` (MPA, `D-024`), con estructura semántica HTML5 y diseño *responsive mobile-first* (`D-009`, `D-023`).
* **Estilos:** `theme.css` (`D-029`) y estilos específicos de la pantalla.
* **Vista JS:** `ImagingViewerView.js` con `renderStudies(list)`, `renderDicomViewer(detail)`, `showLoading()`, `showEmptyState()`, `showValidationError(message)` y `showError(message)`.
* **Controlador:** `ImagingViewerController.js` (ES6) con:
  * `init()`: comprueba el token en `sessionStorage` (`D-020`), enlaza eventos y carga el estado inicial.
  * `loadPatientStudies(patientId)`: valida `patientId > 0`, invoca `GET /api/v1/patients/{patientId}/imaging-studies` y renderiza el listado o el estado vacío.
  * `loadDicomStudy(studyUid)`: valida `studyUid` (no vacío, ≤ 128), invoca `GET /api/v1/imaging-studies/{studyUid}/dicom` y renderiza el detalle.
  * Mapeo de errores: `401` → redirección a `index.html`; `403`, `404`, `502` y `500` → mensaje en la vista.
* **Entrada:** `imaging-viewer.js` como *bootstrap* de la página, siguiendo el patrón de `appointment-assign.js`.
* **Enlace desde el panel:** añadir el módulo "Informes e imágenes" en `UserRole.js` para el rol `DOCTOR`, con ruta `imaging-viewer.html`. El `dashboard.html` lo renderiza a partir de ese modelo.

### 8.3 Cliente de escritorio

* **Vista (Humble View, `D-030`):** interfaz `ImagingViewerView` y clase pasiva `SwingImagingViewerView`, reutilizando `UiTheme` y `RoundedButton` (`D-031`).
* **Controlador:** `ImagingViewerController` con:
  * `loadPatientStudies(String patientIdInput)`: valida localmente, invoca el cliente HTTP en `asyncExecutor` y actualiza la vista en `uiExecutor`.
  * `loadDicomStudy(String studyUid)`: valida localmente, invoca el cliente HTTP y actualiza el visor.
  * Métodos de vista: `displayStudies(List<ImagingStudySummaryDTO>)`, `displayDicomStudy(DicomStudyDetailDTO)`, `showValidationError(String)`, `showError(String)` y `setLoading(boolean)`.
* **Cliente HTTP (`D-032`):** interfaz `ImagingApiClient` e implementación `HttpImagingApiClient` con `HttpClient` de JDK 21, Jackson y `TokenStore` para la cabecera `Authorization: Bearer <token>`.
* **Excepción tipada:** `ImagingApiException` con el código HTTP y el mensaje del servidor.
* **DTOs:** `ImagingStudySummaryDTO` y `DicomStudyDetailDTO` (mismos campos que el contrato REST).
* **Enlace desde el panel:** añadir la opción "Informes e imágenes" en `AppNavigator` para el rol `DOCTOR`.

### 8.4 Servidor

* **API:** `ImagingStudyController` (`@RestController`) expone:
  * `GET /api/v1/patients/{patientId}/imaging-studies`.
  * `GET /api/v1/imaging-studies/{studyUid}/dicom`.
* **Seguridad (patrón vigente en `develop`):** `ImagingAuthInterceptor` implementa `HandlerInterceptor`, valida el `Authorization: Bearer` con `JwtTokenProvider` (`D-020`), exige rol `DOCTOR` y publica el usuario autenticado como atributo `authUsername`. Se registra mediante `ImagingWebConfig` para ambas rutas. Los errores se traducen con `UnauthorizedException` (401) y `ForbiddenAccessException` (403), ya mapeadas en `GlobalExceptionHandler`.
* **Servicio:** interfaz `IImagingStudyService` (`D-025`) e implementación `ImagingStudyServiceImpl`.
* **Puerto PACS:** `IPacsClientPort` y adaptador simulado `SimulatedPacsClientAdapter` (`RES-12`, `RNF-03`), determinista a partir del `studyUid`.
* **Persistencia:**
  * `StudyExecutionRepository`: consulta de estudios por paciente y búsqueda por `dicomStudyUid`.
  * `AppointmentRepository`, `PrescriptionRepository`, `ProcedureRepository` y `PatientRepository` para enriquecer el listado.
  * `ImagingAccessLogRepository` para la auditoría.
* **DTOs (`D-028`):**
  * `ImagingStudySummaryDTO`: `studyUid`, `appointmentId`, `prescriptionId`, `testTypeName`, `studyDate`, `reportId`, `reportStatus`, `reportSummary`, `dicomImageCount`.
  * `DicomStudyDetailDTO`: `studyUid`, `patientId`, `modality`, `seriesCount`, `instanceUrls`, `reportText`, `signedBy`, `signedAt`.
  * `ImagingReportSummaryDTO` (interno del puerto PACS): `reportId`, `reportStatus`, `reportSummary`, `dicomImageCount`.
* **Enumerado:** `ImagingAccessAction` (`LIST_STUDIES`, `VIEW_DICOM`) para `action_type`.
* **Excepciones:** `PacsIntegrationException` (502), `EntityNotFoundException` (404), `IllegalArgumentException` (400), `UnauthorizedException` (401) y `ForbiddenAccessException` (403). `GlobalExceptionHandler` incorpora el mapeo de `PacsIntegrationException` a `502 Bad Gateway`.
* **Lógica del servicio:**
  1. Validar `patientId` y `doctorUsername`.
  2. Comprobar que el paciente existe (`PatientRepository.existsById`).
  3. Recuperar las `StudyExecution` del paciente mediante una consulta que cruza `appointment_id` con `Appointment.patientId`.
  4. Para cada estudio, cargar `Appointment`, `Prescription` y `Procedure`, y solicitar al PACS el resumen del informe.
  5. Ordenar por `executedAt` descendente y proyectar `ImagingStudySummaryDTO`.
  6. Guardar `ImagingAccessLog` con `actionType = LIST_STUDIES` y `studyUid = null`.
  7. Para el detalle: localizar `StudyExecution` por `dicomStudyUid`; si no existe, `404`; invocar `fetchDicomStudy`; si falla, `502`; guardar `VIEW_DICOM`; devolver el DTO.

### 8.5 Esquema relacional de persistencia (JPA / H2)

La única tabla nueva de este caso de uso es la de auditoría de accesos. Los estudios se apoyan en `study_executions`, ya creada por CU-MED-05.

```sql
CREATE TABLE IF NOT EXISTS imaging_access_logs (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    patient_id BIGINT NOT NULL,
    study_uid VARCHAR(128),
    doctor_username VARCHAR(100) NOT NULL,
    action_type VARCHAR(30) NOT NULL,
    accessed_at TIMESTAMP NOT NULL
);

CREATE INDEX idx_imaging_access_patient_date
    ON imaging_access_logs (patient_id, accessed_at);

CREATE INDEX idx_imaging_access_study
    ON imaging_access_logs (study_uid);
```

* **Restricciones de integridad:**
  * `action_type` registra `LIST_STUDIES` o `VIEW_DICOM`.
  * `study_uid` es nulo en las consultas de listado y obligatorio en las de detalle (validado en el servicio).
  * Cada consulta autorizada genera un registro inmutable; no se actualiza ni se elimina.
* **Relación con CU-MED-05:** `study_executions` mantiene `UNIQUE (appointment_id)` y `UNIQUE (dicom_study_uid)`, lo que garantiza que cada cita tenga como máximo una ejecución y que el `studyUid` sea único.

```sql
-- Tabla existente de CU-MED-05, referencia para el join del listado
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

### 8.6 Diagrama de clases de diseño

* Archivo fuente: [cu-med-07-classes.puml](diagramas/cu-med-07-classes.puml).
* Imagen: `img/cu-med-07-classes.png`.

![Diagrama de clases de diseño](img/cu-med-07-classes.png)
