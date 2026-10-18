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

En esta sección se detallan los requisitos funcionales y su correspondencia con los casos de uso. Emplazamos la información en páginas independientes para facilitar su visualización.

* [[Módulo Común (Todos los usuarios)]|RF-comun]] — Casos de uso base, autenticación y sesión.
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


