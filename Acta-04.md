# Acta de Reunión - 04

### 📅 Información General
* **Fecha:** 06/11/2026
* **Hora:** [00:00] - [00:00]
* **Lugar / Medio:** [Presencial / Teams / Discord / Meet]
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

* *Ausentes:* [Nombre de quien no pudo asistir, si asistimos todos, borra esta línea]

### 🎯 Objetivos de la Sesión
1. [Objetivo principal 1]
2. [Objetivo principal 2]

### 💬 Temas Tratados y Discusión
* **Punto 1: [Título del tema]**
  * [Resumen breve de lo discutido, opiniones clave o contexto relevante].
* **Punto 2: [Título del tema]**
  * [Resumen breve...].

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
| [Descripción de la tarea] | [Nombre] | [DD/MM] | ⏳ Pendiente |
| [Descripción de la tarea] | [Nombre] | [DD/MM] | ✅ Completado |

### 📅 Próxima Reunión
* **Fecha propuesta:** [DD/MM/AAAA] a las [00:00]
* **Objetivos preliminares:** [Temas que se quedaron pendientes]

