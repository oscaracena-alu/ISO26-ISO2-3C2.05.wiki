## **Como Gestión (Admisión)**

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

# Matriz de Trazabilidad: Requisitos Funcionales a Casos de Uso

| ID RF &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Requisito Funcional | ID CU &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Actor Principal | Actores Secundarios / Externos | Descripción del Caso de Uso |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| **RF-ADM-01** | Dar de alta a un paciente | [[CU-ADM-01]] | Dar de alta a paciente | Personal Administrativo | Servidor, Admisión / HIS | Registrar nuevos pacientes en el sistema validando unicidad identificativa (DNI/SIP) y registrando sus datos demográficos y de contacto. |
| **RF-ADM-02** | Modificar datos de un paciente | **CU-ADM-02** | Modificar datos de paciente | Personal Administrativo | Servidor, Admisión / HIS | Actualizar la información de filiación, cobertura administrativa o canales de contacto de un paciente existente. |
| **RF-ADM-03** | Dar de baja a un paciente | **CU-ADM-03** | Dar de baja a paciente | Personal Administrativo | Servidor, Admisión / HIS | Tramitar la baja o desactivación lógica de un paciente en el censo activo del sistema. |
| **RF-ADM-04** | Asignar cita para prueba solicitada | **CU-ADM-04** | Asignar cita diagnóstica | Personal Administrativo | Servidor, Admisión / HIS | Programar fecha, hora y sala diagnóstica para peticiones prescritas por facultativos, validando agendas y evitando solapamientos. |
| **RF-ADM-05** | Reprogramar cita diagnóstica | **CU-ADM-05** | Reprogramar cita diagnóstica | Personal Administrativo | Servidor, Admisión / HIS | Modificar fecha u hora de una cita ya agendada, liberando el hueco anterior, actualizando la agenda médica y disparando la notificación al paciente. |
| **RF-ADM-06** | Cancelar cita diagnóstica | **CU-ADM-06** | Cancelar cita diagnóstica | Personal Administrativo | Servidor, Admisión / HIS | Anular una cita agendada, registrando el motivo de cancelación y liberando inmediatamente el recurso/sala para reasignación. |
| **RF-ADM-07** | Gestionar agendas diarias de facultativos | **CU-ADM-07** | Gestionar agendas de facultativos | Personal Administrativo | Servidor | Visualizar y mantener la planificación de trabajo de los médicos radiólogos (turnos, guardias, ausencias e incidencias en servicio). |
| **RF-ADM-08** | Gestionar listas de espera y huecos | **CU-ADM-08** | Gestionar listas de espera y huecos | Personal Administrativo | Servidor, Admisión / HIS | Administrar solicitudes en espera de citación, reasignando huecos libres y cancelaciones en función del nivel de prioridad médica (urgente, preferente, ordinario). |
| **RF-ADM-09** | Generar informes operativos de actividad | **CU-ADM-09** | Generar informes operativos | Personal Administrativo | Servidor | Obtener reportes sobre porcentaje de ocupación de salas/equipos, demoras medias para citación y tasas de inasistencia o cancelación. |
| **RF-ADM-10** | Buscar y consultar fichas de pacientes | **CU-ADM-10** | Buscar y consultar pacientes | Personal Administrativo | Servidor, Admisión / HIS, HCE | Localizar pacientes mediante criterios de búsqueda (DNI, SIP, nombre o fecha de nacimiento) para revisar citas e histórico administrativo. |

## Diagrama UML de los casos de uso

![Diagrama CU Admisión](img/cu-admision.png)