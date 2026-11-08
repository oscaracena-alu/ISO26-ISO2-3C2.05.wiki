<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>CU-SYS-02: Gestionar catálogo de tipos de prueba</span></h1><h2><span>1. Identificación y Alcance</span></h2><ul><li><p><strong><span>Identificador:</span></strong><span> CU-SYS-02</span></p></li><li><p><strong><span>Nombre:</span></strong><span> Gestionar catálogo de tipos de prueba diagnóstica.</span></p></li><li><p><strong><span>Requisito Funcional asociado:</span></strong><span> RF-SYS-02 (Gestión del catálogo de tipos de prueba).</span></p></li><li><p><strong><span>Fase PUD / Iteración:</span></strong><span> Elaboración / It1 (Línea Base de la Arquitectura).</span></p></li><li><p><strong><span>Módulos implicados:</span></strong><span> </span><code><span>servidor</span></code><span>, </span><code><span>cliente-web</span></code><span>, </span><code><span>cliente-desktop</span></code><span>.</span></p></li><li><p><strong><span>Actor Principal:</span></strong><span> Administrador del Sistema.</span></p></li><li><p><strong><span>Actores Secundarios / Sistemas Externos:</span></strong><span> Médico (consumidor del catálogo para la prescripción de pruebas) y Personal Administrativo (consumidor del catálogo para la planificación de agendas).</span></p></li></ul><div><hr></div><h2><span>2. Descripción General</span></h2><p><span>Permite al Administrador del Sistema gestionar el catálogo maestro de tipos de pruebas diagnósticas disponibles en el hospital, definiendo sus modalidades (Rx, TAC, RM, ecografía, etc.), duraciones estimadas y requisitos clínicos asociados.</span></p><p><span>Para cada tipo de prueba, el sistema permite configurar la preparación previa requerida por el paciente, la necesidad de administración de contraste y la obligatoriedad de disponer de consentimiento informado.</span></p><p><span>El catálogo constituye una fuente centralizada de información para los módulos de Prescripción Médica y Gestión de Agendas, proporcionando los parámetros necesarios para seleccionar pruebas válidas, calcular tiempos de ocupación de los equipos e informar al paciente de las condiciones previas a la exploración.</span></p><div><hr></div><h2><span>3. Condiciones de Ejecución</span></h2><h3><span>Precondiciones</span></h3><ol start="1"><li><p><span>El usuario debe haber iniciado sesión correctamente mediante el caso de uso </span><code><span>CU-COM-01</span></code><span>.</span></p></li><li><p><span>El usuario autenticado debe disponer de permisos de administración sobre los datos maestros del sistema (rol RBAC correspondiente).</span></p></li><li><p><span>El servidor debe encontrarse operativo y disponer de conectividad con la base de datos local.</span></p></li></ol><h3><span>Postcondiciones</span></h3><ul><li><p><strong><span>Postcondición de Éxito:</span></strong></p><ul><li><p><span>El tipo de prueba queda registrado o actualizado correctamente en el catálogo maestro.</span></p></li><li><p><span>Se almacenan su modalidad, duración estimada, preparación previa y requisitos de contraste y consentimiento informado.</span></p></li><li><p><span>Los cambios quedan disponibles para los módulos consumidores del catálogo.</span></p></li><li><p><span>Queda registrado el evento de creación, modificación o desactivación en el log de auditoría.</span></p></li></ul></li><li><p><strong><span>Postcondición de Fallo:</span></strong></p><ul><li><p><span>El catálogo conserva su estado anterior y no se aplican modificaciones parciales.</span></p></li><li><p><span>El sistema informa al administrador del motivo del error.</span></p></li><li><p><span>Se registra la incidencia cuando corresponda y se revierte la transacción si se produce un error de persistencia.</span></p></li></ul></li></ul><div><hr></div><h2><span>4. Flujo de Eventos</span></h2><h3><span>Flujo Principal (Escenario de éxito: Alta de un nuevo tipo de prueba)</span></h3><ol start="1"><li><p><span>El </span><strong><span>Administrador del Sistema</span></strong><span> accede al módulo de Datos Maestros y selecciona la opción "Catálogo de tipos de prueba".</span></p></li><li><p><span>La </span><strong><span>Aplicación Cliente</span></strong><span> solicita al servidor el catálogo actual mediante una petición HTTP (</span><code><span>GET /api/v1/test-types</span></code><span>).</span></p></li><li><p><span>El </span><strong><span>Servidor</span></strong><span> consulta la base de datos local y devuelve los tipos de prueba registrados.</span></p></li><li><p><span>El </span><strong><span>Administrador del Sistema</span></strong><span> selecciona la opción "Nuevo tipo de prueba".</span></p></li><li><p><span>La </span><strong><span>Aplicación Cliente</span></strong><span> muestra el formulario de alta.</span></p></li><li><p><span>El </span><strong><span>Administrador del Sistema</span></strong><span> introduce los datos del nuevo tipo de prueba:</span></p><ul><li><p><span>Denominación de la prueba diagnóstica.</span></p></li><li><p><span>Modalidad (Rx, TAC, RM, ecografía, etc.).</span></p></li><li><p><span>Duración estimada de la exploración (en minutos).</span></p></li><li><p><span>Instrucciones de preparación previa requerida.</span></p></li><li><p><span>Indicador de necesidad de administración de contraste.</span></p></li><li><p><span>Indicador de necesidad de consentimiento informado.</span></p></li></ul></li><li><p><span>El </span><strong><span>Administrador del Sistema</span></strong><span> confirma la operación pulsando el botón "Guardar".</span></p></li><li><p><span>La </span><strong><span>Aplicación Cliente</span></strong><span> valida localmente los campos y envía una petición de creación (</span><code><span>POST /api/v1/test-types</span></code><span>) al servidor.</span></p></li><li><p><span>El </span><strong><span>Servidor</span></strong><span> verifica los permisos del usuario y valida la información recibida, comprobando la unicidad de la denominación, la modalidad seleccionada y la validez de la duración y los parámetros clínicos.</span></p></li><li><p><span>El </span><strong><span>Servidor</span></strong><span> persiste el nuevo registro en la base de datos local mediante una transacción controlada.</span></p></li><li><p><span>El </span><strong><span>Servidor</span></strong><span> registra la operación en el log de auditoría y responde con código HTTP 201 (Created), devolviendo los datos del tipo de prueba creado.</span></p></li><li><p><span>La </span><strong><span>Aplicación Cliente</span></strong><span> actualiza el catálogo y muestra un mensaje de confirmación al administrador.</span></p></li></ol><h3><span>Flujos Alternativos y Excepciones</span></h3><ul><li><p><strong><span>6a. Datos incompletos o formato inválido:</span></strong></p><ul><li><p><span>Si falta algún campo obligatorio o la duración no es válida:</span></p><ol start="1"><li><p><span>El cliente muestra los errores de validación correspondientes.</span></p></li><li><p><span>No se envía la petición hasta que los datos sean corregidos.</span></p></li></ol></li></ul></li><li><p><strong><span>9a. Tipo de prueba duplicado:</span></strong></p><ul><li><p><span>Si ya existe un registro con la misma denominación:</span></p><ol start="1"><li><p><span>El servidor responde con código HTTP 409 (Conflict).</span></p></li><li><p><span>El cliente informa al administrador de que el tipo de prueba ya está registrado.</span></p></li></ol></li></ul></li><li><p><strong><span>9b. Modalidad o parámetros clínicos no válidos:</span></strong></p><ul><li><p><span>Si la modalidad no está admitida o los parámetros recibidos no cumplen las reglas de validación:</span></p><ol start="1"><li><p><span>El servidor rechaza la operación.</span></p></li><li><p><span>El cliente muestra un mensaje indicando los datos que deben corregirse.</span></p></li></ol></li></ul></li><li><p><strong><span>9c. Permisos insuficientes:</span></strong></p><ul><li><p><span>Si el usuario no dispone de permisos de administración:</span></p><ol start="1"><li><p><span>El servidor responde con código HTTP 403 (Forbidden).</span></p></li><li><p><span>El cliente informa de que el usuario no está autorizado para realizar la operación.</span></p></li></ol></li></ul></li><li><p><strong><span>10a. Error de persistencia:</span></strong></p><ul><li><p><span>Si se produce un error durante la escritura en la base de datos:</span></p><ol start="1"><li><p><span>El servidor revierte la transacción.</span></p></li><li><p><span>No se conserva el nuevo registro y se informa del error.</span></p></li></ol></li></ul></li></ul><h3><span>Flujos Secundarios (Mantenimiento del catálogo)</span></h3><p><span>Además del alta, el caso de uso contempla las siguientes operaciones:</span></p><ul><li><p><strong><span>Consultar catálogo:</span></strong><span> El administrador puede consultar y filtrar los tipos de prueba por denominación, modalidad o estado.</span></p></li><li><p><strong><span>Modificar tipo de prueba:</span></strong><span> El administrador selecciona un registro existente, modifica sus parámetros y confirma los cambios. El servidor valida y persiste la actualización mediante </span><code><span>PUT /api/v1/test-types/{id}</span></code><span>.</span></p></li><li><p><strong><span>Desactivar tipo de prueba:</span></strong><span> El administrador puede cambiar el estado de un registro a "Inactivo", impidiendo su utilización en nuevas prescripciones y planificaciones.</span></p></li></ul><p><span>La eliminación física de tipos de prueba asociados a prescripciones o citas históricas no estará permitida. Se utilizará la desactivación lógica para preservar la integridad referencial.</span></p><div><hr></div><h2><span>5. Puntos de Extensión y Relaciones</span></h2><ul><li><p><strong><span>Dependencia de autenticación:</span></strong><span> Este caso de uso requiere una sesión autenticada previamente mediante </span><code><span>CU-COM-01: Autenticación e inicio de sesión</span></code><span>.</span></p></li><li><p><strong><span>Relación con Prescripción Médica:</span></strong><span> Proporciona al Médico los tipos de prueba activos y sus características para la selección y prescripción de exploraciones diagnósticas.</span></p></li><li><p><strong><span>Relación con Gestión de Agendas:</span></strong><span> Proporciona las duraciones estimadas necesarias para calcular los intervalos de ocupación de los equipos y recursos diagnósticos.</span></p></li><li><p><strong><span>Relación con Preparación y Atención del Paciente:</span></strong><span> Proporciona las instrucciones previas y los requisitos de contraste y consentimiento informado que deberán consultar los procesos clínicos correspondientes.</span></p></li><li><p><strong><span>Regla de disponibilidad:</span></strong><span> Únicamente los tipos de prueba activos podrán utilizarse en nuevas prescripciones y planificaciones.</span></p></li></ul><div><hr></div><h2><span>6. Prototipo de Interfaz (Mockup)</span></h2><ul><li><p><strong><span>Campos:</span></strong><span> </span><code><span>Denominación</span></code><span>, </span><code><span>Modalidad</span></code><span>, </span><code><span>Duración estimada</span></code><span>, </span><code><span>Preparación previa</span></code><span>, </span><code><span>Requiere contraste</span></code><span> (Sí/No), </span><code><span>Requiere consentimiento</span></code><span> (Sí/No).</span></p></li><li><p><strong><span>Acciones:</span></strong><span> Botones "Nuevo", "Guardar", "Modificar" y "Desactivar".</span></p></li><li><p><strong><span>Comportamiento:</span></strong><span> Listado de tipos de prueba con posibilidad de filtrado y formulario de alta/modificación con validaciones de campos.</span></p></li><li><p><strong><span>Archivo fuente:</span></strong><span> </span><a href="https://chatgpt.com/c/diagramas/cu-sys-02-mockup.puml"><span>cu-sys-02-mockup.puml</span></a></p></li></ul><p><br></p><div><hr></div><h2><span>7. Modelo de Análisis (Patrón BCE)</span></h2><p><span>Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (</span><em><span>Boundary - Control - Entity</span></em><span>):</span></p><ul><li><p><strong><span>Frontera (</span></strong><code><strong><span>&lt;&lt;boundary&gt;&gt;</span></strong></code><strong><span>):</span></strong><span> </span><code><span>TestTypeCatalogBoundary</span></code><span> — Interfaz abstracta con el administrador para consultar, crear, modificar y desactivar tipos de prueba, mostrando los parámetros del catálogo y los mensajes de validación.</span></p></li><li><p><strong><span>Control (</span></strong><code><strong><span>&lt;&lt;control&gt;&gt;</span></strong></code><strong><span>):</span></strong><span> </span><code><span>TestTypeCatalogControl</span></code><span> — Coordina la lógica del caso de uso, validando los datos recibidos, comprobando las modalidades admitidas, gestionando las operaciones de mantenimiento y controlando la persistencia y auditoría.</span></p></li><li><p><strong><span>Entidades (</span></strong><code><strong><span>&lt;&lt;entity&gt;&gt;</span></strong></code><strong><span>):</span></strong></p><ul><li><p><code><span>TestType</span></code><span> — Entidad principal del catálogo. Contiene la denominación, modalidad, duración estimada, instrucciones de preparación previa, indicadores de contraste y consentimiento informado y estado del registro.</span></p></li><li><p><code><span>TestModality</span></code><span> — Representa las modalidades diagnósticas admitidas (Rx, TAC, RM, ecografía, etc.).</span></p></li><li><p><code><span>AuditLog</span></code><span> — Registra las operaciones administrativas realizadas sobre el catálogo, incluyendo altas, modificaciones y desactivaciones.</span></p></li><li><p><code><span>Prescription</span></code><span> — Representa las prescripciones médicas que referencian los tipos de prueba disponibles.</span></p></li><li><p><code><span>Appointment</span></code><span> — Representa las citas que utilizan la duración estimada del tipo de prueba para la planificación de agendas.</span></p></li></ul></li></ul><h3><span>Diagrama de Clases de Análisis (BCE)</span></h3><ul><li><p><span>Archivo fuente: </span><a href="https://chatgpt.com/c/diagramas/cu-sys-02-bce.puml"><span>cu-sys-02-bce.puml</span></a></p></li></ul><p><br></p><h3><span>Realización del Caso de Uso (Diagrama de Secuencia de Análisis)</span></h3><ul><li><p><span>Archivo fuente: </span><a href="https://chatgpt.com/c/diagramas/cu-sys-02-sequence.puml"><span>cu-sys-02-sequence.puml</span></a></p></li></ul><p><br></p><div><hr></div><h2><span>8. Modelo de Diseño (Arquitectura MVC y Contratos REST)</span></h2><p><span>En la disciplina de Diseño del Proceso Unificado (PUD), los conceptos abstractos de análisis se traducen a la arquitectura de componentes físicos y tecnológicos:</span></p><ul><li><p><strong><span>Cliente Frontend (</span></strong><code><strong><span>cliente-web</span></strong></code><strong><span> / </span></strong><code><strong><span>cliente-desktop</span></strong></code><strong><span>):</span></strong></p><ul><li><p><span>Vista desacoplada (</span><code><span>TestTypeCatalogView</span></code><span>) y controlador de presentación (</span><code><span>TestTypeCatalogController</span></code><span>) que gestionan la visualización del catálogo, los formularios de mantenimiento y las invocaciones HTTP asíncronas.</span></p></li></ul></li><li><p><strong><span>Backend (</span></strong><code><strong><span>servidor</span></strong></code><strong><span>):</span></strong></p><ul><li><p><strong><span>Capa API y DTOs:</span></strong><span> </span><code><span>TestTypeController</span></code><span>, encargado de exponer los endpoints REST; </span><code><span>TestTypeRequest</span></code><span> y </span><code><span>TestTypeResponse</span></code><span>, objetos DTO para la transferencia de datos; e interfaz </span><code><span>TestTypeServiceContract</span></code><span>.</span></p></li><li><p><strong><span>Capa de Servicios:</span></strong><span> </span><code><span>TestTypeService</span></code><span>, responsable de la validación de negocio y mantenimiento del catálogo, y </span><code><span>AuditService</span></code><span>, encargado del registro de operaciones.</span></p></li><li><p><strong><span>Capa de Persistencia:</span></strong><span> </span><code><span>TestTypeRepository</span></code><span>, </span><code><span>TestType</span></code><span> y </span><code><span>AuditLogRepository</span></code><span>, responsables de la consulta y persistencia de los datos.</span></p></li></ul></li></ul><h3><span>Contratos REST propuestos</span></h3>
Operación | Método HTTP | Endpoint
-- | -- | --
Consultar catálogo | GET | /api/v1/test-types
Consultar detalle | GET | /api/v1/test-types/{id}
Crear tipo de prueba | POST | /api/v1/test-types
Actualizar tipo de prueba | PUT | /api/v1/test-types/{id}
Desactivar tipo de prueba | PATCH | /api/v1/test-types/{id}/status

<h3><span>Diagrama de Clases de Diseño</span></h3><ul><li><p><span>Archivo fuente: </span><a href="https://chatgpt.com/c/diagramas/cu-sys-02-classes.puml"><span>cu-sys-02-classes.puml</span></a></p></li></ul><p><br></p></body></html><!--EndFragment-->
</body>
</html># CU-SYS-02: Gestionar catálogo de tipos de prueba

## 1. Identificación y Alcance

* **Identificador:** CU-SYS-02
* **Nombre:** Gestionar catálogo de tipos de prueba diagnóstica.
* **Requisito Funcional asociado:** RF-SYS-02 (Gestión del catálogo de tipos de prueba).
* **Fase PUD / Iteración:** Elaboración / It1 (Línea Base de la Arquitectura).
* **Módulos implicados:** `servidor`, `cliente-web`, `cliente-desktop`.
* **Actor Principal:** Administrador del Sistema.
* **Actores Secundarios / Sistemas Externos:** Médico (consumidor del catálogo para la prescripción de pruebas) y Personal Administrativo (consumidor del catálogo para la planificación de agendas).

---

## 2. Descripción General

Permite al Administrador del Sistema gestionar el catálogo maestro de tipos de pruebas diagnósticas disponibles en el hospital, definiendo sus modalidades (Rx, TAC, RM, ecografía, etc.), duraciones estimadas y requisitos clínicos asociados.

Para cada tipo de prueba, el sistema permite configurar la preparación previa requerida por el paciente, la necesidad de administración de contraste y la obligatoriedad de disponer de consentimiento informado.

El catálogo constituye una fuente centralizada de información para los módulos de Prescripción Médica y Gestión de Agendas, proporcionando los parámetros necesarios para seleccionar pruebas válidas, calcular tiempos de ocupación de los equipos e informar al paciente de las condiciones previas a la exploración.

---

## 3. Condiciones de Ejecución

### Precondiciones

1. El usuario debe haber iniciado sesión correctamente mediante el caso de uso `CU-COM-01`.
2. El usuario autenticado debe disponer de permisos de administración sobre los datos maestros del sistema (rol RBAC correspondiente).
3. El servidor debe encontrarse operativo y disponer de conectividad con la base de datos local.

### Postcondiciones

* **Postcondición de Éxito:**
  * El tipo de prueba queda registrado o actualizado correctamente en el catálogo maestro.
  * Se almacenan su modalidad, duración estimada, preparación previa y requisitos de contraste y consentimiento informado.
  * Los cambios quedan disponibles para los módulos consumidores del catálogo.
  * Queda registrado el evento de creación, modificación o desactivación en el log de auditoría.

* **Postcondición de Fallo:**
  * El catálogo conserva su estado anterior y no se aplican modificaciones parciales.
  * El sistema informa al administrador del motivo del error.
  * Se registra la incidencia cuando corresponda y se revierte la transacción si se produce un error de persistencia.

---

## 4. Flujo de Eventos

### Flujo Principal (Escenario de éxito: Alta de un nuevo tipo de prueba)

1. El **Administrador del Sistema** accede al módulo de Datos Maestros y selecciona la opción "Catálogo de tipos de prueba".
2. La **Aplicación Cliente** solicita al servidor el catálogo actual mediante una petición HTTP (`GET /api/v1/test-types`).
3. El **Servidor** consulta la base de datos local y devuelve los tipos de prueba registrados.
4. El **Administrador del Sistema** selecciona la opción "Nuevo tipo de prueba".
5. La **Aplicación Cliente** muestra el formulario de alta.
6. El **Administrador del Sistema** introduce los datos del nuevo tipo de prueba:
   * Denominación de la prueba diagnóstica.
   * Modalidad (Rx, TAC, RM, ecografía, etc.).
   * Duración estimada de la exploración (en minutos).
   * Instrucciones de preparación previa requerida.
   * Indicador de necesidad de administración de contraste.
   * Indicador de necesidad de consentimiento informado.
7. El **Administrador del Sistema** confirma la operación pulsando el botón "Guardar".
8. La **Aplicación Cliente** valida localmente los campos y envía una petición de creación (`POST /api/v1/test-types`) al servidor.
9. El **Servidor** verifica los permisos del usuario y valida la información recibida, comprobando la unicidad de la denominación, la modalidad seleccionada y la validez de la duración y los parámetros clínicos.
10. El **Servidor** persiste el nuevo registro en la base de datos local mediante una transacción controlada.
11. El **Servidor** registra la operación en el log de auditoría y responde con código HTTP 201 (Created), devolviendo los datos del tipo de prueba creado.
12. La **Aplicación Cliente** actualiza el catálogo y muestra un mensaje de confirmación al administrador.

### Flujos Alternativos y Excepciones

* **6a. Datos incompletos o formato inválido:**
  * Si falta algún campo obligatorio o la duración no es válida:
    1. El cliente muestra los errores de validación correspondientes.
    2. No se envía la petición hasta que los datos sean corregidos.

* **9a. Tipo de prueba duplicado:**
  * Si ya existe un registro con la misma denominación:
    1. El servidor responde con código HTTP 409 (Conflict).
    2. El cliente informa al administrador de que el tipo de prueba ya está registrado.

* **9b. Modalidad o parámetros clínicos no válidos:**
  * Si la modalidad no está admitida o los parámetros recibidos no cumplen las reglas de validación:
    1. El servidor rechaza la operación.
    2. El cliente muestra un mensaje indicando los datos que deben corregirse.

* **9c. Permisos insuficientes:**
  * Si el usuario no dispone de permisos de administración:
    1. El servidor responde con código HTTP 403 (Forbidden).
    2. El cliente informa de que el usuario no está autorizado para realizar la operación.

* **10a. Error de persistencia:**
  * Si se produce un error durante la escritura en la base de datos:
    1. El servidor revierte la transacción.
    2. No se conserva el nuevo registro y se informa del error.

### Flujos Secundarios (Mantenimiento del catálogo)

Además del alta, el caso de uso contempla las siguientes operaciones:

* **Consultar catálogo:** El administrador puede consultar y filtrar los tipos de prueba por denominación, modalidad o estado.

* **Modificar tipo de prueba:** El administrador selecciona un registro existente, modifica sus parámetros y confirma los cambios. El servidor valida y persiste la actualización mediante `PUT /api/v1/test-types/{id}`.

* **Desactivar tipo de prueba:** El administrador puede cambiar el estado de un registro a "Inactivo", impidiendo su utilización en nuevas prescripciones y planificaciones.

La eliminación física de tipos de prueba asociados a prescripciones o citas históricas no estará permitida. Se utilizará la desactivación lógica para preservar la integridad referencial.

---

## 5. Puntos de Extensión y Relaciones

* **Dependencia de autenticación:** Este caso de uso requiere una sesión autenticada previamente mediante `CU-COM-01: Autenticación e inicio de sesión`.

* **Relación con Prescripción Médica:** Proporciona al Médico los tipos de prueba activos y sus características para la selección y prescripción de exploraciones diagnósticas.

* **Relación con Gestión de Agendas:** Proporciona las duraciones estimadas necesarias para calcular los intervalos de ocupación de los equipos y recursos diagnósticos.

* **Relación con Preparación y Atención del Paciente:** Proporciona las instrucciones previas y los requisitos de contraste y consentimiento informado que deberán consultar los procesos clínicos correspondientes.

* **Regla de disponibilidad:** Únicamente los tipos de prueba activos podrán utilizarse en nuevas prescripciones y planificaciones.

---

## 6. Prototipo de Interfaz (Mockup)

* **Campos:** `Denominación`, `Modalidad`, `Duración estimada`, `Preparación previa`, `Requiere contraste` (Sí/No), `Requiere consentimiento` (Sí/No).
* **Acciones:** Botones "Nuevo", "Guardar", "Modificar" y "Desactivar".
* **Comportamiento:** Listado de tipos de prueba con posibilidad de filtrado y formulario de alta/modificación con validaciones de campos.
* **Archivo fuente:** [cu-sys-02-mockup.puml](diagramas/cu-sys-02-mockup.puml)

![Mockup de la interfaz del catálogo de tipos de prueba](img/cu-sys-02-mockup.png)

---

## 7. Modelo de Análisis (Patrón BCE)

Siguiendo la disciplina de Análisis del Proceso Unificado (PUD), se modelan los conceptos del dominio independientes de la tecnología mediante el patrón BCE (*Boundary - Control - Entity*):

* **Frontera (`<<boundary>>`):** `TestTypeCatalogBoundary` — Interfaz abstracta con el administrador para consultar, crear, modificar y desactivar tipos de prueba, mostrando los parámetros del catálogo y los mensajes de validación.

* **Control (`<<control>>`):** `TestTypeCatalogControl` — Coordina la lógica del caso de uso, validando los datos recibidos, comprobando las modalidades admitidas, gestionando las operaciones de mantenimiento y controlando la persistencia y auditoría.

* **Entidades (`<<entity>>`):**
  * `TestType` — Entidad principal del catálogo. Contiene la denominación, modalidad, duración estimada, instrucciones de preparación previa, indicadores de contraste y consentimiento informado y estado del registro.
  * `TestModality` — Representa las modalidades diagnósticas admitidas (Rx, TAC, RM, ecografía, etc.).
  * `AuditLog` — Registra las operaciones administrativas realizadas sobre el catálogo, incluyendo altas, modificaciones y desactivaciones.
  * `Prescription` — Representa las prescripciones médicas que referencian los tipos de prueba disponibles.
  * `Appointment` — Representa las citas que utilizan la duración estimada del tipo de prueba para la planificación de agendas.

### Diagrama de Clases de Análisis (BCE)

* Archivo fuente: [cu-sys-02-bce.puml](diagramas/cu-sys-02-bce.puml)

![Diagrama de Clases de Análisis](img/cu-sys-02-bce.png)

### Realización del Caso de Uso (Diagrama de Secuencia de Análisis)

* Archivo fuente: [cu-sys-02-sequence.puml](diagramas/cu-sys-02-sequence.puml)

![Diagrama de Secuencia de Análisis](img/cu-sys-02-sequence.png)

---

## 8. Modelo de Diseño (Arquitectura MVC y Contratos REST)

En la disciplina de Diseño del Proceso Unificado (PUD), los conceptos abstractos de análisis se traducen a la arquitectura de componentes físicos y tecnológicos:

* **Cliente Frontend (`cliente-web` / `cliente-desktop`):**
  * Vista desacoplada (`TestTypeCatalogView`) y controlador de presentación (`TestTypeCatalogController`) que gestionan la visualización del catálogo, los formularios de mantenimiento y las invocaciones HTTP asíncronas.

* **Backend (`servidor`):**
  * **Capa API y DTOs:** `TestTypeController`, encargado de exponer los endpoints REST; `TestTypeRequest` y `TestTypeResponse`, objetos DTO para la transferencia de datos; e interfaz `TestTypeServiceContract`.
  * **Capa de Servicios:** `TestTypeService`, responsable de la validación de negocio y mantenimiento del catálogo, y `AuditService`, encargado del registro de operaciones.
  * **Capa de Persistencia:** `TestTypeRepository`, `TestType` y `AuditLogRepository`, responsables de la consulta y persistencia de los datos.

### Diagrama de Clases de Diseño

* Archivo fuente: [cu-sys-02-classes.puml](diagramas/cu-sys-02-classes.puml)

![Diagrama de Clases de Diseño](img/cu-sys-02-classes.png)