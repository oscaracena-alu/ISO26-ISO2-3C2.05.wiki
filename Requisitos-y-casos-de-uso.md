# 🎯 Requisitos y Casos de Uso

En esta sección se detallan los actores identificados, el catálogo de requisitos funcionales y no funcionales, las restricciones del proyecto y el modelado de casos de uso correspondiente a la fase de Inicio (Iteración 0).

## Actores del Sistema

### Actores Humanos 
* **Usuario del Sistema (Abstracto):** Actor base del que heredan todos los perfiles. Agrupa la autenticación centralizada (SSO), logout y gestión básica de perfil.
* **Paciente:** Usuario asistencial que consulta y gestiona sus citas, revisa su histórico de pruebas, recibe avisos y comunica incidencias.
* **Médico:** Facultativo clínico que prescribe pruebas diagnósticas y de seguimiento, consulta agendas de realización, emite informes y visualiza imágenes médicas. Hereda las funcionalidades personales del Paciente.
* **Personal Administrativo / Admisión:** Gestiona el censo de pacientes, asigna y reprograma citas, administra las agendas diarias de facultativos y gestiona listas de espera.
* **Administrador del Sistema:** Responsable de la configuración de parámetros globales, catálogo de tipos de prueba, gestión de roles/permisos (RBAC), auditoría e infraestructura.

### Actores Sistema / Temporizadores 
* **Aplicación Cliente:** Cliente web, móvil o de escritorio que consume los servicios de la API del servidor.
* **SSO Corporativo:** Proveedor de identidad federada del hospital/SESCAM para validación de credenciales.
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
| RES-12 | Simulación de servicios hospitalarios | Los servicios externos (SSO, HCE, Admisión, RIS/PACS) se integran mediante interfaces cuyos contratos pueden ser simulados. |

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
| RNF-01 | Portabilidad / Compatibilidad | Soporte multidispositivo y multiplataforma | La solución debe permitir el acceso a través de clientes de escritorio (Windows, Linux, macOS), clientes móviles (Android, iOS, iPadOS) y navegadores web. |
| RNF-02 | Portabilidad / Idoneidad | Visor DICOM integrado | El cliente web debe incorporar visores de imagen médica compatibles con el estándar oficial DICOM. |
| RNF-03 | Interoperabilidad | Estándares sanitarios internacionales | El intercambio de información diagnóstica, clínica y citaciones debe procesarse mediante los estándares HL7, FHIR y DICOM. |
| RNF-04 | Interoperabilidad | Integración con sistemas hospitalarios | El sistema debe proveer capacidades para interactuar con el SSO corporativo, la Historia Clínica Electrónica (HCE), Admisión y RIS/PACS. |
| RNF-05 | Seguridad | Autenticación centralizada | Toda sesión de usuario debe autenticarse contra el sistema de inicio de sesión único (SSO) corporativo. |
| RNF-06 | Seguridad | Trazabilidad y auditoría de datos clínicos | El sistema debe registrar un histórico inmutable y auditable de accesos y modificaciones sobre informes, pruebas y datos médicos. |
| RNF-07 | Seguridad | Control de acceso basado en roles (RBAC) | Los privilegios de acceso y acción estarán estrictamente segmentados según el rol (Paciente, Médico, Personal Administrativo, Administrador). |
| RNF-08 | Mantenibilidad | Modularidad y bajo acoplamiento | El sistema debe mantener una arquitectura modular orientada a contratos, con alta cohesión y dependencias mínimas entre componentes. |

# Dependencias entre Casos de Uso y Línea Base de la Arquitectura

## 1. Línea Base de la Arquitectura (Fase de Elaboración)

En el PUD, la **Línea Base de la Arquitectura** (*Architectural Baseline*) se alcanza al finalizar la fase de **Elaboración**. Su propósito es mitigar los riesgos técnicos más críticos, fijar el modelo de dominio central y validar los mecanismos de integración externa mediante incrementos ejecutables.

Los siguientes casos de uso constituyen obligatoriamente la línea base del sistema y **deben desarrollarse en primer lugar**:

| ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre del Caso de Uso | Componente / Riesgo que Mitiga | Justificación Técnica en la Arquitectura |
| :--- | :--- | :--- | :--- |
| **CU-COM-01** | Autenticación e Inicio de Sesión | Seguridad, SSO y Sesiones | Es la precondición transversal de seguridad; valida el patrón de autenticación (tokens/JWT) y control de acceso RBAC. |
| **CU-ADM-01** | Dar de alta a un paciente | Entidad Central *Paciente* e HIS | Define la persistencia del paciente y el adaptador de sincronización con el censo del hospital (HIS). |
| **CU-MED-01** | Solicitar/prescribir prueba diagnóstica | Entidad Central *Prescripción* | Modela la entidad central del negocio clínico y la comunicación inicial con el servicio de Historia Clínica (HCE). |
| **CU-ADM-04** | Asignar cita diagnóstica | Entidad Central *Cita* y Agendas | Resuelve la concurrencia de reservas, el bloqueo de recursos hospitalarios y el enlace entre Paciente y Prescripción. |
| **CU-MED-07** | Consultar informes e imágenes de pacientes | Adaptador PACS / Visor DICOM | Mitiga el mayor riesgo de integración técnica: consumo del protocolo DICOM/WADO y renderizado de imágenes médicas pesadas. |
| **CU-SYS-03** | Gestionar roles y permisos | Mecanismo de Autorización | Establece el modelo de seguridad granular para diferenciar permisos entre Médicos, Administrativos y Pacientes. |

---

## 2. Matriz de Dependencias Directas 

La siguiente tabla recoge las dependencias funcionales entre casos de uso. Un caso de uso sucesor no puede ejecutarse ni completarse satisfactoriamente si su caso antecedente no ha establecido previamente el estado requerido en el sistema.

| Caso de Uso Sucesor (Dependiente) | Depende de (Antecedente Obligatorio) | Condición / Estado de Dominio Requerido |
| :--- | :--- | :--- |
| **Todos los Casos de Uso** (excepto Login) | **CU-COM-01** (Autenticación) | El usuario debe poseer una sesión válida y un token activo con su rol verificado. |
| **CU-MED-01** (Prescribir prueba) | **CU-ADM-01** / **CU-ADM-10** (Alta o Búsqueda de Paciente) | El paciente debe existir y estar activo en el censo para poder asociarle una orden clínica. |
| **CU-ADM-04** (Asignar cita) | **CU-MED-01** (Prescribir prueba) | Debe existir previamente una solicitud médica registrada en estado "Pendiente de Cita". |
| **CU-ADM-04** (Asignar cita) | **CU-SYS-08** / **CU-SYS-09** (Salas y Equipos) | Los recursos físicos (sala de rayos, TAC, resonancia) deben estar registrados y operativos. |
| **CU-PAC-01** (Consultar citas) | **CU-ADM-04** (Asignar cita) | Deben existir citas agendadas asociadas al identificador del paciente consultor. |
| **CU-PAC-02** (Gestionar/Modificar cita) | **CU-ADM-04** (Asignar cita) | Solo se pueden reprogramar o cancelar citas que estén previamente en estado "Programada". |
| **CU-MED-05** (Registrar ejecución en sala) | **CU-ADM-04** (Asignar cita) | La prueba debe estar formalmente citada en la agenda del día para admitir su ejecución técnica. |
| **CU-MED-06** (Redactar informe) | **CU-MED-05** (Registrar ejecución en sala) | La prueba diagnóstica debe haber sido realizada físicamente antes de poder emitir el dictamen. |
| **CU-MED-07** (Imágenes DICOM) | **CU-MED-05** (Registrar ejecución en sala) | El estudio debe haber concluido en sala y transferido los ficheros DICOM al PACS. |
| **CU-MED-11** (Firmar informe médico) | **CU-MED-06** (Redactar informe) | Requiere la existencia de un borrador de informe redactado y pendiente de firma digital. |
| **CU-PAC-04** (Consultar historial/informes) | **CU-MED-11** (Firmar informe) | Los pacientes solo pueden acceder a resultados e informes que cuenten con firma y validación médica. |
| **CU-PAC-06** (Encuesta de satisfacción) | **CU-MED-05** (Registrar realización) | La encuesta de calidad solo se activa una vez completada la atención del paciente en el servicio. |
| **CU-MED-09** (Modificar/cancelar prescripción) | **CU-MED-01** (Prescribir prueba) | Solo se pueden revocar prescripciones que aún no hayan sido consumidas por una cita asignada. |
| **CU-ADM-05** / **CU-ADM-06** (Reprogramar/Cancelar cita) | **CU-ADM-04** (Asignar cita) | Requiere una reserva preexistente activa sobre la agenda hospitalaria. |

---

## 3. Secuenciación por Fases del Proceso Unificado (PUD)

La secuenciación temporal de las iteraciones se divide en dos grandes etapas:

### 3.1. Fase de Elaboración: Consolidación Arquitectónica
*Objetivo:* Implementar un núcleo vertical ejecutable que comunique cliente, servidor, base de datos y sistemas externos prioritarios.

1. **Iteración 1 (Seguridad Base):** `CU-COM-01` (Autenticación) y `CU-SYS-03` (Roles y Permisos).
2. **Iteración 2 (Entidad Clínica Central):** `CU-ADM-01` (Alta de Paciente) y `CU-ADM-10` (Búsqueda de Pacientes).
3. **Iteración 3 (Flujo Asistencial Núcleo):** `CU-MED-01` (Prescripción Médica) y `CU-ADM-04` (Asignación de Cita).
4. **Iteración 4 (Integración Técnica Crítica):** `CU-MED-07` (Conector PACS y Visualización DICOM).

### 3.2. Fase de Construcción: Completitud Funcional
*Objetivo:* Desarrollar los casos de uso restantes sobre los componentes ya estabilizados, añadiendo servicios secundarios y de gestión avanzada.

1. **Gestión de Citas del Paciente:** `CU-PAC-01` (Consultar citas), `CU-PAC-02` (Gestionar cita), `CU-ADM-05` (Reprogramar) y `CU-ADM-06` (Cancelar).
2. **Cierre del Circuito Radiológico:** `CU-MED-05` (Ejecución en sala), `CU-MED-06` (Redactar informe), `CU-MED-11` (Firmar informe) y `CU-PAC-04` (Consulta por el paciente).
3. **Soporte y Calidad:** `CU-PAC-05` (Incidencias), `CU-PAC-06` (Encuestas) y `CU-PAC-03` (Notificaciones/Recordatorios).
4. **Administración y Auditoría:** `CU-SYS-01` (Configuración), `CU-SYS-04` (Auditoría de actividad) y `CU-SYS-07` (Estadísticas globales).


