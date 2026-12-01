# ⏱️ Informe de Imputación de Horas

Este documento constituye el **cuadro de mando consolidado (*dashboard*)** para el seguimiento y control del esfuerzo temporal dedicado al proyecto, en cumplimiento de los acuerdos adoptados en el [[Acta 03]] y los criterios de la [[Guía de Implementación de CDU]].

---

## 📌 1. Criterio Metodológico de Imputación

Para garantizar la trazabilidad sin sobrecargar la documentación:
1. **Nivel Operativo y Detallado (Issues de GitHub):**
   * En cada **Issue Padre de Caso de Uso** (ej. `#13` para `CU-COM-01`) y en sus sub-issues técnicos (`servidor`, `cliente-web`, `cliente-desktop`) se registran las imputaciones desglosadas por tarea y disciplina RADIT (*Requisitos, Análisis, Diseño, Implementación, Pruebas*).
2. **Nivel Ejecutivo y Agregado (Esta página de la Wiki):**
   * Esta página consolida los totales por Caso de Uso, Ronda e Iteración, contrastando las **Horas Estimadas** en la [[Planificación]] frente a las **Horas Reales Invertidas** y calculando la desviación:
     $$\Delta = \text{Horas Reales} - \text{Horas Estimadas}$$

---

## 📊 2. Resumen Global del Proyecto

| Métrica | Valor Estimado (Planificación) | Valor Real Acumulado | Desviación Global ($\Delta$) | Estado |
| :--- | :---: | :---: | :---: | :---: |
| **Fase de Inicio (It 0)** | 5,7 h (1.000 €) | 5,7 h | 0,0 h (0%) | ✅ Cerrada |
| **Fase de Elaboración (It 01 - 09)** | 83,1 h | 16,80 h | — | ⏳ En curso (Rondas 1 y 2) |
| **Fase de Construcción (It 10 - 45)** | 371,3 h | 0,0 h | — | ⏳ Pendiente |
| **Fase de Transición (It N)** | 11,4 h (2.000 €) | 0,0 h | — | ⏳ Pendiente |
| **TOTAL PROYECTO** | **471,5 h** | **22,50 h** | — | **En progreso** |

---

## 🏛️ 3. Fase de Elaboración: Línea Base de la Arquitectura (Rondas 1 a 3)

### Ronda 1: Inicio de Sesión, Censo y Modalidades (Hito `v0.1.0-alpha`)

| Iteración / CU | Caso de Uso | Sub-equipo / Responsables | Horas Estimadas | Horas Reales | Desviación ($\Delta$) | Issue | Estado |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`It 01` · [[CU-COM-01]]** | Autenticación e inicio de sesión | Sub-equipo 1 *(Óscar A. y Rodrigo J.)* | 19,5 h | **4,83 h** | -14,67 h | #13 | ✅ Cerrado |
| **`It 02` · [[CU-ADM-01]]** | Dar de alta a un paciente | Sub-equipo 3 *(Pedro M., Rubén L. y Javier P.)* | 6,7 h | — | — | — | ⏳ En curso |
| **`It 03` · [[CU-SYS-02]]** | Gestionar catálogo de pruebas | Sub-equipo 2 *(Gabriel M. y Miguel Ángel L.)* | 8,6 h | **15 h** | 6,4 h | #31 | ✅ Cerrado |
| **Subtotal Ronda 1** | | | **34,8 h** | **19,83 h** | — | | |

---

### Ronda 2: Roles RBAC, Búsqueda y Prescripción Médica

| Iteración / CU | Caso de Uso | Sub-equipo / Responsables | Horas Estimadas | Horas Reales | Desviación ($\Delta$) | Issue | Estado |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`It 04` · [[CU-SYS-03]]** | Gestionar roles y permisos | Sub-equipo 1 *(Óscar A. y Rodrigo J.)* | 8,6 h | **7,27 h** | -1,33 h | #21 | ✅ Cerrado |
| **`It 05` · [[CU-ADM-10]]** | Buscar y consultar pacientes | *(Óscar A.)* *(D-039)* | 6,7 h | **4,70 h** | En progreso | #50 | ⏳ En curso |
| **`It 06` · [[CU-MED-01]]** | Solicitar/prescribir prueba | Sub-equipo 3 *(Pedro M., Rubén L. y Javier P.)* | 9,4 h | — | — | — | ⏳ Pendiente |
| **Subtotal Ronda 2** | | | **24,7 h** | **11,97 h** | — | | |

---

### Ronda 3: Citas, Ejecución en Sala y Visor DICOM (Hito `v0.3.0-alpha`)

| Iteración / CU | Caso de Uso | Sub-equipo / Responsables | Horas Estimadas | Horas Reales | Desviación ($\Delta$) | Issue | Estado |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **`It 07` · [[CU-ADM-04]]** | Asignar cita diagnóstica | Miguel Ángel L. (D-039) | 5,9 h | **1,1 h** | En progreso | #51 | ⏳ En curso |
| **`It 08` · [[CU-MED-05]]** | Registrar realización en sala | Sub-equipo 2 *(Gabriel M. y Miguel Ángel L.)* | 8,6 h | — | — | — | ⏳ Pendiente |
| **`It 09` · [[CU-MED-07]]** | Consultar imágenes DICOM | Sub-equipo 3 *(Pedro M., Rubén L. y Javier P.)* | 9,1 h | — | — | — | ⏳ Pendiente |
| **Subtotal Ronda 3** | | | **23,6 h** | **1,1 h** | — | | |

---

## 👥 4. Distribución y Control de Esfuerzo Individual

Seguimiento de la dedicación acumulada por integrante en horas de desarrollo efectivo:

| Integrante | Sub-equipo | Horas Acumuladas | Actividad Reciente |
| :--- | :---: | :---: | :--- |
| **Óscar Aceña Herrera** | Sub-equipo 1 | **16,30 h** | Requisitos, análisis, diseño, servidor, cliente-web y cliente-desktop [[CU-ADM-10]]; desarrollo completo [[CU-SYS-03]] |
| **Rodrigo Juanes Díaz-Carralero** | Sub-equipo 1 | **0,50 h** | Redacción de especificación de requisitos [[CU-COM-01]] |
| **Gabriel Martín García-Aranda** | Sub-equipo 2 | — | Fase de inicio / Gestión |
| **Miguel Ángel León Mata** | Sub-equipo 2 | — | Fase de inicio / Gestión |
| **Pedro Molero Arenas** | Sub-equipo 3 | — | Gestión de Configuración |
| **Javier Prieto Jaime** | Sub-equipo 3 | — | Gestión de Configuración |
| **Rubén León Castellanos** | Sub-equipo 3 | — | Fase de inicio / Gestión |
