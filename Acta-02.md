# Acta de Reunión - 02 - Planificación y Estimación de la Fase de Elaboración

### 📅 Información General
* **Fecha:** 23/10/2026
* **Hora:** 10:00 - 11:00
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
1. Planificar el desarrollo del sistema siguiendo la metodología del Proceso Unificado de Desarrollo (PUD).
2. Delimitar los Casos de Uso (CU) iniciales para la Línea Base de la Arquitectura (Fase de Elaboración) y realizar su estimación de esfuerzo.

### 💬 Temas Tratados y Discusión
* **Punto 1: Guía de metodología PUD por Caso de Uso**
  * Se presentó un documento desarrollado por uno de los miembros del equipo con las pautas paso a paso para abordar los CU a lo largo de las distintas disciplinas del PUD. Se acuerda pasarlo a la wiki del proyecto.
* **Punto 2: Decisiones técnicas y alcance del sistema**
  * Se discutió la viabilidad de desarrollar aplicaciones móviles nativas y autenticación. Para acotar riesgos y adaptarse al tiempo del curso, se opta por un cliente ligero en Java Swing y un servidor REST en Java, además de autenticación local.
* **Punto 3: Delimitación de la Línea Base de la Arquitectura**
  * Se identificaron los 6 Cassos de Uso críticos requeridos para la Fase de Elaboración, que son: Autenticación, Alta de paciente, Gestionar Roles y Permisos, Solicitar prueba diagnóstica, Asignar cita y Consultar informes e imágenes.
* **Punto 4: Estimación horaria y planificación inicial**
  * Se estimaron las horas de trabajo necesarias por disciplina (Requisitos, Análisis, Diseño, Implementación y Pruebas) para estos 6 CUs, registrando un total inicial para la fase.

### 🤝 Acuerdos y Decisiones
* [DEC-04] **Definición de arquitectura base:** Se acuerda emplear un Servidor Web/API REST en Java con base de datos centralizada y un Cliente de escritorio en Java Swing.
* [DEC-05] **Mantenimiento de autenticación local:** Se opta por la validación de usuario y contraseña sobre base de datos.
* [DEC-06] **Uso de IA:** Se acuerda utilizar la IA para agilizar la generación de código, focalizando el trabajo del equipo en las decisiones de diseño y el proceso PUD.

### 🚀 Tareas y Plan de Acción

| Tarea / Acción | Responsable | Fecha Límite | Estado |
| :--- | :--- | :--- | :--- |
| Crear y redactar los Issues/Sub-issues del CU-COM-01 "Autenticación e inicio de sesión" | Rodrigo Juanes y Óscar Aceña | 13/11 | ⏳ Pendiente |
| Crear y redactar los Issues/Sub-issues del CU-ADM-01 "Dar de alta a un paciente" | Miguel Ángel León y Gabriel Martín | 13/11 | ⏳ Pendiente |
| Crear y redactar los Issues/Sub-issues del CU-SYS-03 "Gestionar roles y permisos" | Pedro Molero, Rubén León y Javier Prieto | 13/11 | ⏳ Pendiente |

### 📅 Próxima Reunión
* **Fecha propuesta:** Por confirmar
* **Objetivos preliminares:** Revisar el progreso de los *Issues* creados, validar las decisiones tomadas con la profesora y avanzar en la planificación global de los Casos de Uso restantes antes de la entrega del 13/11.