# CU-MED-01: Solicitar/prescribir prueba diagnóstica

## 1. Identificación y Alcance
* **Identificador:** CU-MED-01
* **Issue de GitHub:** [#71](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/issues/71)
* **Nombre:** Solicitar/prescribir prueba diagnóstica
* **Requisito Funcional asociado:** RF-MED-01 (Solicitar/prescribir prueba diagnóstica)
* **Fase PUD / Iteración:** Elaboración / It06 - Ronda 2 (Línea Base de la Arquitectura)
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`
* **Actores Principales:** Médico prescriptor (usuario autenticado con rol `DOCTOR`)
* **Actores Secundarios / Sistemas Externos:** Paciente (sujeto de la prescripción, referenciado por `patientId`), Servidor Backend (API REST Spring Boot), HCE y HIS (adaptador simulado `RES-12`)

---

## 2. Descripción General
Permite al facultativo autorizado solicitar una prueba diagnóstica para un paciente censado, seleccionando una modalidad activa del catálogo, indicando la prioridad (*urgente*, *preferente* o *normal*) y aportando los datos clínicos y la justificación médica que sustentan la indicación. La orden se persiste en estado `PENDING_APPOINTMENT`, se notifica al puerto simulado de integración con HCE/HIS (`RES-12`) y queda disponible para los casos de uso posteriores de citación, ejecución e informe.

---

## 3. Condiciones de Ejecución

### Precondiciones
1. El usuario debe estar autenticado ([[CU-COM-01]]) y disponer de un token JWT válido con rol `DOCTOR` (D-020).
2. Debe existir un paciente activo en el censo, identificable por `patientId` (D-026).
3. Debe existir una modalidad diagnóstica activa en el catálogo, identificable por `testTypeId` (`active = true`, D-035).
4. La aplicación cliente (web o desktop) debe disponer de conectividad de red con la API REST del módulo servidor y con el puerto simulado HCE/HIS (`RES-12`).

### Postcondiciones
* **Postcondición de Éxito:**
  * Se crea una prescripción con identificador generado, `status = PENDING_APPOINTMENT` y marca temporal `createdAt`.
  * Se envía una única notificación de la nueva orden médica al puerto simulado de HCE/HIS (`RES-12`).
  * El servidor responde `201 Created` con los datos de la prescripción y el cliente muestra la confirmación al facultativo.
* **Postcondición de Fallo:**
  * No se persiste ni notifica ninguna prescripción; el censo y el catálogo permanecen sin cambios.
  * El cliente conserva los datos introducidos y muestra el mensaje correspondiente (datos inválidos `400`, sesión expirada `401`, rol no autorizado `403`, paciente o prueba inexistente `404` o fallo de conexión/servidor `500`).

---

## 4. Flujo de Eventos

### Flujo Principal (Registro de prescripción válida)
1. El **Actor** (Médico prescriptor) accede a la vista "Solicitar prueba diagnóstica" desde el panel principal de la aplicación cliente (web o desktop).
2. La **Aplicación Cliente** verifica localmente la sesión activa y el rol `DOCTOR` en el token JWT.
3. La **Aplicación Cliente** muestra los pacientes disponibles y el catálogo de modalidades activas, obtenidos de los endpoints de censo y catálogo ya existentes ([[CU-ADM-10]], [[CU-SYS-02]]); no da de alta ni modifica ninguno de ellos.
4. El **Actor** selecciona el paciente (`patientId`) y el tipo de prueba (`testTypeId`), elige la prioridad (`URGENT`, `PREFERENT` o `NORMAL`) y escribe los datos clínicos, la justificación médica y, opcionalmente, las observaciones.
5. La **Aplicación Cliente** valida en local los identificadores, la prioridad y las longitudes de los campos de texto y envía `POST /api/v1/prescriptions` con la cabecera `Authorization: Bearer <token>`.
6. El **Servidor** valida el token JWT y comprueba que el rol sea `DOCTOR`.
7. El **Servidor** comprueba que el paciente, el facultativo (`doctorUsername`) y la modalidad diagnóstica existen y están activos.
8. El **Servidor** persiste la prescripción en estado `PENDING_APPOINTMENT` y notifica la nueva orden al puerto simulado de HCE/HIS (`RES-12`).
9. El **Servidor** responde con código HTTP `201 Created` y `PrescriptionResponseDTO`, incluido el identificador generado.
10. La **Aplicación Cliente** muestra la confirmación al facultativo y deja el formulario listo para una nueva solicitud.

### Flujos Alternativos y Excepciones
* **5a. Validación local fallida:**
  * Si algún identificador no es positivo, la prioridad no está en el catálogo permitido o los textos exceden/faltan a sus límites, el cliente bloquea la petición, resalta los campos y muestra un aviso en pantalla.
* **6a. Sesión ausente, expirada o inválida (401 Unauthorized):**
  * Si falta la cabecera `Authorization` o el token JWT es inválido o está expirado, el servidor responde `401 Unauthorized`. El cliente limpia la sesión y redirige al inicio de sesión ([[CU-COM-01]]).
* **6b. Rol no autorizado (403 Forbidden):**
  * Si el usuario autenticado no tiene rol `DOCTOR` (por ejemplo, `PATIENT` o `ADMIN`), el servidor bloquea la petición y responde `403 Forbidden`. El cliente muestra un aviso de acceso restringido.
* **7a. Paciente o modalidad no disponible (404 Not Found):**
  * Si `patientId` o `testTypeId` no existe o está dado de baja, el servidor responde `404 Not Found` con mensaje descriptivo y no crea la prescripción.
* **7b. Datos clínicos o prioridad inválidos en servidor (400 Bad Request):**
  * Si `clinicalData` o `medicalJustification` están vacíos, son demasiado cortos (< 10 caracteres) o exceden 2000 caracteres, si `observations` supera 1000 caracteres o si la prioridad no es válida, el servidor responde `400 Bad Request` sin persistir nada.
* **9a. Error de conectividad o error interno (500 Internal Server Error):**
  * Ante un fallo de red, timeout o error inesperado en el servidor, el cliente restaura el estado de los controles y muestra una alerta informativa; no muestra confirmación de la prescripción.
* **9b. Respuesta inesperada del servidor:**
  * Si el cuerpo de la respuesta `201` no puede deserializarse, el cliente muestra el mismo aviso de fallo que en `9a` y permite reintentar, sin dar por registrada la orden.

---

## 5. Reglas de Negocio y Filtrado
* **RN-MED-01-01 (Seguridad y acceso):** Solo los usuarios con rol `DOCTOR` pueden prescribir pruebas; la autorización se verifica en el cliente y se revalida en el servidor (D-020).
* **RN-MED-01-02 (Paciente válido):** El paciente debe existir y estar activo en el censo; se referencia por `patientId`, nunca mediante datos personales introducidos manualmente (D-026).
* **RN-MED-01-03 (Modalidad válida):** La modalidad debe existir y estar activa en el catálogo; una modalidad dada de baja no admite nuevas prescripciones (D-035).
* **RN-MED-01-04 (Prioridad):** La prioridad es obligatoria y solo admite los valores `URGENT`, `PREFERENT` y `NORMAL`.
* **RN-MED-01-05 (Datos clínicos y justificación):** `clinicalData` y `medicalJustification` son obligatorios, tienen entre 10 y 2000 caracteres y no se aceptan cadenas formadas solo por espacios.
* **RN-MED-01-06 (Observaciones):** `observations` es opcional (`null` o cadena vacía) y no supera los 1000 caracteres.
* **RN-MED-01-07 (Estado inicial):** Toda prescripción se crea con `status = PENDING_APPOINTMENT`; la citación, la ejecución y el informe quedan fuera de este caso de uso.
* **RN-MED-01-08 (Integración):** Cada prescripción creada notifica una sola vez al puerto simulado de HCE/HIS (`RES-12`) y solo después de haberse persistido correctamente.

---

## 6. Diagrama de Caso de Uso y Prototipo de Interfaz (Mockup)

### Diagrama de Caso de Uso
* **Archivo fuente:** [cu-med-01.puml](diagramas/cu-med-01.puml)

![Diagrama de Caso de Uso CU-MED-01](img/cu-med-01.png)

### Mockup de Interfaz
* **Elementos principales:** Selector de paciente activo, selector de modalidad diagnóstica activa, selector de prioridad (*URGENT*, *PREFERENT*, *NORMAL*), áreas de texto para datos clínicos, justificación médica y observaciones opcionales, acciones (*Solicitar prueba*, *Cancelar*) y banda de confirmación con identificador y estado `PENDING_APPOINTMENT`.
* **Archivo fuente:** [cu-med-01-mockup.puml](diagramas/cu-med-01-mockup.puml)

![Mockup de Solicitud de Prueba Diagnóstica](img/cu-med-01-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)
Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos independientes de la tecnología mediante el patrón **BCE (Boundary - Control - Entity)**:

* **Frontera (`<<boundary>>`):**
  * `PrescriptionForm` — Captura la selección de paciente y modalidad, la prioridad y los datos clínicos; valida entradas básicas y muestra errores, avisos y la confirmación de la prescripción.
  * `HceHisAdapter` — Frontera hacia HCE/HIS (puerto simulado `RES-12`) para notificar la creación de la orden médica sin acoplar el análisis al protocolo de integración.
* **Control (`<<control>>`):**
  * `PrescriptionManager` — Coordina el caso de uso: revalida la autorización `DOCTOR`, verifica las reglas de negocio, comprueba que el paciente y la modalidad estén activos, crea la prescripción en estado `PENDING_APPOINTMENT` y dispara la notificación. El facultativo se obtiene de la sesión (`doctorUsername`) y se materializa como `doctorId`.
* **Entidades (`<<entity>>`):**
  * `Prescription` — Concepto central con `id`, referencias a `patientId`, `doctorId` y `testTypeId`, `priority`, `status`, `clinicalData`, `medicalJustification`, `observations` y `createdAt`.
  * `Patient` — Entidad censal activa referenciada por `patientId`; se consulta desde el catálogo existente sin dar de alta ni modificar pacientes (D-026).
  * `TestType` — Entidad del catálogo de pruebas con `id`, `name`, `type` (modalidad, D-038) y `active` (D-035); una modalidad dada de baja no admite nuevas prescripciones.

### Diagrama de Clases de Análisis (BCE)
* **Archivo fuente:** [cu-med-01-bce.puml](diagramas/cu-med-01-bce.puml)

![Diagrama de Clases de Análisis BCE](img/cu-med-01-bce.png)

### Diagrama de Secuencia de Análisis
* **Archivo fuente:** [cu-med-01-sequence.puml](diagramas/cu-med-01-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-med-01-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC, Contratos REST y Persistencia)

En la disciplina de Diseño se traducen los conceptos de análisis a componentes tecnológicos concretos por módulo:

* **Módulo Servidor (`servidor/`):**
  * **Controlador (`PrescriptionController`):** Expone `POST /api/v1/prescriptions` restringido a JWT con rol `DOCTOR` (`D-020`); responde `201 Created`, `400`, `401`, `403`, `404` y `500`.
  * **DTOs (`D-028`):**
    * `PrescriptionCreateRequestDTO`: `patientId`, `testTypeId`, `priority`, `clinicalData`, `medicalJustification`, `observations`, con Bean Validation (`@NotNull`, `@Positive`, `@NotBlank`, `@Size`).
    * `PrescriptionResponseDTO`: `id`, `patientId`, `doctorId`, `testTypeId`, `priority`, `status`, `clinicalData`, `medicalJustification`, `observations`, `createdAt`.
  * **Servicios (`D-025`, `D-026`, `D-035`):** Interfaz `IPrescriptionService` e implementación `PrescriptionServiceImpl` (`@Transactional`) que valida la solicitud, verifica paciente activo, facultativo (`UserRepository`) y modalidad activa del catálogo (`ProcedureRepository` con `active = true`), persiste la orden con `status = PENDING_APPOINTMENT` y notifica mediante `IHceIntegrationPort`.
  * **Integración (`D-013`, `RES-12`):** `SimulatedHceIntegrationAdapter` implementa `IHceIntegrationPort`; la notificación a HCE/HIS se simula sin dependencias de red reales.
  * **Persistencia H2/JPA (`D-021`, `D-026`, `D-035`):** Entidad `Prescription` (tabla `prescriptions`), enumerados `PrescriptionPriority` y `PrescriptionStatus`, repositorio `PrescriptionRepository` y DDL previsto en `servidor/src/main/resources/schema.sql` (o generación por `ddl-auto=update`). `observations` es el único campo opcional y `status` se inicializa siempre en `'PENDING_APPOINTMENT'`.
  * **Gestión de errores:** `GlobalExceptionHandler` traduce Bean Validation/`IllegalArgumentException` a `400`, `ResourceNotFoundException` a `404`, y Spring Security gestiona `401`/`403`.
* **Módulo Cliente Web (`cliente-web/`):**
  * Arquitectura MPA (`D-024`) con `prescription-create.html`, `css/prescription-create.css` heredando de `css/theme.css` (`D-029`) y bootstrap `prescription-create.js`.
  * `PrescriptionView.js` y `PrescriptionController.js` (Bearer JWT desde `sessionStorage`, `fetch` con `async`/`await`, `textContent` para evitar XSS, `aria-live`, estado de carga y manejo explícito de `201`, `400`, `401`, `403`, `404`, `500`).
  * Selector de paciente, selector de modalidad con sugerencias del catálogo (`D-038`), prioridad y áreas de texto; diseño responsive *mobile-first* (`D-009`) y sin CDNs externos (`D-023`).
* **Módulo Cliente Desktop (`cliente-desktop/`):**
  * Patrón Humble View (`D-030`, `D-031`): interfaz `PrescriptionView`, implementación `SwingPrescriptionView` reutilizando `UiTheme` y `RoundedButton`, y controlador `PrescriptionController` con `asyncExecutor` y `uiExecutor`.
  * Contrato `PrescriptionApiClient` e implementación `HttpPrescriptionApiClient` (`HttpClient` JDK 21 + Jackson + `Authorization: Bearer <token>` desde `TokenStore`, `D-032`, `D-034`), con `PrescriptionApiException` para `400`, `401`, `403`, `404`, `500` y fallos de conexión.
  * Validación previa en cliente y sugerencias de modalidad a partir del catálogo cargado (`D-038`); clases Swing pasivas excluidas de JaCoCo (`D-033`).

### Diagrama de Clases de Diseño
* **Archivo fuente:** [cu-med-01-classes.puml](diagramas/cu-med-01-classes.puml)

![Diagrama de Clases de Diseño](img/cu-med-01-classes.png)

### Diagrama de Secuencia de Diseño
* **Archivo fuente:** [cu-med-01-design-sequence.puml](diagramas/cu-med-01-design-sequence.puml)

![Diagrama de Secuencia de Diseño](img/cu-med-01-design-sequence.png)
