## **RF - Como Pacientes**

| ID &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Nombre  | Actor | Descripción detallada |
| :---- | :---- | :---- | :---- |
| RF-PAC-01 | Consultar citas programadas | Paciente | Visualizar la lista y el detalle de citas asignadas (fecha, hora, sala, tipo de prueba e instrucciones previas). |
| RF-PAC-02 | Gestionar cita programada | Paciente | Confirmar asistencia, solicitar cambio de fecha/hora o solicitar la cancelación de una cita previamente asignada. |
| RF-PAC-03 | Recibir notificaciones y recordatorios | Paciente | Consultar y recibir alertas (en la aplicación cliente) sobre próximas citas, instrucciones de preparación y disponibilidad de nuevos informes. |
| RF-PAC-04 | Consultar historial de pruebas realizadas | Paciente | Acceder al histórico de pruebas diagnósticas realizadas y visualizar el estado o resultado de sus informes. |
| RF-PAC-05 | Comunicar incidencias | Paciente | Enviar partes de incidencias, dudas o reclamaciones relativas al servicio o a una prueba en particular. |
| RF-PAC-06 | Realizar encuestas de satisfacción | Paciente | Cumplimentar cuestionarios de valoración sobre la atención y el servicio recibido tras una prueba diagnóstica. |
| RF-PAC-07 | Consultar pruebas de seguimiento | Paciente | Visualizar los planes de seguimiento y revisiones periódicas pautadas por el médico (cribados, nódulos, etc.). |

## Matriz de Trazabilidad: Requisitos Funcionales a Casos de Uso

| ID RF &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Requisito Funcional | ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Actor Principal | Actores Secundarios / Externos | Descripción del Caso de Uso |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF-PAC-01** | Consultar citas programadas | **CU-PAC-01** | Consultar citas programadas | Paciente | Servidor, HIS / Admisión | Permite al paciente visualizar la relación y el detalle de citas asignadas (fecha, hora, sala, tipo de prueba e instrucciones médicas previas). |
| **RF-PAC-02** | Gestionar cita programada | **CU-PAC-02** | Gestionar cita programada | Paciente | Servidor, HIS / Admisión | Permite al paciente confirmar asistencia, solicitar un cambio de fecha/hora o solicitar la cancelación de una cita previamente asignada. |
| **RF-PAC-03** | Recibir notificaciones y recordatorios | **CU-PAC-03** | Recibir notificaciones y recordatorios | Paciente | Servidor | Permite consultar y recibir alertas en la aplicación cliente relativas a próximas citas, preparación clínica o nuevos informes disponibles. |
| **RF-PAC-04** | Consultar historial de pruebas realizadas | **CU-PAC-04** | Consultar historial de pruebas e informes | Paciente | Servidor, HCE / RIS | Permite acceder al histórico de pruebas diagnósticas realizadas y comprobar el estado o dictamen final de sus informes asociados. |
| **RF-PAC-05** | Comunicar incidencias | **CU-PAC-05** | Comunicar incidencias o reclamaciones | Paciente | Servidor | Permite registrar y enviar partes de incidencias, dudas o reclamaciones formales sobre el servicio o una prueba concreta. |
| **RF-PAC-06** | Realizar encuestas de satisfacción | **CU-PAC-06** | Cumplimentar encuesta de satisfacción | Paciente | Servidor | Permite responder cuestionarios de calidad y valoración asistencial tras la realización de una prueba diagnóstica. |
| **RF-PAC-07** | Consultar pruebas de seguimiento | **CU-PAC-07** | Consultar pruebas de seguimiento periódico | Paciente | Servidor, HCE | Permite visualizar los planes de seguimiento y revisiones periódicas calendarizadas por el facultativo (cribados, nódulos, revisiones oncológicas). |

## Diagrama UML de los casos de uso

![Diagrama CU Común](img/cu-paciente.png)