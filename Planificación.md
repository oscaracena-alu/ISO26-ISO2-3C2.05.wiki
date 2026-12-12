# 📅 Planificación del Proyecto (PUD / RADIT)

En esta página se define la planificación operativa, temporal y económica del proyecto siguiendo la metodología del **Proceso Unificado de Desarrollo (PUD)** y el ciclo disciplinar **RADIT** (*Requisitos, Análisis, Diseño, Implementación, Pruebas*), asistido por inteligencia artificial (**AI4SE**).

---

## ⚙️ 1. Marco Metodológico y Suposiciones Base

La planificación se fundamenta en las decisiones arquitecturales y metodológicas registradas en el proyecto (véase [[Decisiones]]):

1. **Regla de Mapeo Unívoco ($1:1:1$):**
   $$1 \text{ Requisito Funcional (RF)} \iff 1 \text{ Caso de Uso (CU)} \iff 1 \text{ Iteración}$$
   Cada requisito funcional genera un único caso de uso que se aborda en una iteración independiente. El catálogo completo de los **45 Casos de Uso** y su trazabilidad con los requisitos puede consultarse en [[Requisitos y casos de uso]].
2. **Estructura del Equipo y Capacidad Operativa:**
   Equipo de **7 integrantes** organizado en **3 sub-equipos** de desarrollo concurrente (véase el detalle organizativo en [[Equipo y roles]]):
   * **Sub-equipo 1 (2 personas):** Óscar Aceña Herrera y Rodrigo Juanes Díaz-Carralero.
   * **Sub-equipo 2 (2 personas):** Gabriel Martín García-Aranda y Miguel Ángel León Mata.
   * **Sub-equipo 3 (3 personas):** Pedro Molero Arenas, Rubén León Castellanos y Javier Prieto Jaime.
   * **Tarifa laboral empleada:** **25,00 €/hora**.
3. **Fases Canónicas del PUD:**
   * **Fase de Inicio (Iteración 0):** Delimitación del alcance, captura de requisitos, arquitectura inicial, estructura multimódulo Maven y wiki (aprobada en [[Acta 01]], coste fijo pactado de **1.000,00 €**).
   * **Fase de Elaboración (Iteraciones 01 a 09 · Rondas 1 a 3):** Construcción de la **Línea Base de la Arquitectura**, mitigando riesgos técnicos y de integración mediante incrementos ejecutables (acordada en [[Acta 02]] y validada en [[Acta 04]]).
   * **Fase de Construcción (Iteraciones 10 a 45 · Rondas 4 a 15):** Desarrollo incremental del resto de la funcionalidad clínica, portales de usuario, agendas hospitalarias y telemetría.
   * **Fase de Transición (Iteración N):** Pruebas de aceptación, empaquetado final, manuales y despliegue del sistema (coste fijo pactado de **2.000,00 €**).
4. **Ciclo Disciplinar RADIT y Enfoque *Spec-Driven Development*:**
   Cada iteración recorre formalmente las cinco disciplinas de ingeniería (Requisitos, Análisis, Diseño, Implementación y Pruebas), conforme a las pautas y patrones definidos en la [[Guía de Implementación de CDU]]. Bajo el principio *Man-in-the-Loop*, los miembros del equipo mantienen el control absoluto de las especificaciones y modelos conceptuales, empleando la IA exclusivamente como acelerador operativo.

---

## 🏛️ 2. Línea Base de la Arquitectura (Fase de Elaboración)

Durante la Fase de Elaboración se ejecuta una **rebanada vertical (*vertical slice*)** de extremo a extremo cubriendo los **9 casos de uso críticos** del sistema (véase la justificación de dominio en [[Requisitos y casos de uso#casos-de-uso---línea-base-de-la-arquitectura-fase-de-elaboración]]):

| Iteración | ID CU&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Caso de Uso | Componente / Riesgo Crítico Mitigado | Justificación Arquitectónica |
| :---: | :---: | :--- | :--- | :--- |
| **It 01** | [[CU-COM-01]] | Iniciar sesión | Seguridad transversal | Valida la autenticación local segura, generación de tokens JWT y control de acceso (RBAC). |
| **It 02** | [[CU-ADM-01]] | Dar de alta a paciente | Entidad central *Paciente* | Establece el modelo de persistencia relacional y el adaptador de sincronización con el censo hospitalario. |
| **It 03** | [[CU-SYS-02]] | Gestionar catálogo de pruebas | Datos maestros y modalidades | Resuelve el bloqueo paramétrico: define modalidades (TAC, RM, Rx) y duraciones necesarias para prescribir y citar. |
| **It 04** | [[CU-SYS-03]] | Gestionar roles y permisos | Mecanismo de autorización | Garantiza la seguridad granular en los controladores y endpoints de la API backend. |
| **It 05** | [[CU-ADM-10]] | Buscar y consultar pacientes | Localización e identificación HIS | Punto de entrada asistencial: valida la búsqueda eficiente y concurrente en el censo central. |
| **It 06** | [[CU-MED-01]] | Solicitar/prescribir prueba | Orden médica transaccional | Corazón del negocio clínico: modela la prescripción y el intercambio de mensajería interoperable (HL7/FHIR). |
| **It 07** | [[CU-ADM-04]] | Asignar cita diagnóstica | Entidad *Cita* y concurrencia | Resuelve el algoritmo de reserva transaccional de huecos en agendas y salas evitando colisiones concurrentes. |
| **It 08** | [[CU-MED-05]] | Registrar realización en sala | Telemetría y ciclo de prueba | Valida la realización técnica efectiva y genera el identificador de estudio radiológico requerido por el PACS. |
| **It 09** | [[CU-MED-07]] | Consultar imágenes DICOM | Adaptador PACS / Visor DICOM | **Riesgo tecnológico extremo:** consumo del protocolo DICOM/WADO, transferencia de archivos pesados y renderizado médico. |

Superada la Ronda 3 (Iteración 09), la arquitectura queda plenamente estabilizada y contrastada, permitiendo abordar las **Iteraciones 10 a 45** (Construcción) con un riesgo de rediseño estructural mínimo.

---

## 💰 3. Estimación Económica y Esfuerzos RADIT

### 3.1. Factores de Reducción Disciplinar Asistidos por IA

La delegación de actividades en asistentes de IA se modula según el grado de supervisión humana requerido en cada disciplina:

| Disciplina | % Reducción | Criterio de Supervisión e Ingeniería Humana |
| :--- | :---: | :--- |
| **Requisitos (R)** | **60%** | La IA asiste en la redacción y chequeo de inconsistencias; la validación clínica es 100% humana. |
| **Análisis (A)** | **60%** | La IA sugiere modelos conceptuales; los analistas asignan responsabilidades críticas (patrón BCE). |
| **Diseño (D)** | **70%** | Alta aceleración en diagramas PlantUML y contratos DTO. Los ingenieros supervisan el desacoplamiento MVC. |
| **Implementación (I)** | **75%** | **Máxima delegación:** Generación de esqueletos de clases, DTOs y lógica de negocio a partir de interfaces. |
| **Pruebas (T)** | **80%** | Generación exhaustiva de suites de pruebas unitarias automatizadas (JUnit) bajo *Spec-Driven Development*. |

### 3.2. Consumo de Tokens y Costes Computacionales de Inferencia
* **Tasa de consumo estimada:** 5.000 tokens por hora de desarrollo asistido.
* **Tarifa computacional media:** 2,00 € por millón de tokens (2,00 €/M).
* **Consumo total computado:** **6.144.500 tokens**.
* **Coste operativo de IA:** $\frac{6.144.500}{1.000.000} \times 2{,}00\text{ €} = 12{,}29\text{ €} \approx$ **12,00 €**.

### 3.3. Comparativa Global de Costes y Plazos

| Métrica de Proyecto | Modelo Tradicional (Sin IA) | Modelo Optimizado (Con IA) | Variación (%) |
| :--- | :---: | :---: | :---: |
| **Horas de Desarrollo en CUs** | 1.683,0 h | **471,5 h** | **-72,0%** |
| **Coste Directo CUs (25 €/h)** | 42.075,00 € | **11.788,00 €** | **-72,0%** |
| **Coste Computacional de IA (Tokens)** | 0,00 € | **12,00 €** | — |
| **Fase de Inicio (Iteración 0)** | 1.000,00 € | **1.000,00 €** | 0,0% |
| **Fase de Transición (Iteración N)** | 2.000,00 € | **2.000,00 €** | 0,0% |
| **PRESUPUESTO TOTAL** | **45.075,00 €** | **14.372,00 €** | **-68,1%** |
| **Duración Neta Equivalente** | 212,5 días laborables | **12,0 días laborables** | **-94,4%** |

> 📑 *Las matrices formales de estimación desglosadas caso por caso pueden consultarse en los Anexos B.1 y B.2 del [Documento Formal de Planificación (PDF)](documents/Trabajo-Teoria-1-Planificacion-PUD.pdf).*

---

## 🔄 4. Estrategia de Paralelización y Secuenciación (15 Rondas)

### 4.1. Grafo de Dependencias de Dominio y Reglas de Secuenciación
Los 45 casos de uso se organizan respetando el grafo acíclico dirigido (DAG) de dependencias del negocio clínico. El avance **no se produce por capas horizontales en cascada**, sino a medida que se completan las dependencias directas de cada caso (el árbol jerárquico visual y la matriz de precedencias pueden consultarse en [[Requisitos y casos de uso#matriz-de-dependencias-directas]]).

* **Desacoplamiento en Ronda 1 (Mocks):** Para posibilitar que los sub-equipos 1 ([[CU-ADM-01]]) y 2 ([[CU-SYS-02]]) avancen en paralelo con el sub-equipo 3 ([[CU-COM-01]]), se emplean contratos de interfaz predefinidos y objetos simulados (*mocks* / tokens de prueba acordados en `D-013`). La integración con el middleware real se consolida al cierre de la iteración sobre la rama `develop`.
* **Regla de Desempate por Prioridad:** Ante múltiples tareas desbloqueadas simultáneamente, el sub-equipo libre selecciona siempre aquella con el **menor valor numérico de prioridad** (escala de 1 a 10, acordada en `D-014`).

### 4.2. Matriz Maestra de Asignación por Rondas e Iteraciones

| Ronda | Sub-equipo 1 (2p) | Sub-equipo 2 (2p) | Sub-equipo 3 (3p) | Fase PUD |
| :---: | :--- | :--- | :--- | :---: |
| **R01** | `It 02` · [[CU-ADM-01]] · Alta paciente *(P1)* | `It 03` · [[CU-SYS-02]] · Catálogo pruebas *(P1)* | `It 01` · [[CU-COM-01]] · Iniciar sesión *(P1)* | **Elaboración** |
| **R02** | `It 04` · [[CU-SYS-03]] · Roles y permisos *(P2)* | `It 05` · [[CU-ADM-10]] · Buscar pacientes *(P2)* | `It 06` · [[CU-MED-01]] · Prescribir prueba *(P2)* | **Elaboración** |
| **R03** | `It 07` · [[CU-ADM-04]] · Asignar cita *(P3)* | `It 08` · [[CU-MED-05]] · Registro en sala *(P3)* | `It 09` · [[CU-MED-07]] · Visor DICOM *(P3)* | **Elaboración** |
| **R04** | `It 10` · [[CU-MED-06]] · Redactar informe *(P4)* | `It 11` · [[CU-ADM-05]] · Reprogramar cita *(P4)* | `It 12` · [[CU-PAC-01]] · Consultar citas *(P4)* | Construcción |
| **R05** | `It 14` · [[CU-ADM-06]] · Cancelar cita *(P4)* | `It 13` · [[CU-MED-11]] · Firmar informe *(P4)* | `It 15` · [[CU-PAC-02]] · Gestionar cita *(P4)* | Construcción |
| **R06** | `It 16` · [[CU-PAC-04]] · Historial e informes *(P5)* | `It 17` · [[CU-MED-09]] · Cancelar prescripción *(P5)* | `It 18` · [[CU-MED-03]] · Estado solicitudes *(P5)* | Construcción |
| **R07** | `It 19` · [[CU-SYS-01]] · Parámetros sistema *(P6)* | `It 21` · [[CU-SYS-09]] · Equipos técnicos *(P6)* | `It 20` · [[CU-SYS-08]] · Salas diagnósticas *(P6)* | Construcción |
| **R08** | `It 22` · [[CU-ADM-08]] · Listas de espera *(P6)* | `It 23` · [[CU-ADM-07]] · Agendas facultativo *(P6)* | `It 24` · [[CU-MED-02]] · Seguimientos *(P6)* | Construcción |
| **R09** | `It 26` · [[CU-MED-04]] · Agendas de prueba *(P7)* | `It 27` · [[CU-MED-10]] · Adjuntar informes *(P7)* | `It 25` · [[CU-PAC-07]] · Seguimientos *(P7)* | Construcción |
| **R10** | `It 29` · [[CU-ADM-03]] · Baja de paciente *(P7)* | `It 28` · [[CU-ADM-02]] · Modificar paciente *(P7)* | `It 30` · [[CU-COM-04]] · Canal notificaciones *(P7)* | Construcción |
| **R11** | `It 31` · [[CU-PAC-03]] · Recordatorios *(P8)* | `It 32` · [[CU-MED-12]] · Alertas médicas *(P8)* | `It 33` · [[CU-COM-02]] · Cerrar sesión *(P8)* | Construcción |
| **R12** | `It 34` · [[CU-COM-05]] · Recuperar cuenta *(P8)* | `It 35` · [[CU-SYS-05]] · Auditoría clínica *(P8)* | `It 36` · [[CU-COM-03]] · Perfil personal *(P9)* | Construcción |
| **R13** | `It 37` · [[CU-PAC-06]] · Encuesta satisfacción *(P9)* | `It 39` · [[CU-PAC-05]] · Incidencias *(P9)* | `It 38` · [[CU-COM-06]] · Consentimientos RGPD *(P9)* | Construcción |
| **R14** | `It 42` · [[CU-SYS-04]] · Auditoría general *(P9)* | `It 40` · [[CU-ADM-09]] · Informes actividad *(P9)* | `It 41` · [[CU-MED-08]] · Estadísticas médico *(P9)* | Construcción |
| **R15** | `It 45` · [[CU-SYS-10]] · Salud del sistema *(P10)* | `It 44` · [[CU-SYS-07]] · Estadísticas globales *(P10)* | `It 43` · [[CU-SYS-06]] · Integraciones HIS *(P10)* | Construcción |

---

## ⏱️ 5. Cronograma y Escenarios Temporales

Conforme al acuerdo **`D-019`** (formalizado en el [[Acta 04]]), el **06/11/2026** constituye la fecha oficial de inicio del desarrollo activo:

### 5.1. Escenario A: Jornada Completa (40 horas/semana · 8 h/día por persona)
* **Finalidad:** Modela la ejecución profesional con dedicación exclusiva (*time-to-market* industrial).
* **Rendimiento de equipo:** 56 horas/día conjuntas.
* **Duración total:** **12 días laborables**.
  * **Fase de Inicio (It 0):** 0,7 días (Día 0).
  * **Fase de Elaboración (It 01--09):** 2,6 días (Días 1 a 3) → *Línea Base consolidada*.
  * **Fase de Construcción (It 10--45):** 7,1 días (Días 3 a 10) → *Capacidad operacional completa*.
  * **Fase de Transición (It N):** 1,4 días (Días 10 a 11,4) → *Entrega y cierre*.

<details>
<summary><b>📊 Ver Diagrama de Gantt y Cronograma de Barras - Escenario A (40 h/sem · 12 días)</b></summary>
<br>

![Cronograma Escenario A - Jornada Completa](img/cronograma_40h.png)

</details>

### 5.2. Escenario B: Dedicación Académica (10 horas/semana · 2 h/día por persona)
* **Finalidad:** Modela la dedicación real de los estudiantes compatibilizando la carga lectiva y exámenes del cuatrimestre universitario.
* **Rendimiento de equipo:** 14 horas/día conjuntas.
* **Fase de Inicio (It 0):** Día 0 (0,7 días). Realizada de forma preliminar durante las semanas previas (delimitación del alcance, requisitos, arquitectura Maven y CI acordadas en [[Acta 01]]).
* **Cómputo en el Gantt:** **37 días** (indexados del Día 0 al Día 36). Al iniciarse el calendario activo en el Día 1, supone una duración de **36 días laborables** de desarrollo activo, integración y cierre (~7,2 semanas lectivas):
  * **Fase de Elaboración (It 01--09):** 7,3 días (Días 1 a 8) → *Arranque el 06/11/2026 con la Iteración 1*.
  * **Fase de Construcción (It 10--45):** 27,0 días (Días 8 a 34) → *El desarrollo de todos los casos de uso concluye en el Día 34*.
  * **Fase de Transición (It N):** 1,4 días (Días 35 y 36) → *Pruebas de aceptación, empaquetado Maven y manuales tras el periodo de vacaciones (cerrando el 12 de enero de 2027)*.

<details open>
<summary><b>📊 Ver Diagrama de Gantt y Cronograma de Barras - Escenario B (10 h/sem · 37 días)</b></summary>
<br>

![Cronograma Escenario B - Dedicación Académica](img/cronograma_10h.png)

</details>

> 📊 *Las matrices completas y diagramas vectoriales también están disponibles en los Anexos C.1 y C.2 del [Documento Formal de Planificación (PDF)](documents/Trabajo-Teoria-1-Planificacion-PUD.pdf).*

### 5.3. Agenda Operativa Real y Calendario de Entregas (Escenario B)

Dado que la Fase de Inicio (It 0) se completó con anterioridad, el acuerdo **`D-019`** (formalizado en [[Acta 04]]) sitúa el **06/11/2026 como el Día 1 de la Iteración 1** (Ronda 1 de Elaboración). Los **36 días laborables** de desarrollo activo se proyectan sobre el calendario académico real, descontando fines de semana, el festivo de la **Inmaculada Concepción (8 de diciembre)** y el **receso por vacaciones (del 24 de diciembre al 6 de enero)**:

| Semana | Fechas Reales | Días Lab. | Rondas / Actividad Operativa | Hito SemVer / Release |
| :---: | :---: | :---: | :--- | :---: |
| **Semana 1** | 06/11 al 13/11 | Días 1 a 6 | **Ronda 01:** Auth JWT, Alta de paciente y Catálogo de pruebas.<br>**Ronda 02 (inicio):** Roles RBAC y Búsqueda en censo HIS. | 🚀 **`v0.1.0-alpha`**<br>*(Mié 11/11 · Cierre R01)* |
| **Semana 2** | 16/11 al 20/11 | Días 7 a 11 | **Ronda 02 (cierre):** Prescripción médica.<br>**Ronda 03:** Cita diagnóstica, Registro en sala y Visor DICOM.<br>**Ronda 04 (inicio):** Redacción informe y Reprogramar cita. | 🏛️ **`v0.3.0-alpha`**<br>*(Mar 17/11 · **Línea Base**)* |
| **Semana 3** | 23/11 al 27/11 | Días 12 a 16 | **Fase de Construcción:**<br>Cierre R04, **Ronda 05** (Firma digital, Anulación cita) y **Ronda 06** (Historial paciente, Cancelación prescripción). | 🚀 **`v0.6.0-beta`**<br>*(Jue 26/11 · Flujo Clínico)* |
| **Semana 4** | 30/11 al 04/12 | Días 17 a 21 | **Rondas 07 y 08:** Parámetros sistema, Salas diagnósticas, Equipos técnicos, Listas de espera y Agendas de facultativo. | — |
| **Semana 5** | 07/12 al 11/12<br>*(Festivo 8)* | Días 22 a 25 | **Rondas 09 y 10:** Documentación clínica, Baja de paciente, Modificaciones censales y Canal notificaciones. | 🚀 **`v0.10.0-beta`**<br>*(Mié 09/12 · Gestión Censal)* |
| **Semana 6** | 14/12 al 18/12 | Días 26 a 30 | **Rondas 11 y 12:** Alertas médicas, Recordatorios de citas, Auditoría clínica y accesos DICOM. | — |
| **Semana 7** | 21/12 al 23/12 | Días 31 a 33 | **Ronda 13:** Encuestas de satisfacción, Incidencias y Gestión de consentimientos RGPD. | *(Cierre de periodo)* |
| *Vacaciones* | *24/12 al 06/01* | — | *Receso por vacaciones y descanso lectivo.* | — |
| **Semana 8** | 07/01 al 08/01/2027 | Días 34 a 35 | **Reanudación:** Rondas 14 y 15 (Salud sistema, integraciones HIS y estadísticas globales). Inicio Transición. | 🎯 **`v0.15.0-rc`**<br>*(Jue 07/01 · Fin CUs)* |
| **Semana 9** | 11/01 al 12/01/2027 | Días 35 a 36 | **Fase de Transición (It N):** Pruebas de aceptación, empaquetado Maven y manuales. | 📦 **`v1.0.0`**<br>*(Mar 12/01 · **Producción**)* |

---

## 🚀 6. Plan de Versiones y Liberaciones (SemVer 2.0 en Git Flow)

El ciclo de entregas continuas e integraciones sobre la rama `develop` se estructura bajo Semantic Versioning 2.0 (acordado en `D-015`), con las siguientes fechas límite de entrega en el Escenario Académico:

| Versión&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Hito / Fase | Fecha (Esc. B) | Alcance Operacional de la Entrega |
| :--- | :--- | :---: | :--- |
| **`v0.1.0-alpha`** | R01 (Elaboración) | **11/11/2026** | Primer incremento: inicio de sesión seguro, alta de pacientes y catálogo de pruebas. |
| **`v0.3.0-alpha`** | R03 (Elaboración) | **17/11/2026** | **Línea Base de la Arquitectura consolidada:** prescripción médica, agendas y visor PACS/DICOM. |
| **`v0.6.0-beta`** | R06 (Construcción) | **26/11/2026** | Flujo asistencial central: redacción y firma digital de dictámenes, consultas de paciente. |
| **`v0.10.0-beta`** | R10 (Construcción) | **09/12/2026** | Listas de espera hospitalarias, salas de exploración y ciclo censal completo. |
| **`v0.15.0-rc`** | R15 (Construcción) | **07/01/2027** | **Release Candidate:** telemetría, seguridad perimetral, auditorías y portal de satisfacción (Día 34). |
| **`v1.0.0`** | ItN (Transición) | **12/01/2027** | **Producto Final de Producción:** sistema integrado, suite de pruebas validada y empaquetado Maven. |

> [!NOTE]
> **Nota sobre la previsión de versiones (referencia histórica vs. entregas reales):** En la tabla anterior se mantuvo la numeración prevista inicialmente asociada al número de ronda (`v0.1.0-alpha` en R01, `v0.3.0-alpha` en R03, `v0.6.0-beta` en R06, `v0.10.0-beta` en R10, `v0.15.0-rc` en R15). En la ejecución real del proyecto, las *releases* del `pom.xml` raíz siguen una secuencia continua (`v0.1.0-alpha` el 03/12/2026 según `D-041` y **`v0.2.0`** el 12/12/2026 para la **Línea Base de la Arquitectura**, en lugar de `v0.3.0-alpha`). El registro oficial de versiones y fechas publicadas puede consultarse en [[Gestión de Configuración]].

---

## 🛠️ 7. Ajustes Operativos y Mitigación de Retrasos (Acuerdo `D-039`)

Con el objetivo de corregir la desviación acumulada respecto al calendario previsto, en la reunión del **23/11/2026** ([[Acta 05]]) se aprobó la decisión **`D-039`** (*Cada miembro trabaja en los tres componentes de un caso de uso*), que introduce un ajuste en la dinámica de ejecución del equipo sin alterar el alcance ni la estructura de fases del proyecto.

### 7.1. Causa del Retraso Detectada
Hasta este punto, cada caso de uso se dividía horizontalmente en sus tres componentes (**servidor**, **cliente web** y **cliente desktop**), asignando cada componente a un integrante distinto dentro del sub-equipo. Debido a diferencias de disponibilidad entre los miembros, cuando una de las partes se demoraba, la *issue* asociada al caso de uso permanecía abierta más tiempo del planificado y bloqueaba el cierre de la iteración y el avance del resto del equipo.

### 7.2. Decisión Adoptada (`D-039`)
Se habilita que **cada miembro del equipo pueda desarrollar de forma íntegra los tres componentes de un mismo caso de uso** (servidor, cliente web y cliente desktop), asumiendo el ciclo completo hasta su cierre.

### 7.3. Impacto en la Planificación
* **Eliminación de dependencias internas en cada caso de uso:** Un caso de uso deja de quedar bloqueado a la espera de la disponibilidad simultánea de varios integrantes para completar sus distintas capas, agilizando el cierre de *issues* e iteraciones.
* **Mayor flexibilidad operativa dentro de los sub-equipos (Sección 4):** Se mantiene la organización en rondas, el grafo de dependencias de dominio y la regla de desempate por prioridad (`D-014`), pero los sub-equipos ganan capacidad para repartir casos de uso completos en paralelo entre sus integrantes cuando existan tareas desbloqueadas.
* **Continuidad del cronograma y las liberaciones (Secciones 3, 5 y 6):** El ajuste no modifica el catálogo de los 45 casos de uso, las horas estimadas ni el presupuesto del proyecto; su finalidad es recuperar la cadencia de desarrollo del **Escenario B** para cumplir con los hitos de entrega restantes (`v0.6.0-beta`, `v0.10.0-beta`, `v0.15.0-rc` y `v1.0.0`).

---

## 📊 8. Seguimiento de Iteraciones

En esta tabla se registra la evolución real de cada iteración frente a la planificación inicial (acuerdo **`D-043`**), sin modificar las fechas previstas originalmente:

* **Inicio:** fecha de arranque efectivo de la iteración (inicio oficial / creación de rama del caso de uso).
* **Fin previsto:** fecha planificada inicialmente en el Escenario B (inmutable).
* **Fin real:** fecha de fusión en `develop` del último Pull Request del caso de uso.
* **Versión del módulo:** versión registrada en el `pom.xml` al finalizar la iteración.
* **Release:** etiqueta publicada en `main` cuando la iteración cierra un hito (en caso contrario, `sin release`).

| Iteración | Casos de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Release |
| :---: | :--- | :---: | :---: | :---: | :--- | :---: |
| **It 01** | [[CU-COM-01]] · Iniciar sesión | 06/11/2026 | 11/11/2026 | 14/11/2026 | `servidor` `1.0.0-SNAPSHOT`<br>`cliente-web` `0.1.0-SNAPSHOT`<br>`cliente-desktop` `0.1.0-SNAPSHOT` | sin release |
| **It 02** | [[CU-ADM-01]] · Dar de alta a paciente | 07/11/2026 | 11/11/2026 | 30/11/2026 | `servidor` `0.5.0-SNAPSHOT`<br>`cliente-web` `0.5.0-SNAPSHOT`<br>`cliente-desktop` `0.4.0-SNAPSHOT` | sin release |
| **It 03** | [[CU-SYS-02]] · Gestionar catálogo de pruebas | 07/11/2026 | 11/11/2026 | 26/11/2026 | `servidor` `0.4.0-SNAPSHOT`<br>`cliente-web` `0.4.0-SNAPSHOT`<br>`cliente-desktop` `0.3.0-SNAPSHOT` | sin release |
| **It 04** | [[CU-SYS-03]] · Gestionar roles y permisos | 07/11/2026 | 16/11/2026 | 19/11/2026 | `servidor` `0.4.0-SNAPSHOT`<br>`cliente-web` `0.2.0-SNAPSHOT`<br>`cliente-desktop` `0.2.0-SNAPSHOT` | sin release |
| **It 05** | [[CU-ADM-10]] · Buscar y consultar pacientes | 23/11/2026 | 16/11/2026 | 30/11/2026 | `servidor` `0.5.0-SNAPSHOT`<br>`cliente-web` `0.5.0-SNAPSHOT`<br>`cliente-desktop` `0.4.0-SNAPSHOT` | release `v0.1.0-alpha` *(03/12/2026)* |
| **It 06** | [[CU-MED-01]] · Solicitar/prescribir prueba | 24/11/2026 | 16/11/2026 | 04/12/2026 | `servidor` `0.6.0-SNAPSHOT`<br>`cliente-web` `0.6.0-SNAPSHOT`<br>`cliente-desktop` `0.5.0-SNAPSHOT` | sin release |
| **It 07** | [[CU-ADM-04]] · Asignar cita diagnóstica | 24/11/2026 | 17/11/2026 | 05/12/2026 | `servidor` `0.7.0-SNAPSHOT`<br>`cliente-web` `0.7.0-SNAPSHOT`<br>`cliente-desktop` `0.6.0-SNAPSHOT` | sin release |
| **It 08** | [[CU-MED-05]] · Registrar realización en sala | 24/11/2026 | 17/11/2026 | 07/12/2026 | `servidor` `0.8.0-SNAPSHOT`<br>`cliente-web` `0.8.0-SNAPSHOT`<br>`cliente-desktop` `0.7.0-SNAPSHOT` | sin release |
| **It 09** | [[CU-MED-07]] · Consultar imágenes DICOM | 24/11/2026 | 17/11/2026 | 08/12/2026 | `servidor` `0.9.0-SNAPSHOT`<br>`cliente-web` `0.9.0-SNAPSHOT`<br>`cliente-desktop` `0.8.0-SNAPSHOT` | release `v0.2.0` *(12/12/2026)* |

> **Nota sobre la progresión de versiones:** Al ejecutarse varias iteraciones en paralelo, el orden real de cierre en `develop` fue `It 01` (14/11) → `It 04` (19/11) → `It 03` (26/11) → `It 02` e `It 05` (30/11) → `It 06` (04/12) → `It 07` (05/12) → `It 08` (07/12) → `It 09` (08/12). Por ello las versiones crecen de forma monótona en orden cronológico de fusión (salvo el reajuste inicial de `servidor` de `1.0.0-SNAPSHOT` a `0.x.0-SNAPSHOT` para seguir SemVer pre-`1.0.0`, documentado en [[Fe de erratas]]).
