# 🎯 Requisitos y Casos de Uso

En esta sección se detallan los actores identificados, el catálogo de requisitos funcionales y no funcionales, las restricciones del proyecto y el modelado de casos de uso correspondiente a la fase de Inicio (Iteración 0).

---

## Actores del Sistema

### Actores Humanos (Aplicación Cliente)
* **Usuario del Sistema (Abstracto):** Actor base del que heredan todos los perfiles. Agrupa la autenticación centralizada (SSO), logout y gestión básica de perfil.
* **Paciente:** Usuario asistencial que consulta y gestiona sus citas, revisa su histórico de pruebas, recibe avisos y comunica incidencias.
* **Médico:** Facultativo clínico que prescribe pruebas diagnósticas y de seguimiento, consulta agendas de realización, emite informes y visualiza imágenes médicas. Hereda las funcionalidades personales del Paciente.
* **Personal Administrativo / Admisión:** Gestiona el censo de pacientes, asigna y reprograma citas, administra las agendas diarias de facultativos y gestiona listas de espera.
* **Administrador del Sistema:** Responsable de la configuración de parámetros globales, catálogo de tipos de prueba, gestión de roles/permisos (RBAC), auditoría e infraestructura.

### Actores Sistema / Temporizadores (Aplicación Servidora)
* **Aplicación Cliente:** Cliente web, móvil o de escritorio que consume los servicios de la API del servidor.
* **SSO Corporativo:** Proveedor de identidad federada del hospital/SESCAM para validación de credenciales.
* **Historia Clínica Electrónica (HCE):** Sistema externo para consulta y sincronización de antecedentes y datos clínicos.
* **RIS / PACS:** Repositorio central de imagen médica y datos radiológicos mediante el estándar DICOM.
* **Temporizador Asistencial:** Servicio en segundo plano para la generación automática de necesidades de citación asociadas a pruebas de seguimiento periódico.

> *Nota: Los requisitos identificados con asterisco (`*`) corresponden a extensiones de mejora asistencial propuestas sobre la lista base del enunciado.*


### **Restricciones**

| ID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Restricción impuesta | Descripción / Justificación metodológica |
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
| RES-12 | Simulación de servicios hospitalarios | Los servicios externos (SSO, HCE, Admisión, RIS/PACS) se integran mediante interfaces cuyos contratos pueden ser simulados. |

### **Requisitos Funcionales**

#### **Comunes a todos los usuarios**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-COM-01 | Autenticación / Inicio de sesión | Usuario  | Permitir el acceso seguro a la plataforma validando credenciales (mediante usuario / contraseña). |
| RF-COM-02 | Cierre de sesión (Logout) | Usuario  | Finalizar de forma segura la sesión activa del usuario. |
| RF-COM-03 | Consultar y gestionar perfil personal | Usuario  | Visualizar los datos identificativos y de contacto básicos de la cuenta (teléfono, correo, preferencias de idioma o formato). |
| RF-COM-04 | Configurar canal de notificaciones | Usuario  | Seleccionar y actualizar los canales preferidos para la recepción de alertas (correo electrónico, SMS o notificaciones push en la app). |
| RF-COM-05 | Recuperar / Restablecer credenciales | Usuario  | Solicitar la recuperación de acceso o reseteo de contraseña en caso de olvido.. |
| RF-COM-06 | Acceder al registro de consentimientos / Privacidad | Usuario  | Consultar los términos de privacidad, protección de datos (RGPD) y gestionar los consentimientos informados asociados al uso del sistema. |

#### **Como Pacientes (usuarios básicos)**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre  | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-PAC-01 | Consultar citas programadas | Paciente | Visualizar la lista y el detalle de citas asignadas (fecha, hora, sala, tipo de prueba e instrucciones previas). |
| RF-PAC-02 | Gestionar cita programada | Paciente | Confirmar asistencia, solicitar cambio de fecha/hora o solicitar la cancelación de una cita previamente asignada. |
| RF-PAC-03 | Recibir notificaciones y recordatorios | Paciente | Consultar y recibir alertas (en la aplicación cliente) sobre próximas citas, instrucciones de preparación y disponibilidad de nuevos informes. |
| RF-PAC-04 | Consultar historial de pruebas realizadas | Paciente | Acceder al histórico de pruebas diagnósticas realizadas y visualizar el estado o resultado de sus informes. |
| RF-PAC-05 | Comunicar incidencias | Paciente | Enviar partes de incidencias, dudas o reclamaciones relativas al servicio o a una prueba en particular. |
| RF-PAC-06 | Realizar encuestas de satisfacción | Paciente | Cumplimentar cuestionarios de valoración sobre la atención y el servicio recibido tras una prueba diagnóstica. |
| RF-PAC-07 | Consultar pruebas de seguimiento | Paciente | Visualizar los planes de seguimiento y revisiones periódicas pautadas por el médico (cribados, nódulos, etc.). |

#### **Como Médico**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-MED-01 | Solicitar/prescribir prueba diagnóstica | Médico | Registrar una solicitud indicando datos clínicos, justificación médica y prioridad (urgente, preferente, ordinario). |
| RF-MED-02 | Prescribir pruebas de seguimiento periódico | Médico | Pautar pruebas con cadencia periódica (cribados, nódulos, oncología) que programen la necesidad recurrente de citas. |
| RF-MED-03 | Consultar y gestionar estado de solicitudes | Médico | Monitorizar la tramitación de las peticiones realizadas (pendientes, citadas, realizadas o informadas). |
| RF-MED-04 | Consultar agendas de realización disponibles | Médico | Visualizar huecos y disponibilidad de las salas/equipos de diagnóstico para estimar plazos asistenciales. |
| RF-MED-05 | Registrar realización de la prueba e incidencias | Médico | Dejar constancia de la ejecución técnica de la prueba y registrar anomalías producidas durante el procedimiento. |
| RF-MED-06 | Redactar y emitir informe diagnóstico | Médico | Crear la interpretación clínica y dictamen médico correspondiente a una prueba realizada. |
| RF-MED-07 | Consultar informes e imágenes de pacientes | Médico | Acceder al historial diagnóstico y visualización de imágenes médicas (vía visor compatible DICOM) de sus pacientes. |
| RF-MED-08 | Consultar estadísticas asistenciales del facultativo | Médico | Explotación de métricas sobre tiempos de espera de sus solicitudes, uso de salas y adherencia al seguimiento pautado. |
| RF-MED-09\* | Modificar o cancelar solicitudes pendientes | Médico | Permitir la anulación o edición clínica de peticiones mientras no hayan sido formalmente citadas por admisión. |
| RF-MED-10\* | Adjuntar documentación clínica a la solicitud | Médico | Incorporar antecedentes relevantes, informes externos o consentimientos previos al emitir la prescripción. |
| RF-MED-11\* | Firmar digitalmente informe médico | Médico | Validación formal, cierre y firma electrónica inmutable del dictamen radiológico emitido. |
| RF-MED-12\* | Recibir alertas médicas e incidencias | Médico | Notificación prioritaria de incidencias técnicas en sala o de resultados críticos que requieran atención inmediata. |

#### **Como Gestión (Administrativo)**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-ADM-01 | Dar de alta a un paciente | Admisión | Registrar nuevos pacientes en el sistema validando unicidad identificativa (DNI/SIP) y datos personales/contacto. |
| RF-ADM-02 | Modificar datos de un paciente | Admisión | Actualizar la información demográfica, administrativa o de contacto de un paciente existente. |
| RF-ADM-03 | Dar de baja a un paciente | Admisión | Tramitar la baja o desactivación lógica de un paciente en el censo del sistema. |
| RF-ADM-04 | Asignar cita para prueba solicitada | Admisión | Programar fecha, hora y sala para pruebas prescritas por médicos, validando disponibilidad y evitando solapamientos. |
| RF-ADM-05 | Reprogramar cita diagnóstica | Admisión | Modificar fecha/hora de una cita planificada, actualizando agendas de salas/médicos y notificando el cambio. |
| RF-ADM-06 | Cancelar cita diagnóstica | Admisión | Anular una cita agendada, liberando de forma automática el hueco en la agenda y sala correspondientes. |
| RF-ADM-07 | Gestionar agendas diarias de facultativos | Admisión | Visualizar y mantener la planificación de trabajo de los médicos, registrando incidencias, turnos, guardias o ausencias. |
| RF-ADM-08 | Gestionar listas de espera y huecos | Admisión | Administrar solicitudes en espera, reasignando huecos libres en función del nivel de prioridad clínica (urgente, preferente, ordinario). |
| RF-ADM-09 | Generar informes operativos de actividad | Admisión | Obtener reportes sobre tasa de ocupación de agendas, tiempos medios de espera para citación y estadísticas de cancelaciones. |
| RF-ADM-10\* | Buscar y consultar fichas de pacientes | Admisión | Localizar pacientes mediante filtros de búsqueda (DNI, nombre, SIP, fecha de nacimiento) para consultar su historial administrativo. |

#### **Como Administrador del Sistema**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-SYS-01 | Configurar parámetros del sistema | Adminstrador | Definir protocolos de trabajo, franjas horarias operativas, políticas de citación y criterios de asignación de prioridades. |
| RF-SYS-02 | Gestionar catálogo de tipos de prueba | Adminstrador | Configurar las modalidades diagnósticas (Rx, TAC, RM, ecografía...), duraciones estimadas, preparación previa requerida, uso de contraste y consentimientos. |
| RF-SYS-03 | Gestionar roles y permisos | Adminstrador | Crear, editar y dar de baja roles del sistema, asociando privilegios y políticas de control de acceso a cada uno (RBAC). |
| RF-SYS-04 | Auditar actividades y operaciones del sistema | Adminstrador | Inspeccionar los registros de actividad general, eventos técnicos de la aplicación y operaciones transaccionales realizadas por usuarios. |
| RF-SYS-05 | Auditar accesos a datos clínicos e imágenes | Adminstrador | Consultar y filtrar el registro de trazabilidad sobre consultas, descargas o modificaciones de expedientes médicos y ficheros DICOM. |
| RF-SYS-06 | Configurar integraciones con servicios hospitalarios | Adminstrador | Administrar conexiones y parámetros de interoperabilidad con sistemas externos (SSO corporativo, HCE, Admisión y RIS/PACS). |
| RF-SYS-07 | Generar estadísticas globales y reportes de uso | Adminstrador | Obtener cuadros de mando con métricas consolidadas sobre rendimiento asistencial, carga global del servicio y volumen de pruebas tramitadas. |
| RF-SYS-08\* | Gestionar salas y espacios diagnósticos | Adminstrador | Dar de alta, habilitar y configurar la disponibilidad de las salas de radiodiagnóstico e imagen médica. |
| RF-SYS-09\* | Gestionar equipos y recursos técnicos | Adminstrador | Registrar el inventario de escáneres/equipamiento médico, bloqueando agendas por averías, revisiones o mantenimiento técnico. |
| RF-SYS-10\* | Monitorizar estado y salud del sistema | Adminstrador | Visualizar el estado operativo de los componentes de backend, colas de trabajo y servicios simulados/reales de integración. |

### **Requisitos No Funcionales**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Característica | Requisito | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RNF-01 | Portabilidad / Compatibilidad | Soporte multidispositivo y multiplataforma | La solución debe permitir el acceso a través de clientes de escritorio (Windows, Linux, macOS), clientes móviles (Android, iOS, iPadOS) y navegadores web. |
| RNF-02 | Portabilidad / Idoneidad | Visor DICOM integrado | El cliente web debe incorporar visores de imagen médica compatibles con el estándar oficial DICOM. |
| RNF-03 | Interoperabilidad | Estándares sanitarios internacionales | El intercambio de información diagnóstica, clínica y citaciones debe procesarse mediante los estándares HL7, FHIR y DICOM. |
| RNF-04 | Interoperabilidad | Integración con sistemas hospitalarios | El sistema debe proveer capacidades para interactuar con el SSO corporativo, la Historia Clínica Electrónica (HCE), Admisión y RIS/PACS. |
| RNF-05 | Seguridad | Autenticación centralizada | Toda sesión de usuario debe autenticarse contra el sistema de inicio de sesión único (SSO) corporativo. |
| RNF-06 | Seguridad | Trazabilidad y auditoría de datos clínicos | El sistema debe registrar un histórico inmutable y auditable de accesos y modificaciones sobre informes, pruebas y datos médicos. |
| RNF-07 | Seguridad | Control de acceso basado en roles (RBAC) | Los privilegios de acceso y acción estarán estrictamente segmentados según el rol (Paciente, Médico, Personal Administrativo, Administrador). |
| RNF-08 | Mantenibilidad | Modularidad y bajo acoplamiento | El sistema debe mantener una arquitectura modular orientada a contratos, con alta cohesión y dependencias mínimas entre componentes. |



