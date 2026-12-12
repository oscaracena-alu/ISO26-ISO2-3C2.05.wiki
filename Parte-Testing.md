# 🧪 Parte Testing (Segundo Ejercicio Teórico y Prácticas)

En esta sección central se coordina y enlaza todo el trabajo correspondiente al **Segundo Ejercicio de Teoría** y a la **Segunda Parte de las Prácticas** de la asignatura **Ingeniería del Software II** (Curso 2026/2027), conforme a las directrices de entrega especificadas en el documento oficial `T2_ESP_2026-27v1.1.pdf`.

---

## 📌 Enunciado y Normativa General

* **Enunciado oficial:** `T2_ESP_2026-27v1.1.pdf` (disponible en la carpeta `documents/` de cada repositorio).
* **Calificación y requisitos clave:**
  * Debe existir una resolución y un repositorio independiente por cada problema propuesto.
  * Los tres repositorios y sus respectivas wikis deben estar enlazados desde esta sección.
  * La cobertura de código en las pruebas de laboratorio (Paso 3) debe alcanzar al menos el **80%** (medido con JaCoCo y Surefire).

---

## 👥 Matriz de Asignación de Trabajo por Parejas

Siguiendo el flujo colaborativo estipulado (ningún desarrollador prueba su propio código), los roles se rotan entre los tres sub-equipos del grupo (definidos en [[Planificación]] y [[Equipo y roles]]):
* **Sub-equipo 1 (SE1):** Óscar Aceña Herrera (`@oscaracena-alu`) y Rodrigo Juanes Díaz-Carralero (`@Rodrigo-Juanes`).
* **Sub-equipo 2 (SE2):** Gabriel Martín García-Aranda (`@GabrielM67`) y Miguel Ángel León Mata (`@Miguel-Angel-14`).
* **Sub-equipo 3 (SE3):** Pedro Molero Arenas (`@pedro-molero`), Rubén León Castellanos (`@Ruben179`) y Javier Prieto Jaime (`@JaviP19`).

| Problema | Paso 1: Implementación Programa (Maven, rama `develop`) | Paso 2: Diseño de Casos de Prueba (Memoria Teórica LaTeX/PDF) | Paso 3: Prácticas Laboratorio (JUnit, rama `hotfix`, JaCoCo $\ge 80\%$) |
| :--- | :--- | :--- | :--- |
| **Problema 1: Tarificación de Aparcamiento** | ✅ **Sub-equipo 1**<br>Óscar Aceña y Rodrigo Juanes | ✅ **Sub-equipo 2**<br>Gabriel Martín y Miguel Ángel León | ✅ **Sub-equipo 3**<br>Pedro Molero, Rubén León y Javier Prieto |
| **Problema 2: Tipología de Becas Universitarias** | ✅ **Sub-equipo 2**<br>Gabriel Martín y Miguel Ángel León | ✅ **Sub-equipo 3**<br>Pedro Molero, Rubén León y Javier Prieto | ✅ **Sub-equipo 1**<br>Óscar Aceña y Rodrigo Juanes |
| **Problema 3: Ciclo de Riego en Invernaderos** | ✅ **Sub-equipo 3**<br>Pedro Molero, Rubén León y Javier Prieto | ✅ **Sub-equipo 1**<br>Óscar Aceña y Rodrigo Juanes | ✅ **Sub-equipo 2**<br>Gabriel Martín y Miguel Ángel León |

> **Leyenda de estado:** ✅ Completado | 🟡 En progreso | ⏳ Pendiente

---

## 📂 Repositorios, Wikis y Documentos de Entrega

A continuación se detallan los enlaces a cada uno de los tres proyectos:

### 🚗 Problema 1: Cálculo del Coste de Estancia en Aparcamiento
* **Repositorio de código:** [ISO2-2026-GrupoC2.05-Testing-P1](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1)
* **Wiki del proyecto:** [Wiki de Testing-P1](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1/wiki)
* **Memoria técnica (PDF):** `ISO2-2026-GrupoC2.05-Testing-P1.pdf` ([Ver en repositorio](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1/blob/main/documents/ISO2-2026-GrupoC2.05-Testing-P1.pdf))
* **Estado:** Pasos 1, 2 y 3 completados (15 tests JUnit 5, 98,2 % instrucciones y 100 % ramas en JaCoCo, memoria PDF actualizada).

---

### 🎓 Problema 2: Tipología de Becas Universitarias
* **Repositorio de código:** [ISO2-2026-GrupoC2.05-Testing-P2](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2)
* **Wiki del proyecto:** [Wiki de Testing-P2](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2/wiki)
* **Memoria técnica (PDF):** `ISO2-2026-GrupoC2.05-Testing-P2.pdf` ([Ver en repositorio](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2/blob/main/documents/ISO2-2026-GrupoC2.05-Testing-P2.pdf))
* **Estado:** Pasos 1, 2 y 3 completados (223 tests JUnit 5, 100% cobertura JaCoCo en `domain` y `exceptions`, v1.0.0 en `main`).

---

### 🌿 Problema 3: Recomendaciones de Riego en Invernaderos
* **Repositorio de código:** [ISO2-2026-GrupoC2.05-Testing-P3](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3)
* **Wiki del proyecto:** [Wiki de Testing-P3](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3/wiki)
* **Memoria técnica (PDF):** `ISO2-2026-GrupoC2.05-Testing-P3.pdf` ([Ver en repositorio](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P3/blob/main/documents/ISO2-2026-GrupoC2.05-Testing-P3.pdf))
* **Estado:** Pasos 1, 2 y 3 completados (357 tests JUnit 5, 100% cobertura JaCoCo en `domain` y `exceptions`, memoria PDF actualizada).

---

## 🛠️ Flujo de Entrega Final

1. **Subida a Moodle:** El coordinador del grupo subirá un **único fichero PDF** unificado con la memoria de resolución de los tres ejercicios como tres apartados (Problema 1, Problema 2 y Problema 3), incluyendo el reparto de tareas con usuarios de GitHub, los enlaces a los repositorios/wikis y el detalle del uso de IA.
2. **Sincronización en GitHub:** Cada repositorio contendrá su código fuente y pruebas integradas en `develop` y `main`, publicados en abierto con acceso al profesor de prácticas y reflejando los informes de testing en sus respectivas wikis.
