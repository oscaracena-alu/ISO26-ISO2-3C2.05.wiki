# 🎯 Requisitos y Casos de Uso

En esta sección se detallan los actores identificados, el catálogo de requisitos funcionales y no funcionales, las restricciones del proyecto y el modelado de casos de uso correspondiente a la fase de Inicio (Iteración 0).

## Actores del Sistema

### Actores Humanos
* **Usuario del Sistema (Abstracto):** Actor base del que heredan todos los perfiles. Agrupa la autenticación local segura, logout y gestión básica de perfil.
* **Paciente:** Usuario asistencial que consulta y gestiona sus citas, revisa su histórico de pruebas, recibe avisos y comunica incidencias.
* **Médico:** Facultativo clínico que prescribe pruebas diagnósticas y de seguimiento, consulta agendas de realización, emite informes y visualiza imágenes médicas. Hereda las funcionalidades personales del Paciente.
* **Personal Administrativo / Admisión:** Gestiona el censo de pacientes, asigna y reprograma citas, administra las agendas diarias de facultativos y gestiona listas de espera.
* **Administrador del Sistema:** Responsable de la configuración de parámetros globales, catálogo de tipos de prueba, gestión de roles/permisos (RBAC), auditoría e infraestructura.

### Actores Sistema / Temporizadores
* **Aplicación Cliente:** Cliente de escritorio o cliente web (con diseño responsive multidispositivo) que consume los servicios de la API del servidor.
* **SSO Corporativo (Evolución Futura):** Proveedor de identidad federada del hospital/SESCAM. Según la decisión `D-006`, la integración con SSO queda pospuesta como evolución futura, empleando el sistema autenticación local segura en base de datos para la versión actual.
* **Historia Clínica Electrónica (HCE):** Sistema externo para consulta y sincronización de antecedentes y datos clínicos.
* **RIS / PACS:** Repositorio central de imagen médica y datos radiológicos mediante el estándar DICOM.
* **Temporizador:** Servicio en segundo plano para la generación automática de necesidades de citación asociadas a pruebas de seguimiento periódico.

> *Nota: Los requisitos identificados con asterisco (`*`) corresponden a extensiones de mejora asistencial propuestas sobre la lista base del enunciado.*

### **Restricciones**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Restricción impuesta | Descripción / Justificación metodológica |
| :---- | :---- | :---- |
| RES-01 | Arquitectura Cliente/Servidor desacoplada | Separación estricta entre la aplicación servidora (backend) y las aplicaciones cliente, comunicadas mediante una interfaz o contrato API. |
| RES-02 | Patrón MVC independiente | Aplicación obligatoria del patrón Modelo-Vista-Controlador de forma separada tanto en el servidor como en cada cliente. |
| RES-03 | Programación orientada a interfaces | Las dependencias entre capas y módulos deben definirse mediante interfaces (principios SOLID), no contra implementaciones concretas. |
| RES-04 | Stack Java, Maven y Visual Paradigm | Desarrollo del backend en Java mediante un proyecto multimódulo de Maven (pom.xml padre), documentando el modelado en Visual Paradigm / PlantUML. |
| RES-05 | Estrategia de ramas Git Flow | Flujo obligatorio con ramas main y develop protegidas (con PR y 1 aprobación requerida), ramas de trabajo feature/\*, bugfix/\*, release/\* y hotfix/\* sin borrado tras fusión. |
| RES-06 | Semantic Versioning (SemVer) | Cada entrega, componente y versión liberada debe etiquetarse siguiendo el formato formal vX.Y.Z. |
| RES-07 | Proceso Unificado de Desarrollo (PUD) | Desarrollo estructurado en 4 fases (Inicio, Elaboración, Construcción, Transición) mediante iteraciones incrementales dirigidas por casos de uso. |
| RES-08 | Regla de mapeo 1:1:1 | Suposición de partida para el plan de trabajo: 1 Requisito Funcional \= 1 Caso de Uso \= 1 Iteración. |
| RES-09 | Capacidad laboral y costes prefijados | Semana laboral de 40 horas por persona, coste fijo de 1.000 € para la Iteración 0 (Inicio), 2.000 € para la Iteración N (Transición) y tarifa de 25 €/h. |
| RES-10 | Principio Human-in-the-Loop | Los agentes de IA actúan como herramientas de soporte técnico subordinadas; el ingeniero humano debe revisar, validar y aprobar todo código, diseño y commit. |
| RES-11 | Flujo Acta – Issue – Rama – PR | Todo cambio en el repositorio debe nacer de un acuerdo en acta de reunión en la Wiki, reflejarse en un issue con plantilla y fusionarse vía PR. |
| RES-12 | Simulación de servicios hospitalarios | Los servicios externos (HCE, Admisión, RIS/PACS) se integran mediante interfaces cuyos contratos pueden ser simulados (la integración con SSO corporativo queda pospuesta según D-006). |

### **Requisitos Funcionales**

En esta sección se detallan los requisitos funcionales y su correspondencia con los casos de uso. Emplazamos la información en páginas independientes para facilitar su visualización.

* [[Módulo Común (todos los usuarios)]|RF-comun]] — Casos de uso base, autenticación y sesión.
* [[Módulo Paciente|RF-paciente]] — Gestión de citas, consultas de historial e incidencias.
* [[Módulo Médico|RF-medico]] — Prescripciones, agendas diagnósticas e informes clínicos.
* [[Módulo Personal Administrativo|RF-admision]] — Admisión, censo y gestión de huecos.
* [[Módulo Administrador del Sistema|RF-admin]] — Catálogos, auditorías e integraciones.

### **Requisitos No Funcionales**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Característica | Requisito | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RNF-01 | Portabilidad / Compatibilidad | Soporte multidispositivo y multiplataforma | La solución debe permitir el acceso a través de clientes de escritorio (Windows, Linux, macOS) para puestos hospitalarios y clientes web con diseño responsive para navegadores y dispositivos móviles (Android, iOS, iPadOS). |
| RNF-02 | Portabilidad / Idoneidad | Visor DICOM integrado | El cliente web debe incorporar visores de imagen médica compatibles con el estándar oficial DICOM. |
| RNF-03 | Interoperabilidad | Estándares sanitarios internacionales | El intercambio de información diagnóstica, clínica y citaciones debe procesarse mediante los estándares HL7, FHIR y DICOM. |
| RNF-04 | Interoperabilidad | Integración con sistemas hospitalarios | El sistema debe proveer capacidades para interactuar con la Historia Clínica Electrónica (HCE), Admisión y RIS/PACS (integración con SSO corporativo pospuesta como trabajo futuro según D-006). |
| RNF-05 | Seguridad | Autenticación local segura | Toda sesión de usuario debe autenticarse mediante credenciales locales (usuario/contraseña) contrastadas con hash criptográfico seguro en la base de datos y emisión de tokens de sesión JWT (D-006). |
| RNF-06 | Seguridad | Trazabilidad y auditoría de datos clínicos | El sistema debe registrar un histórico inmutable y auditable de accesos y modificaciones sobre informes, pruebas y datos médicos. |
| RNF-07 | Seguridad | Control de acceso basado en roles (RBAC) | Los privilegios de acceso y acción estarán estrictamente segmentados según el rol (Paciente, Médico, Personal Administrativo, Administrador). |
| RNF-08 | Mantenibilidad | Modularidad y bajo acoplamiento | El sistema debe mantener una arquitectura modular orientada a contratos, con alta cohesión y dependencias mínimas entre componentes. |

---

## 🗺️ Diagrama Global de Casos de Uso del Sistema (End-to-End)

Como síntesis arquitectural y funcional de extremo a extremo, este diagrama consolida los **45 Casos de Uso** del catálogo bajo un único límite del sistema (*System Boundary*), estructurado en los 5 paquetes modulares del proyecto. Modela la interacción unificada con los actores primarios (humanos y temporizador) y los sistemas externos hospitalarios (HIS, HCE, RIS/PACS y PKI), identificando además los canales de acceso mediante los que se prestan las funcionalidades (`[Web]`, `[Desktop]` o `[Web / Desktop]`):

<details open>
<summary><b>📐 Diagrama de Casos de Uso Global (Catálogo Completo de 45 Casos de Uso)</b></summary>
<br>

![Diagrama Global de Casos de Uso](img/cu-global-sintetico.png)

*Archivos fuente PlantUML: [`diagramas/cu-global.puml`](diagramas/cu-global.puml) (exhaustivo con los 45 casos de uso 1:1) y [`diagramas/cu-global-sintetico.puml`](diagramas/cu-global-sintetico.puml) (vista sintética/ejecutiva).*

</details>

---

## 🏗️ Diagramas Globales de Casos de Uso por Componente

Conforme a la arquitectura desacoplada del sistema (decisiones `D-005` y `D-009`) y las restricciones metodológicas (`RES-01` y `RES-02`), la especificación del comportamiento del software se descompone en diagramas de casos de uso delimitados por subsistema (*System Boundary*):

<details open>
<summary><b>🌐 1. Componente Cliente Web (Portal Paciente y Acceso en Movilidad)</b></summary>
<br>

Modela las interacciones directas del **Paciente** y del **Médico en movilidad** con la interfaz web responsive (HTML5/CSS3/JS modular), comunicándose de forma segura mediante HTTPS/REST con el Servidor API.

![Diagrama CU Cliente Web](img/cu-global-cliente-web.png)

</details>

<details open>
<summary><b>💻 2. Componente Cliente Desktop (Estaciones de Trabajo Clínicas y de Gestión)</b></summary>
<br>

Modela el alcance de los puestos fijos hospitalarios empleados por el **Personal Administrativo**, los **Médicos / Radiólogos** en salas de diagnóstico e informes, y el **Administrador del Sistema**, interactuando a través de la aplicación cliente (Java Swing) contra la API del backend.

![Diagrama CU Cliente Desktop](img/cu-global-cliente-desktop.png)

</details>

<details open>
<summary><b>⚙️ 3. Componente Servidor (Backend Spring Boot REST API)</b></summary>
<br>

Modela el catálogo de servicios de backend expuestos como API REST sin estado (JWT). Los actores primarios que lo consumen son las propias aplicaciones cliente (**Cliente Web**, **Cliente Desktop**) y el **Temporizador** para tareas automáticas de seguimiento. Los actores secundarios corresponden a los sistemas hospitalarios externos (**HIS / Admisión**, **HCE**, **RIS / PACS** y **PKI**).

![Diagrama CU Servidor](img/cu-global-servidor.png)

</details>

---

# Dependencias entre Casos de Uso y Línea Base de la Arquitectura

## Casos de Uso - Línea Base de la Arquitectura (Fase de Elaboración)

Los siguientes **9 Casos de Uso** constituyen obligatoriamente la línea base del sistema y se desarrollan durante la fase de Elaboración (Iteraciones 01 a 09 — Rondas 1 a 3 de la [[Planificación]]). Su propósito es mitigar los riesgos técnicos más críticos, estabilizar el modelo de dominio central y validar los mecanismos de integración externa mediante incrementos ejecutables.

| ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre del Caso de Uso | Componente / Riesgo Crítico que Mitiga | Justificación Técnica en la Arquitectura y el Flujo |
| :--- | :--- | :--- | :--- |
| [[CU-COM-01]] | Autenticación e Inicio de Sesión | Seguridad y Gestión de Sesiones Locales | **Precondición transversal.** Valida la autenticación local segura en base de datos (D-006) y genera los tokens de seguridad JWT y el contexto del usuario (RBAC) necesarios para el resto del sistema. |
| [[CU-ADM-01]] | Dar de alta a un paciente | Entidad Central *Paciente* e HIS | **Persistencia inicial.** Establece el modelo de datos del paciente local y valida el adaptador de sincronización con el censo del hospital. |
| [[CU-SYS-02]] | Gestionar catálogo de tipos de prueba | Datos Maestros y Parametrización | **Bloqueo paramétrico.** Define la estructura de las modalidades (TAC, RM, Rx) y sus duraciones estándar. Sin este catálogo, el médico no tiene qué prescribir y admisión no puede calcular las agendas. |
| [[CU-SYS-03]] | Gestionar roles y permisos | Mecanismo de Autorización | **Seguridad granular.** Define los privilegios en el backend para asegurar que un Paciente, Médico o Administrativo solo consuma los endpoints de la API que le corresponden. |
| [[CU-ADM-10]] | Buscar y consultar pacientes | Interoperabilidad e Identificación | **Precondición de uso.** Es el punto de entrada indispensable para que el administrativo gestione citas o el médico abra la ficha clínica. Mitiga el riesgo de búsqueda y consulta en el HIS central. |
| [[CU-MED-01]] | Solicitar/prescribir prueba diagnóstica | Entidad Central *Prescripción* y HCE | **Corazón del negocio.** Modela el objeto transaccional principal del sistema (la Orden Médica) y valida la integración y mensajería (HL7/FHIR) con la Historia Clínica Electrónica externa. |
| [[CU-ADM-04]] | Asignar cita diagnóstica | Entidad Central *Cita* y Concurrencia | **Gestión de recursos.** Resuelve el algoritmo de reserva de huecos temporales, la concurrencia en la agenda de salas/equipos y vincula físicamente la *Prescripción* con el *Paciente*. |
| [[CU-MED-05]] | Registrar realización de prueba e incidencias | Ejecución Técnica e Incidencias en Sala | **Transición de estado y telemetría.** Valida el registro de la realización efectiva de la prueba citada, documenta incidencias operativas/técnicas y genera el identificador de estudio radiológico necesario para el PACS. |
| [[CU-MED-07]] | Consultar informes e imágenes DICOM (PACS) | Adaptador PACS / Visor DICOM | **Riesgo tecnológico extremo.** Valida el consumo del protocolo DICOM/WADO, la transferencia de archivos médicos pesados desde el PACS externo y su renderizado en el cliente web/escritorio. |


---

## Matriz de Dependencias Directas

La siguiente tabla recoge las dependencias funcionales, paramétricas y de ciclo de vida entre los casos de uso del sistema. Un caso de uso sucesor no puede ejecutarse ni completarse satisfactoriamente si su caso antecedente no ha establecido previamente el estado o la configuración requerida en el dominio.

| Caso de Uso Sucesor (Dependiente) | Depende de (Antecedente Obligatorio) | Condición / Estado de Dominio Requerido |
| :--- | :--- | :--- |
| **Todos los Casos de Uso** (salvo Login y Recuperación) | [[CU-COM-01]] (Autenticación e Inicio de Sesión) | El usuario debe poseer una sesión válida y un token activo con su rol verificado (RBAC). No aplica a [[CU-COM-05]] (Recuperar credenciales) ni a tareas batch del Temporizador. |
| [[CU-MED-01]] (Prescribir prueba) | [[CU-ADM-10]] (Buscar y consultar pacientes) | El médico debe haber localizado e identificado previamente al paciente en el censo para abrir su ficha clínica. |
| [[CU-MED-01]] (Prescribir prueba) | [[CU-SYS-02]] (Gestionar catálogo de pruebas) | La modalidad diagnóstica solicitada (TAC, RM, Rx) debe estar previamente dada de alta y configurada en el catálogo global. |
| [[CU-MED-02]] (Prescribir seguimiento periódico) | [[CU-ADM-10]] (Buscar y consultar pacientes) | Requiere la localización previa del paciente en el censo para programar la recurrencia asistencial. |
| [[CU-MED-02]] (Prescribir seguimiento periódico) | [[CU-SYS-02]] (Gestionar catálogo de pruebas) | Requiere que el tipo de prueba diagnóstica periódica esté dado de alta en el catálogo. |
| [[CU-MED-09]] (Modificar/cancelar prescripción) | [[CU-MED-01]] (Prescribir prueba) | Solo se pueden revocar o editar clínicamente aquellas prescripciones que aún no hayan sido consumidas por una cita asignada. |
| [[CU-ADM-04]] (Asignar cita) | [[CU-MED-01]] (Prescribir prueba) | Debe existir previamente una solicitud médica registrada en estado "Pendiente de Cita". |
| [[CU-ADM-04]] (Asignar cita) | [[CU-SYS-02]] (Gestionar catálogo de pruebas) | Requiere los parámetros del catálogo para conocer la duración estimada de la prueba y los requisitos de preparación. |
| [[CU-ADM-05]] / [[CU-ADM-06]] (Reprogramar/Cancelar cita) | [[CU-ADM-04]] (Asignar cita) | Requiere obligatoriamente la existencia de una reserva activa previa sobre la agenda hospitalaria. |
| [[CU-PAC-02]] (Gestionar cita programada) | [[CU-ADM-04]] (Asignar cita) | El paciente solo puede confirmar asistencia o solicitar reprogramación/cancelación sobre citas previamente asignadas a su historial. |
| [[CU-MED-05]] (Registrar ejecución en sala) | [[CU-ADM-04]] (Asignar cita) | La prueba debe estar formalmente citada en la agenda del día para admitir su ejecución técnica e inicio del procedimiento. |
| [[CU-MED-06]] (Redactar informe) | [[CU-MED-05]] (Registrar ejecución en sala) | El facultativo radiólogo requiere que la prueba haya sido completada técnicamente y las imágenes estén disponibles en el PACS para emitir el dictamen clínico. |
| [[CU-MED-11]] (Firmar informe médico) | [[CU-MED-06]] (Redactar informe) | Requiere la existencia de un borrador de informe redactado y pendiente de validación mediante firma digital inmutable (PKI). |
| [[CU-PAC-04]] (Consultar historial/informes) | [[CU-MED-11]] (Firmar informe) | Los pacientes solo pueden acceder a resultados e informes que cuenten con la validación y firma médica definitiva. |
| [[CU-PAC-06]] (Encuesta de satisfacción) | [[CU-MED-05]] (Registrar realización) | El cuestionario de calidad del servicio solo se activa en la aplicación una vez completada la atención física del paciente en la sala. |
| [[CU-PAC-07]] (Consultar pruebas de seguimiento) | [[CU-MED-02]] (Prescribir seguimiento periódico) | El paciente solo visualizará planes de revisión en su portal si el médico ha registrado previamente una pauta recurrente activa. |
| [[CU-ADM-08]] (Gestionar listas de espera) | [[CU-MED-01]] (Prescribir prueba) | Requiere la existencia de solicitudes médicas pendientes de citación para su priorización y asignación a huecos liberados. |
| [[CU-ADM-08]] (Gestionar listas de espera) | [[CU-SYS-01]] (Configurar parámetros del sistema) | La priorización y reasignación de huecos requiere la parametrización previa de las reglas de negocio y criticidad asistencial. |

### 📊 Diagramas Visuales de Dependencias

Usa las pestañas desplegables a continuación para alternar entre las vistas del sistema. El árbol jerárquico simplificado se encuentra expandido de forma predeterminada.

<details open>
<summary><b>📐 1. Árbol de Dependencias Simplificado (Recomendado para Planificación)</b></summary>
<br>

![Árbol de Dependencias Simplificado](img/dependencias_cu_tree.png)

</details>

<details>
<summary><b>🔍 2. Diagrama de Casos de Uso Completo (Vista Estándar UML)</b></summary>
<br>

![Diagrama de Casos de Uso Completo](img/dependencias_cu_diagram.png)

</details>

