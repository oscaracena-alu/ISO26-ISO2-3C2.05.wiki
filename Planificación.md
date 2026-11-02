# 📅 Planificación del Proyecto (PUD / RADIT)

En esta página se define la planificación formal del proyecto siguiendo la metodología del **Proceso Unificado de Desarrollo (PUD)** y el ciclo disciplinar **RADIT** (*Requisitos, Análisis, Diseño, Implementación, Pruebas*).

---

## ⚙️ Criterios y Restricciones Metodológicas

La planificación se rige estrictamente por los principios acordados en el proyecto:

1. **Regla de mapeo 1:1:1 ([RES-08](Requisitos-y-casos-de-uso.md#restricciones)):**
   $$1\text{ Requisito Funcional (RF)} \equiv 1\text{ Caso de Uso (CU)} \equiv 1\text{ Iteración}$$
   Cada Caso de Uso del sistema se aborda de forma íntegra en su propia iteración independiente.
2. **Estructura del Equipo ([Equipo y roles](Equipo-y-roles.md)):**
   El equipo está integrado por **7 personas** distribuidas en **3 sub-equipos de trabajo simultáneo**:
   * **Sub-equipo 1 (2 personas):** Rodrigo Juanes Díaz-Carralero y Óscar Aceña Herrera.
   * **Sub-equipo 2 (2 personas):** Miguel Ángel León Mata y Gabriel Martín García-Aranda.
   * **Sub-equipo 3 (3 personas):** Pedro Molero Arenas, Rubén León Castellanos y Javier Prieto Jaime.
3. **Ejecución en Rondas de Trabajo en Paralelo:**
   Los 45 Casos de Uso se distribuyen en **15 rondas de desarrollo en paralelo**. En cada ronda, los 3 sub-equipos avanzan de forma concurrente sobre 3 iteraciones (3 CU distintos), respetando estrictamente la matriz de dependencias topológicas de dominio.
4. **Fases del Proceso Unificado de Desarrollo ([RES-07](Requisitos-y-casos-de-uso.md#restricciones)):**
   * **Fase de Inicio (Iteración 0):** Delimitación del alcance, captura de requisitos, arquitectura inicial y wiki (coste fijo 1.000 €).
   * **Fase de Elaboración (Iteraciones 01 a 09 — Rondas 1 a 3):** Construcción de la **Línea Base de la Arquitectura**, mitigando los riesgos tecnológicos críticos (seguridad/SSO, modelo central de persistencia, concurrencia en citas y visor DICOM/PACS).
   * **Fase de Construcción (Iteraciones 10 a 45 — Rondas 4 a 15):** Desarrollo incremental del resto de la funcionalidad clínica, portal de paciente, herramientas administrativas y extensiones.
   * **Fase de Transición (Iteración Final N):** Pruebas finales de aceptación, empaquetado, despliegue y cierre de proyecto (coste fijo 2.000 €).
5. **Criterio de Prioridad Numérica y Regla de Desempate:**
   La columna **Prioridad** incorpora un valor numérico en escala de **1 a 10** para resolver de forma determinista la asignación de tareas:
   * **1 – 3:** Prioridad Crítica / Muy Alta (Línea Base de la Arquitectura, cimientos de persistencia, concurrencia e integración PACS).
   * **4 – 5:** Prioridad Alta (Flujo asistencial central, emisión de informes, firma digital y portal de citas del paciente).
   * **6 – 7:** Prioridad Media-Alta (Gestión de agendas, listas de espera, seguimientos periódicos y mantenimiento censal).
   * **8 – 9:** Prioridad Media-Baja (Canales de notificación, auditoría de seguridad y trazabilidad RGPD).
   * **10:** Prioridad Baja / Opcional (Extensiones analíticas, cuadros de mando y telemetría de infraestructura).
   > *Regla de Desempate:* En caso de igualdad de condiciones (múltiples tareas con dependencias satisfechas disponibles para ser abordadas), el sub-equipo libre seleccionará siempre aquella con el **menor valor numérico de prioridad**.
6. **Desacoplamiento de Dependencias Transversales mediante Mocks (Ronda 1):**
   Aunque `CU-COM-01` (Autenticación e Inicio de Sesión) constituye una precondición perimetral de seguridad para interactuar con la plataforma, no representa una dependencia funcional sobre el modelo de datos de `CU-ADM-01` (Alta de paciente) ni de `CU-SYS-02` (Catálogo de tipos de prueba). Para posibilitar el avance concurrente de los tres sub-equipos desde la primera ronda sin incurrir en bloqueos de personal (*waste*), el Sub-equipo 1 y el Sub-equipo 2 desarrollan sus casos de uso empleando *mocks* y tokens de prueba acordados por contrato de interfaz. La integración con el middleware de autenticación real de `CU-COM-01` (a cargo del Sub-equipo 3) se consolida al cierre de la iteración durante la disciplina de integración y pruebas en la rama principal.

---

## 📋 Tabla de Planificación y Asignación de Casos de Uso

La siguiente tabla presenta los **45 Casos de Uso** ordenados rigurosamente según su secuencia de precedencia y desbloqueo técnico.

| Iteración &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Fase | ID CU | Prioridad |
| :--- | :--- | :--- | :--- |
| **Iteración 01** *(R1 · SE3)* | Elaboración | **[[CU-COM-01]]** — Iniciar sesión | 1 (Alta) |
| **Iteración 02** *(R1 · SE1)* | Elaboración | **CU-ADM-01** — Dar de alta a paciente | 1 (Alta) |
| **Iteración 03** *(R1 · SE2)* | Elaboración | **CU-SYS-02** — Gestionar catálogo de tipos de prueba | 1 (Alta) |
| **Iteración 04** *(R2 · SE1)* | Elaboración | **CU-SYS-03** — Gestionar roles y permisos (RBAC) | 2 (Alta) |
| **Iteración 05** *(R2 · SE2)* | Elaboración | **CU-ADM-10** — Buscar y consultar pacientes | 2 (Alta) |
| **Iteración 06** *(R2 · SE3)* | Elaboración | **CU-MED-01** — Solicitar/prescribir prueba diagnóstica | 2 (Alta) |
| **Iteración 07** *(R3 · SE1)* | Elaboración | **CU-ADM-04** — Asignar cita diagnóstica | 3 (Alta) |
| **Iteración 08** *(R3 · SE2)* | Elaboración | **CU-MED-05** — Registrar realización de prueba e incidencias | 3 (Alta) |
| **Iteración 09** *(R3 · SE3)* | Elaboración | **CU-MED-07** — Consultar informes e imágenes DICOM (PACS) | 3 (Alta) |
| **Iteración 10** *(R4 · SE1)* | Construcción | **CU-MED-06** — Redactar y emitir informe diagnóstico | 4 (Alta) |
| **Iteración 11** *(R4 · SE2)* | Construcción | **CU-ADM-05** — Reprogramar cita diagnóstica | 4 (Alta) |
| **Iteración 12** *(R4 · SE3)* | Construcción | **CU-PAC-01** — Consultar citas programadas | 4 (Alta) |
| **Iteración 13** *(R5 · SE2)* | Construcción | **CU-MED-11** — Firmar digitalmente informe médico | 4 (Alta) |
| **Iteración 14** *(R5 · SE1)* | Construcción | **CU-ADM-06** — Cancelar cita diagnóstica | 4 (Alta) |
| **Iteración 15** *(R5 · SE3)* | Construcción | **CU-PAC-02** — Gestionar cita programada desde App | 4 (Alta) |
| **Iteración 16** *(R6 · SE1)* | Construcción | **CU-PAC-04** — Consultar historial de pruebas e informes | 5 (Alta) |
| **Iteración 17** *(R6 · SE2)* | Construcción | **CU-MED-09** — Modificar o cancelar prescripción pendiente | 5 (Media) |
| **Iteración 18** *(R6 · SE3)* | Construcción | **CU-MED-03** — Consultar y gestionar estado de solicitudes | 5 (Media) |
| **Iteración 19** *(R7 · SE1)* | Construcción | **CU-SYS-01** — Configurar parámetros del sistema | 6 (Media) |
| **Iteración 20** *(R7 · SE3)* | Construcción | **CU-SYS-08** — Gestionar salas y espacios diagnósticos | 6 (Media) |
| **Iteración 21** *(R7 · SE2)* | Construcción | **CU-SYS-09** — Gestionar equipos y recursos técnicos | 6 (Media) |
| **Iteración 22** *(R8 · SE1)* | Construcción | **CU-ADM-08** — Gestionar listas de espera y huecos | 6 (Media) |
| **Iteración 23** *(R8 · SE2)* | Construcción | **CU-ADM-07** — Gestionar agendas diarias de facultativos | 6 (Media) |
| **Iteración 24** *(R8 · SE3)* | Construcción | **CU-MED-02** — Prescribir pruebas de seguimiento periódico | 6 (Media) |
| **Iteración 25** *(R9 · SE3)* | Construcción | **CU-PAC-07** — Consultar pruebas de seguimiento periódico | 7 (Media) |
| **Iteración 26** *(R9 · SE1)* | Construcción | **CU-MED-04** — Consultar agendas de realización disponibles | 7 (Media) |
| **Iteración 27** *(R9 · SE2)* | Construcción | **CU-MED-10** — Adjuntar documentación clínica a la solicitud | 7 (Media) |
| **Iteración 28** *(R10 · SE2)* | Construcción | **CU-ADM-02** — Modificar datos de un paciente | 7 (Media) |
| **Iteración 29** *(R10 · SE1)* | Construcción | **CU-ADM-03** — Dar de baja a un paciente | 7 (Media) |
| **Iteración 30** *(R10 · SE3)* | Construcción | **CU-COM-04** — Configurar canal de notificaciones | 7 (Media) |
| **Iteración 31** *(R11 · SE1)* | Construcción | **CU-PAC-03** — Recibir notificaciones y recordatorios | 8 (Media) |
| **Iteración 32** *(R11 · SE2)* | Construcción | **CU-MED-12** — Recibir alertas médicas e incidencias | 8 (Media) |
| **Iteración 33** *(R11 · SE3)* | Construcción | **CU-COM-02** — Cierre de sesión (Logout) | 8 (Media) |
| **Iteración 34** *(R12 · SE1)* | Construcción | **CU-COM-05** — Recuperar / Restablecer credenciales | 8 (Media) |
| **Iteración 35** *(R12 · SE2)* | Construcción | **CU-SYS-05** — Auditar accesos a datos clínicos e imágenes | 8 (Media) |
| **Iteración 36** *(R12 · SE3)* | Construcción | **CU-COM-03** — Consultar y gestionar perfil personal | 9 (Baja) |
| **Iteración 37** *(R13 · SE1)* | Construcción | **CU-PAC-06** — Cumplimentar encuesta de satisfacción | 9 (Baja) |
| **Iteración 38** *(R13 · SE3)* | Construcción | **CU-COM-06** — Consultar y gestionar consentimientos y privacidad | 9 (Baja) |
| **Iteración 39** *(R13 · SE2)* | Construcción | **CU-PAC-05** — Comunicar incidencias o reclamaciones | 9 (Baja) |
| **Iteración 40** *(R14 · SE2)* | Construcción | **CU-ADM-09** — Generar informes operativos de actividad | 9 (Baja) |
| **Iteración 41** *(R14 · SE3)* | Construcción | **CU-MED-08** — Consultar estadísticas asistenciales del facultativo | 9 (Baja) |
| **Iteración 42** *(R14 · SE1)* | Construcción | **CU-SYS-04** — Auditar actividades y operaciones del sistema | 9 (Baja) |
| **Iteración 43** *(R15 · SE3)* | Construcción | **CU-SYS-06** — Configurar integraciones con servicios hospitalarios | 10 (Baja) |
| **Iteración 44** *(R15 · SE2)* | Construcción | **CU-SYS-07** — Generar estadísticas globales y reportes de uso | 10 (Baja) |
| **Iteración 45** *(R15 · SE1)* | Construcción | **CU-SYS-10** — Monitorizar estado y salud del sistema | 10 (Baja) |

> **Leyenda de sub-equipos y rondas:**
> * `R#`: Ronda de trabajo en paralelo (de la 1 a la 15).
> * `SE1`: Sub-equipo 1 (Rodrigo Juanes y Óscar Aceña — 2 personas).
> * `SE2`: Sub-equipo 2 (Miguel Ángel León y Gabriel Martín — 2 personas).
> * `SE3`: Sub-equipo 3 (Pedro Molero, Rubén León y Javier Prieto — 3 personas).
