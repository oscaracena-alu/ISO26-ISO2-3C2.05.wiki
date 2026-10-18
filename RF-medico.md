## **RF - Como Médico**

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

## Matriz de Trazabilidad: Requisitos Funcionales a Casos de Uso

| ID RF &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Requisito Funcional | ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Actor Principal | Actores Secundarios / Externos | Descripción del Caso de Uso |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **RF-MED-01** | Solicitar/prescribir prueba diagnóstica | **CU-MED-01** | Solicitar prueba diagnóstica | Médico | Servidor, Admisión / HIS | Registrar una solicitud indicando datos clínicos, justificación médica y prioridad (urgente, preferente, ordinario). |
| **RF-MED-02** | Prescribir pruebas de seguimiento periódico | **CU-MED-02** | Prescribir pruebas de seguimiento | Médico | Servidor, HCE | Pautar pruebas con cadencia periódica (cribados, nódulos, oncología) que programen la necesidad recurrente de citas. |
| **RF-MED-03** | Consultar y gestionar estado de solicitudes | **CU-MED-03** | Consultar estado de solicitudes | Médico | Servidor | Monitorizar la tramitación de las peticiones realizadas (pendientes, citadas, realizadas o informadas). |
| **RF-MED-04** | Consultar agendas de realización disponibles | **CU-MED-04** | Consultar agendas de realización | Médico | Servidor, Admisión | Visualizar huecos y disponibilidad de las salas/equipos de diagnóstico para estimar plazos asistenciales. |
| **RF-MED-05** | Registrar realización de la prueba e incidencias | **CU-MED-05** | Registrar realización e incidencias | Médico | Servidor, RIS | Dejar constancia de la ejecución técnica de la prueba y registrar anomalías producidas durante el procedimiento. |
| **RF-MED-06** | Redactar y emitir informe diagnóstico | **CU-MED-06** | Redactar informe diagnóstico | Médico | Servidor, HCE / RIS | Crear la interpretación clínica y dictamen médico correspondiente a una prueba realizada. |
| **RF-MED-07** | Consultar informes e imágenes de pacientes | **CU-MED-07** | Consultar informes e imágenes DICOM | Médico | Servidor, Visor PACS | Acceder al historial diagnóstico y visualización de imágenes médicas (vía visor compatible DICOM) de sus pacientes. |
| **RF-MED-08** | Consultar estadísticas asistenciales del facultativo | **CU-MED-08** | Consultar estadísticas asistenciales | Médico | Servidor | Explotación de métricas sobre tiempos de espera de sus solicitudes, uso de salas y adherencia al seguimiento pautado. |
| **RF-MED-09** | Modificar o cancelar solicitudes pendientes | **CU-MED-09** | Modificar o cancelar solicitudes | Médico | Servidor, Admisión | Permitir la anulación o edición clínica de peticiones mientras no hayan sido formalmente citadas por admisión. |
| **RF-MED-10** | Adjuntar documentación clínica a la solicitud | **CU-MED-10** | Adjuntar documentación clínica | Médico | Servidor, HCE | Incorporar antecedentes relevantes, informes externos o consentimientos previos al emitir la prescripción. |
| **RF-MED-11** | Firmar digitalmente informe médico | **CU-MED-11** | Firmar informe médico | Médico | Servidor, PKI Corporativa | Validación formal, cierre y firma electrónica inmutable del dictamen radiológico emitido. |
| **RF-MED-12** | Recibir alertas médicas e incidencias | **CU-MED-12** | Recibir alertas e incidencias | Médico | Servidor | Notificación prioritaria de incidencias técnicas en sala o de resultados críticos que requieran atención inmediata. |

## Diagrama UML de los casos de uso

![Diagrama CU Médico](img/cu-medico.png)