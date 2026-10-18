## **Como Administrador del Sistema**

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

## Matriz de Trazabilidad: Requisitos Funcionales a Casos de Uso

| ID RF &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Requisito Funcional | ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Actor Principal | Actores Secundarios / Externos | Descripción del Caso de Uso |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **RF-SYS-01** | Configurar parámetros del sistema | **CU-SYS-01** | Configurar parámetros del sistema | Administrador | Servidor | Permite definir reglas de negocio globales, franjas horarias operativas, políticas de citación y criterios de asignación de prioridades clínicas. |
| **RF-SYS-02** | Gestionar catálogo de tipos de prueba | **CU-SYS-02** | Gestionar catálogo de tipos de prueba | Administrador | Servidor, RIS | Permite dar de alta, modificar y organizar modalidades diagnósticas (TAC, RM, Rx, ecografía), duraciones estándar, protocolos de preparación y uso de contrastes. |
| **RF-SYS-03** | Gestionar roles y permisos | **CU-SYS-03** | Gestionar roles y permisos | Administrador | Servidor, SSO Corporativo | Permite definir perfiles y políticas de control de acceso basadas en roles (RBAC), asignando privilegios sobre funciones y datos del sistema. |
| **RF-SYS-04** | Auditar actividades y operaciones del sistema | **CU-SYS-04** | Auditar actividades del sistema | Administrador | Servidor | Permite consultar, filtrar y exportar los registros de eventos de sistema, operaciones transaccionales y acciones críticas realizadas por usuarios. |
| **RF-SYS-05** | Auditar accesos a datos clínicos e imágenes | **CU-SYS-05** | Auditar accesos a datos clínicos | Administrador | Servidor, HCE, RIS / PACS | Permite inspeccionar los registros de trazabilidad de lecturas, descargas y modificaciones sobre historiales médicos y estudios de imagen DICOM (cumplimiento RGPD). |
| **RF-SYS-06** | Configurar integraciones con servicios hospitalarios | **CU-SYS-06** | Configurar integraciones hospitalarias | Administrador | Servidor, SSO, HCE, Admisión / HIS, RIS / PACS | Permite administrar parámetros de conexión, credenciales, endpoints y protocolos de interoperabilidad (HL7/FHIR/DICOM) con sistemas externos. |
| **RF-SYS-07** | Generar estadísticas globales y reportes de uso | **CU-SYS-07** | Generar estadísticas globales | Administrador | Servidor | Permite consultar cuadros de mando e informes consolidados sobre volumen de pruebas, tiempos de respuesta, ocupación y rendimiento asistencial del servicio. |
| **RF-SYS-08** | Gestionar salas y espacios diagnósticos | **CU-SYS-08** | Gestionar salas diagnósticas | Administrador | Servidor, Admisión / HIS | Permite dar de alta, configurar características técnicas y gestionar la disponibilidad operativa o bloqueo de las salas de radiodiagnóstico. |
| **RF-SYS-09** | Gestionar equipos y recursos técnicos | **CU-SYS-09** | Gestionar equipos y recursos técnicos | Administrador | Servidor, RIS | Permite inventariar dispositivos y escáneres médicos, programar ventanas de mantenimiento preventivo y registrar averías técnicas fuera de servicio. |
| **RF-SYS-10** | Monitorizar estado y salud del sistema | **CU-SYS-10** | Monitorizar salud del sistema | Administrador | Servidor | Permite supervisar en tiempo real métricas de salud de la plataforma, latencias, estado de colas y disponibilidad de conectores con servicios externos. |

## Diagrama UML de los casos de uso

![Diagrama CU SysAdm](img/cu-administrador.png)