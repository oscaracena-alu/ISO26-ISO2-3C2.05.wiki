# Acta de Reunión - 04

### 📅 Información General
* **Fecha:** 06/11/2026
* **Hora:** [10:00] - [10:50]
* **Lugar / Medio:** Teams
* **Coordinador:** Gabriel Martín García-Aranda
* **Secretario:** Rodrigo Juanes Díaz-Carralero

### 👥 Asistentes
* Gabriel Martín García-Aranda
* Rodrigo Juanes Díaz-Carralero
* Óscar Aceña Herrera
* Miguel Ángel León Mata
* Pedro Molero Arenas
* Javier Prieto Jaime
* Rubén León Castellanos

### 🎯 Objetivos de la Sesión
1. Rvisar y validar el documento final con la planificación y estimación global del proyecto.
2. Analizar el presupuesto, los factores de reducción de la IA y los cronogramas alternativos (jornada completa vs. dedicación académica).
3. Asignar el rol de Autoridad de Gestión de Configuración.

### 💬 Temas Tratados y Discusión
* **Punto 1: Revisión del documento con la planificación**
  * Se repasa el contenido del documento, que incluye la introducción, suposiciones, los 45 casos de uso de la Wiki y los anexos con las tablas de estimación y el diagrama de Gantt.
* **Punto 2: Presupuesto y optimización mediante IA**
  * Se analiza el consumo de tokens y los factores de reducción del esfuerzo gracias al uso de la IA. A pesar de que el coste estimado en tokens resulta muy bajo (aproximadamente 12 €), se decide mantener los valores actuales debido a la falta de información sobre la cantidad de tokens que se utilizan normalmente para este tipo de proyectos.
* **Punto 3: Estimación del proyecto**
  * Se debaten los dos escenarios de planificación del proyecto (jornada de 40 horas semanales frente a una dedicación académica más realista de unas 2 horas diarias). Se asume este último enfoque realista, distribuyendo el trabajo en rondas paralelas mediante subequipos y empleando objetos simulados (mocks) para evitar que algunos equipos se queden un tiempo bloqueados por dependencias.
* **Punto 4: Validación de decisiones**
  * Se repasan y validan las decisiones de diseño pendientes, incluyendo el uso de Java, la interfaz web responsive en lugar de apps móviles nativas, y el sistema de versionado semántico.
* **Punto 5: Asignación del rol Autoridad de Gestión de Configuración**
  * Se le asigna el rol de Autoridad de Gestión de Configuración a Pedro Molero Arenas y Javier Prieto Jaime.
* **Punto 6: Inicio del desarrollo del sistema**
  * Se acuerda que el 06/11/2026 se empieza de forma oficial con el desarrollo del sistema.

### 🤝 Acuerdos y Decisiones
* [DEC-10] **Regla de correspondencia unívoca 1:1:1:** Cada Requisito Funcional (RF) da lugar a un único Caso de Uso (CU) formal y a una iteración independiente bajo el ciclo RADIT.
* [DEC-11] **Estructura del equipo en 3 subequipos y 15 rondas paralelas:** Organización de los 7 integrantes en 3 subequipos (2, 2 y 3 personas) avanzando concurrentemente en 15 rondas de desarrollo.
* [DEC-12] **Línea Base de la Arquitectura (Fase de Elaboración):** Selección de 9 Casos de Uso críticos (`CU-COM-01` a `CU-MED-07` en Rondas 1 a 3) para estabilizar la arquitectura ejecutable y mitigar riesgos técnicos clave (persistencia, concurrencia, PACS/DICOM).
* [DEC-13] **Desacoplamiento en Ronda 1 mediante mocks:** Empleo de contratos de interfaz preacordados y objetos simulados (*mocks*) para permitir el desarrollo concurrente de `CU-ADM-01` y `CU-SYS-02` sin esperar a `CU-COM-01`.
* [DEC-14] **Criterio de prioridad numérica (1 a 10) y regla de desempate:** Priorización del backlog clínico y regla determinista donde el subequipo libre selecciona siempre el caso disponible con menor número de prioridad.
* [DEC-15] **Estrategia Git Flow y Semantic Versioning (SemVer 2.0):** Ramas estables (`master`, `develop`), ramas `feature/CUxx-modulo` por caso de uso, ramas `release/` y `hotfix/`, y versionado semántico desde `v0.1.0-alpha` hasta `v1.0.0`.
* [DEC-16] **Enfoque Spec-Driven Development con IA (*Man-in-the-Loop*):** Especificaciones y modelos conceptuales formalizados por ingenieros humanos, delegando en la IA la generación acelerada de esqueletos de código y pruebas unitarias.
* [DEC-17] **Presupuesto formal incluyendo costes de inferencia de tokens:** Incorporación del gasto computacional de modelos de lenguaje (5.000 tokens/h, 2 €/M tokens, totalizando 12 € de IA para un presupuesto global de 14.372 €).
* [DEC-18] **Evaluación de dos escenarios temporales de cronograma:** Definición del Escenario A (40 h/sem · 12 días laborables) para análisis de *time-to-market* y del Escenario B (10 h/sem · 37 días laborables) ajustado al calendario lectivo.
* [DEC-19] **Inicio oficial del desarrollo del sistema:** Se fija el día de hoy, 06/11/2026, como fecha oficial de inicio del desarrollo activo del software, sirviendo como hito de arranque para el calendario de ejecución propuesto y las rondas de trabajo.

### 🚀 Tareas y Plan de Acción

| Tarea / Acción | Responsable | Fecha Límite | Estado |
| :--- | :--- | :--- | :--- |
| Actualizar y ordenar el documento con la planificación | Óscar A. | 13/11 | ⏳ Pendiente |
| Crear el acta y revisar el Pull Request de las nuevas decisiones | Rodrigo J. | 13/11 | ⏳ Pendiente |
| Iniciar las tareas de definición de casos de uso | Todo el equipo | 13/11 | ⏳ Pendiente |
| Revisar el Plan de Gestión de Configuración y explicar en un documento las características de calidad que decidimos incluir en el acta anterior | Todo el equipo | 13/11 | ⏳ Pendiente |

### 📅 Próxima Reunión
* **Fecha propuesta:** Aún por concretar.
* **Objetivos preliminares:** Revisar los primeros casos uso que se acordó definir usando la plantilla disponible para ello.

