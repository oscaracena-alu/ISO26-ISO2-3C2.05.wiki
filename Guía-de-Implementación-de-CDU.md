# Guía Metodológica de Implementación de Casos de Uso (PUD / RADIT)

Resumen del proceso a seguir para abordar las disciplinas RADIT en cada Caso de Uso.

## Contenidos

- [1. Principio Fundamental y Modelo Metodológico](#1-principio-fundamental-y-modelo-metodológico)
- [2. Mapa Global de Artefactos y Rutas en el Repositorio](#2-mapa-global-de-artefactos-y-rutas-en-el-repositorio)
- [3. Flujo Obligatorio de Trazabilidad: De la Decisión al Cierre](#3-flujo-obligatorio-de-trazabilidad-de-la-decisión-al-cierre)
- [4. Paso a Paso por Disciplina (RADIT)](#4-paso-a-paso-por-disciplina-radit)
  - [Fase 1: Disciplina de Requisitos (¿Qué debe hacer el sistema?)](#fase-1-disciplina-de-requisitos-qué-debe-hacer-el-sistema)
  - [Fase 2: Disciplina de Análisis (¿Qué conceptos abstractos colaboran?)](#fase-2-disciplina-de-análisis-qué-conceptos-abstractos-colaboran)
  - [Fase 3: Disciplina de Diseño (¿Cómo se construye técnicamente?)](#fase-3-disciplina-de-diseño-cómo-se-construye-técnicamente)
  - [Fase 4: Disciplina de Implementación (Construcción del código fuente)](#fase-4-disciplina-de-implementación-construcción-del-código-fuente)
  - [Fase 5: Disciplina de Pruebas (Verificación y Calidad)](#fase-5-disciplina-de-pruebas-verificación-y-calidad)
- [5. Lista de Verificación (Checklist) para Aprobar un PR](#5-lista-de-verificación-checklist-para-aprobar-un-pr)
- [Anexo: Conceptos Clave y Glosario Metodológico (PUD / RADIT)](#anexo-conceptos-clave-y-glosario-metodológico-pud--radit)
  - [1. El Flujo de Disciplinas RADIT](#1-el-flujo-de-disciplinas-radit)
  - [2. Patrón BCE (Boundary - Control - Entity) en la Disciplina de Análisis](#2-patrón-bce-boundary---control---entity-en-la-disciplina-de-análisis)
    - [Componentes del patrón](#componentes-del-patrón)
    - [Regla Canónica de Comunicación en Análisis](#regla-canónica-de-comunicación-en-análisis)
  - [3. Arquitectura MVC en Cliente y Servidor (Diseño e Implementación)](#3-arquitectura-mvc-en-cliente-y-servidor-diseño-e-implementación)
    - [Diferenciación clave entre BCE y MVC](#diferenciación-clave-entre-bce-y-mvc)
    - [Distribución de responsabilidades en el proyecto](#distribución-de-responsabilidades-en-el-proyecto)
  - [4. DTO (Data Transfer Object) y Contratos de Interfaz](#4-dto-data-transfer-object-y-contratos-de-interfaz)
  - [5. Definición de Hecho (Definition of Done - DoD)](#5-definición-de-hecho-definition-of-done---dod)
  - [6. Fundamentos y Técnicas de Gestión de Pruebas (Tema 04)](#6-fundamentos-y-técnicas-de-gestión-de-pruebas-tema-04)

---

## 1. Principio Fundamental y Modelo Metodológico

> *«Lo que no está en el repositorio, no existe. No evaluamos que el software funcione, sino que sigáis el plan que vosotros habéis diseñado.»*
> — *arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 11.

El desarrollo se fundamenta en el **Proceso Unificado de Desarrollo (PUD)** (*T.01.02.v.1.15-MetodologiasDesarrollo.pdf*, pp. 43-48). Cada iteración se concibe como un ciclo completo centrado en la regla **1 Requisito Funcional (RF) : 1 Caso de Uso (CU) : 1 Iteración**.

Cada Caso de Uso atraviesa secuencialmente las cinco disciplinas **RADIT**:

1. **R**equisitos (*T.01.02*, p. 44)
2. **A**nálisis (*T.01.02*, p. 45)
3. **D**iseño (*T.01.02*, p. 46)
4. **I**mplementación (*T.01.02*, p. 47)
5. **T**est / Pruebas (*T.01.02*, p. 48)

---

## 2. Mapa Global de Artefactos y Rutas en el Repositorio

El repositorio multimódulo Maven (ISO26-ISO2-3C2.05) debe organizar los entregables en las siguientes rutas (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3). La Wiki está en su repositorios asociado (ISO26-ISO2-3C2.05.wiki):

```
ISO26-ISO2-3C2.05/
├── pom.xml                                  <-- POM padre multimódulo
├── DECISIONS.md                             <-- Registro de Decisiones de Arquitectura (ADR)
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── caso-de-uso.md                   <-- Plantilla formal para issues RADIT
├── docs/
│   ├── diagramas/                           <-- Fuentes PlantUML (.puml) y modelos (.vp / .xml)
├── servidor/                                <-- Módulo Maven: Backend, MVC, APIs y persistencia
├── cliente-desktop/                         <-- Módulo Maven: Frontend escritorio (estaciones clínicas)
└── cliente-web/                             <-- Módulo Maven: Frontend web responsive (navegador, Android e iOS)

ISO26-ISO2-3C2.05.wiki/
├── img/                                     <-- Diagramas exportados (.png)
├── Home.md                                  <-- Inicio / Guía de lectura del proyecto
├── Equipo-y-roles.md                        <-- Miembros, roles y coordinación
├── Actas-de-reuniones.md                    <-- Actas de planificación y seguimiento
├── Requisitos-y-casos-de-uso.md             <-- Tablas RF:CU, fichas y diagramas generales
├── Planificacion.md                         <-- Cronograma, iteraciones, costes y versiones
├── Decisiones.md                            <-- Enlace y síntesis de DECISIONS.md
└── Autoevaluacion-y-experiencia.md          <-- Reflexión individual obligatoria
```

---

## 3. Flujo Obligatorio de Trazabilidad: De la Decisión al Cierre

El trabajo no se inicia directamente en el código; debe respetarse la cadena de trazabilidad (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 8 y 9):

```
[Acta de Reunión (Wiki)]
          │
          ▼
[Issue Padre: CUxx (Plantilla RADIT)]
   ├── Sub-issue #A: Servidor ─────────> Rama: feature/CUxx-servidor ──────────> PR #X «Closes #A»
   ├── Sub-issue #B: Cliente Desktop ──> Rama: feature/CUxx-cliente-desktop ───> PR #Y «Closes #B»
   └── Sub-issue #C: Cliente Web ──────> Rama: feature/CUxx-cliente-web ───────> PR #Z «Closes #C»
          │
          ▼
[Actualización de Wiki (docs/wiki/) y cierre del Issue Padre]
```

1. **Acta de Reunión:** En docs/wiki/Actas-de-reuniones.md se aprueba la asignación del Caso de Uso para la iteración actual.
2. **Issue Padre en GitHub:** Se crea con la plantilla `.github/ISSUE_TEMPLATE/caso-de-uso.md`. Enlaza obligatoriamente al acta de la reunión.
3. **Sub-issues por aplicación:** Se desglosa en tareas técnicas (ej. CUxx-servidor, CUxx-cliente) asignadas a sus respectivos desarrolladores.
4. **Ramas Feature:** Se crean desde develop con el patrón:
   * `feature/CUxx-servidor`
   * `feature/CUxx-cliente-desktop`
   * `feature/CUxx-cliente-web` (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 3 y 9).
5. **Pull Requests (PR):** Se solicita fusión hacia develop. Requiere **al menos 1 aprobación** de otro compañero. **Nadie puede aprobar su propio PR** (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 4 y 6). Incluye en la descripción `Closes #SubIssueID`.
6. **Cierre e Imputación:** El issue padre se cierra cuando concluyen sus sub-issues, actualizando las horas y enlazando los resultados en la Wiki (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 8 y 9).

---

## 4. Paso a Paso por Disciplina (RADIT)

Para cada Caso de Uso (ej. CU-COM-01), el equipo completará ordenadamente las siguientes etapas:

---

### Fase 1: Disciplina de Requisitos (¿Qué debe hacer el sistema?)

*Ref: Metodologías de Desarrollo (T.01.02), p. 44.*

* **Objetivo:** Delimitar el comportamiento observable externamente y definir el contrato funcional con el usuario.
* **Actividades:**
  1. Redactar la ficha textual formal del caso de uso.
  2. Dibujar el diagrama UML de caso de uso (indicando actores primarios, secundarios o sistemas externos).
  3. Diseñar bocetos o prototipos de interfaz de usuario (*wireframes* o *mockups*).
* **Artefactos a generar y ubicación:**
  * **Ficha textual:** En el cuerpo del Issue de GitHub y en la sección correspondiente de docs/wiki/Requisitos-y-casos-de-uso.md.
  * **Diagrama de CU (PlantUML):** Guardar código en docs/diagramas/cu-XX.puml.
  * **Imagen compilada:** Compilar y guardar en docs/wiki/img/cu-XX.png (ej. vía `plantuml -tpng docs/diagramas/cu-XX.puml -o ../wiki/img/`).
  * **Bocetos de UI:** Guardar imágenes en docs/wiki/img/mockup-cu-XX.png e incrustar en el Issue.

---

### Fase 2: Disciplina de Análisis (¿Qué conceptos abstractos colaboran?)

*Ref: Metodologías de Desarrollo (T.01.02), p. 45.*

* **Objetivo:** Estructurar el problema mediante clases conceptuales independientes de la tecnología final, utilizando el patrón **BCE (Boundary - Control - Entity)**.
* **Actividades:**
  1. Identificar las clases de frontera (`<<boundary>>`), de control (`<<control>>`) y entidades del dominio (`<<entity>>`).
  2. Modelar la interacción de análisis (diagrama de secuencia de análisis) para representar la realización del flujo principal.
* **Artefactos a generar y ubicación:**
  * **Código fuente del diagrama de clases/secuencia de análisis:** Guardar en docs/diagramas/analisis-cu-XX.puml.
  * **Diagramas renderizados:** Guardar en docs/wiki/img/analisis-cu-XX.png e incrustar en la sección de Análisis del Issue de GitHub.

---

### Fase 3: Disciplina de Diseño (¿Cómo se construye técnicamente?)

*Ref: Metodologías de Desarrollo (T.01.02), p. 46; diapositivas de arranque (It0), diapositiva 3.*

* **Objetivo:** Refinar las clases de análisis adaptándolas al entorno real de ejecución (arquitectura MVC, APIs, tipos de datos, patrones y base de datos).
* **Actividades:**
  1. **Definir el contrato de interfaz cliente-servidor:** Endpoints REST, verbos HTTP, DTOs de entrada/salida y códigos de estado HTTP (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).
  2. **Diagrama de Clases de Diseño:** Modelar clases concretas con visibilidad (`+`, `-`, `#`), atributos tipados, métodos y estereotipos arquitecturales (`Controller`, `Service`, `Repository`, `Entity`).
  3. **Diagrama de Secuencia de Diseño:** Representar el intercambio exacto de mensajes técnicos entre capas.
  4. **Esquema de persistencia:** Sentencias DDL / scripts SQL o esquemas relacionales.
  5. **Registro de decisiones:** Si se toma una decisión técnica estructural relevante, registrarla en DECISIONS.md (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 5).
* **Artefactos a generar y ubicación:**
  * **Diagramas técnicos:** Guardar en docs/diagramas/diseno-cu-XX.puml e imagen en docs/wiki/img/diseno-cu-XX.png.
  * **Contrato de Interfaces:** Documentar en el campo *## Contratos e interfaces* del Issue.
  * **Scripts de base de datos:** Guardar en servidor/src/main/resources/schema.sql (o ruta equivalente de migraciones).
  * **Registro arquitectural:** Actualizar DECISIONS.md en la raíz del repositorio.

---

### Fase 4: Disciplina de Implementación (Construcción del código fuente)

*Ref: Metodologías de Desarrollo (T.01.02), p. 47; diapositivas de arranque (It0), diapositiva 3.*

* **Objetivo:** Transformar el diseño en código fuente compilable y ejecutable.
* **Actividades:**
  1. Trabajar en ramas separadas por aplicación (`feature/CUxx-servidor`, `feature/CUxx-cliente-web`, `feature/CUxx-cliente-desktop`).
  2. Implementar los controladores, servicios, modelos y vistas correspondientes siguiendo el patrón MVC en cada módulo (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).
  3. Integrar la comunicación con los endpoints diseñados (se permite simular respuestas si el backend aún no está disponible).
* **Artefactos a generar y ubicación:**
  * **Código Servidor:** En `servidor/src/main/java/…` (o recursos web en `servidor/src/main/resources/...`)
  * **Código Cliente desktop:** En `cliente-desktop/src/main/java/...`
  * **Código Cliente Web:** En `cliente-web/src/main/java/...`

---

### Fase 5: Disciplina de Pruebas (Verificación y Calidad)

*Ref: Metodologías de Desarrollo (T.01.02), p. 48; Tema 04: Gestión de Pruebas (T.04.01 a T.04.07); diapositivas de arranque (It0), diapositiva 10.*

* **Objetivo:** Detección rigurosa y destructiva de defectos y fallos antes del paso a producción (no asumir ingenuamente que el software funciona bien). Se persigue la función **MINIMAX**: maximizar la eficacia (número de defectos detectados) minimizando el tiempo y el número de casos de prueba requeridos.
* **Actividades:**
  1. **Diseño de Valores de Prueba (Caja Negra - T.04.04):**
     * **Clases de Equivalencia:** Dividir el dominio de entrada y salida en particiones disjuntas (válidas e inválidas).
     * **Valores Límite:** Seleccionar valores en las fronteras de las clases (variante ligera: límites y adyacentes; variante pesada: incluye el valor inmediatamente inferior dentro de la clase).
     * **Conjetura de Errores (*Error-Guessing*):** Incorporar valores atípicos, nulos, vacíos o extremos donde se intuye comportamiento erróneo.
     * **Salidas y Excepciones:** Diseñar casos para forzar todas las respuestas posibles (éxito, códigos HTTP 400, 401, 403, 404, 500 y eventos asíncronos).
  2. **Estrategia Combinatoria (T.04.05):** Aplicar *Each choice* (cada valor de interés en al menos un test) o *Pairwise* (cobertura de todos los pares) para evitar la explosión combinatoria cartesiana.
  3. **Niveles de Prueba (Modelo en V - T.04.02):**
     * **Pruebas Unitarias (Caja Blanca):** Sobre la unidad de prueba (clases y métodos) con scripts automatizados (JUnit 5 en Java y `node:test` en JS).
     * **Pruebas de Integración:** Validar la interacción entre módulos, capas arquitecturales, persistencia H2 y contratos REST / DTO.
     * **Pruebas de Sistema:** Comprobar el comportamiento con el entorno e ISO 25010 (seguridad RBAC, recuperación, rendimiento).
  4. **Oráculos y Cobertura (T.04.01 y T.04.03):**
     * Todo caso de prueba debe contar con un **oráculo** explícito (`assert*`) que emita el veredicto de "paso" o "fallo".
     * Medir y vigilar el umbral de cobertura (sentencias y decisiones/ramas) mediante JaCoCo y reportes de test.
  5. **Criterios de Aceptación:** Formular los escenarios de validación bajo el patrón BDD (*Given-When-Then*).
* **Artefactos a generar y ubicación:**
  * **Código de pruebas unitarias/integración:** En `[módulo]/src/test/java/...` y `[módulo]/src/test/js/...`
  * **Informes de cobertura y ejecución:** Generados por Maven en `[módulo]/target/site/jacoco/` y `target/surefire-reports/`.

---

## 5. Lista de Verificación (Checklist) para Aprobar un PR

Antes de solicitar la aprobación de un Pull Request a develop, el desarrollador debe verificar:

- [ ] ¿El código pertenece estrictamente a una rama `feature/CUxx-...`?
- [ ] ¿Los diagramas de Requisitos, Análisis y Diseño están en `docs/diagramas/` (.puml) y sus imágenes en `docs/wiki/img/`?
- [ ] ¿Los contratos de interfaz (REST/DTO) coinciden entre el cliente y el servidor?
- [ ] ¿Los tests unitarios/integración cubren clases de equivalencia, valores límite y excepciones esperadas?
- [ ] ¿Cada test cuenta con un oráculo explícito que valide el resultado esperado frente al obtenido?
- [ ] ¿Compila limpiamente con `mvn clean test` sin errores ni fallos en pruebas en ningún módulo?
- [ ] ¿El PR contiene en su descripción la etiqueta de cierre del issue (ej. `Closes #18`)?
- [ ] ¿Se ha solicitado revisión a un compañero de equipo distinto al autor?

---

## Anexo: Conceptos Clave y Glosario Metodológico (PUD / RADIT)

### 1. El Flujo de Disciplinas RADIT

En el Proceso Unificado de Desarrollo (PUD), cada iteración aborda un Caso de Uso atravesando cinco disciplinas encadenadas (*T.01.02.v.1.15-MetodologiasDesarrollo.pdf*, pp. 43-48; *arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 4):

* **R — Requisitos:** Disciplina orientada a capturar y delimitar qué debe hacer el sistema desde la perspectiva externa de los actores (*T.01.02*, p. 44). Genera la especificación textual del Caso de Uso, el diagrama de casos de uso y los prototipos de interfaz (*mockups*).
* **A — Análisis:** Disciplina que traslada los requisitos a una estructura conceptual interna e independiente de la tecnología, identificando los objetos del dominio y modelando las colaboraciones preliminares (*T.01.02*, p. 45).
* **D — Diseño:** Disciplina que refina el modelo de análisis adaptándolo a la plataforma tecnológica real (lenguaje, frameworks, bases de datos y middleware) (*T.01.02*, p. 46). Define firmas concretas de métodos, esquemas de persistencia y contratos de interfaz.
* **I — Implementación:** Disciplina encargada de codificar los componentes de software en módulos ejecutables, organizar el código fuente y compilar la solución (*T.01.02*, p. 47).
* **T — Test / Pruebas:** Disciplina orientada a verificar la corrección del software mediante pruebas unitarias y de integración, garantizando que satisface los requisitos y no genera regresiones (*T.01.02*, p. 48).

---

### 2. Patrón BCE (Boundary - Control - Entity) en la Disciplina de Análisis

Durante la fase de Análisis se emplea el patrón propuesto por Ivar Jacobson para modelar la realización de los casos de uso sin condicionar la solución a decisiones tecnológicas (*T.01.02.v.1.15-MetodologiasDesarrollo.pdf*, p. 45):

#### Componentes del patrón

1. **Interfaz / Frontera (`<<boundary>>`):**
   * **Propósito:** Media entre el entorno exterior (actores humanos o sistemas externos) y el interior del sistema.
   * **Ejemplos en el proyecto:** `FormularioLogin`, `PanelCitas`, `AdaptadorHIS`, `AdaptadorPACS`.
2. **Control (`<<control>>`):**
   * **Propósito:** Encapsula el comportamiento dinámico, la secuencia de pasos y las reglas de negocio específicas del caso de uso. Coordina la interacción entre las fronteras y las entidades.
   * **Ejemplos en el proyecto:** `GestorAutenticacion`, `GestorCitas`, `ControladorPrescripciones`.
3. **Entidad (`<<entity>>`):**
   * **Propósito:** Representa la información persistente y los conceptos fundamentales del negocio. Almacena el estado y lógica básica de acceso a datos de dominio.
   * **Ejemplos en el proyecto:** `Usuario`, `Paciente`, `Cita`, `EstudioDICOM`, `Informe`.

#### Regla Canónica de Comunicación en Análisis

* Los actores solo interactúan con clases `<<boundary>>`.
* Las clases `<<boundary>>` delegan el flujo en clases `<<control>>`.
* Las clases `<<boundary>>` **nunca** modifican ni gestionan directamente el ciclo de vida de una `<<entity>>`; siempre intermedian a través de un `<<control>>`.

---

### 3. Arquitectura MVC en Cliente y Servidor (Diseño e Implementación)

En el arranque del proyecto se establece que cada aplicación del repositorio multimódulo Maven (`servidor/`, `cliente-desktop/`, `cliente-web/`) debe estructurarse siguiendo el patrón **MVC (Modelo - Vista - Controlador)** de forma independiente (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3):

```
ISO26-ISO2-Grupo/
├── servidor/         <-- MVC Backend (API REST + Servicios + Repositorios/Entidades)
├── cliente-desktop/  <-- MVC Frontend Escritorio (puestos clínicos fijos)
└── cliente-web/      <-- MVC Frontend Web (responsive para navegadores, Android e iOS)
```

#### Diferenciación clave entre BCE y MVC

* **BCE pertenece a la fase de Análisis:** Es conceptual, abstracto y no distingue entre cliente, servidor ni protocolos de red (*T.01.02*, p. 45).
* **MVC pertenece a Diseño e Implementación:** Es físico, tecnológico y se aplica por separado en cada ejecutable (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).

#### Distribución de responsabilidades en el proyecto

* **En el Módulo Servidor (`servidor/`):**
  * **Controlador (`Controller`):** Clases REST (endpoints) que reciben peticiones HTTP, validan la entrada y despachan a la lógica de negocio.
  * **Modelo (`Model`):** Lógica de negocio (servicios `@Service`), entidades de persistencia ORM (`@Entity`) y repositorios de datos (`@Repository`).
  * **Vista (`View`):** La representación de salida en formato JSON que devuelve la API REST hacia los clientes.
* **En los Módulos Frontend (`cliente-desktop/` y `cliente-web/`):**
  * **Vista (`View`):** Interfaces gráficas (UI desktop) o vistas web (HTML/CSS responsive) con las que interactúa el usuario final.
  * **Controlador (`Controller`):** Captura eventos de usuario en pantalla y gestiona las llamadas HTTP asíncronas hacia el servidor.
  * **Modelo (`Model`):** Clases cliente que mantienen el estado de los datos en memoria local o gestionan la sesión activa.

---

### 4. DTO (Data Transfer Object) y Contratos de Interfaz

*Ref: arranque-proyecto-It0-ISO2v.1.0.pdf, diapositiva 3.*

* **Definición:** Un **DTO** es un objeto simple que transporta datos entre procesos (entre el cliente y el servidor) sin contener lógica de negocio.
* **Propósito en el proyecto:**
  * **Desacoplamiento y seguridad:** Evita exponer directamente las entidades de base de datos (`@Entity`) al exterior o recibir datos no deseados.
  * **Definición del Contrato:** Los DTOs materializan la sección `## Contratos e interfaces` de la plantilla obligatoria de issue de GitHub (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 4).
  * **Simulación:** Permiten independizar el avance de los equipos de cliente y servidor, ya que la comunicación real puede simularse (*mocking*) siempre que se respete el DTO acordado (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).
* **Tipología estándar:**
  * **`RequestDTO`:** Datos que el cliente envía al servidor (ej. `LoginRequestDTO` con `username` y `password`).
  * **`ResponseDTO`:** Datos que el servidor retorna al cliente (ej. `AuthResponseDTO` con `token`, `rol` y `expiration`).

---

### 5. Definición de Hecho (Definition of Done - DoD)

*Ref: arranque-proyecto-It0-ISO2v.1.0.pdf, diapositivas 3, 4, 6 y 10.*

La **Definition of Done (DoD)** es el conjunto de criterios formales que debe cumplir un Caso de Uso para que su issue padre y sus correspondientes sub-issues puedan darse por finalizados y cerrados en el tablero del proyecto:

1. **Documentación y Modelado:**
   * Ficha del Caso de Uso redactada e incorporada en la Wiki (`docs/wiki/Requisitos-y-casos-de-uso.md`).
   * Diagramas UML de Requisitos, Análisis (BCE) y Diseño guardados en código fuente en `docs/diagramas/` (.puml) y renderizados en `docs/wiki/img/` (.png).
2. **Diseño de Interfaz Acordado:**
   * Contratos REST y DTOs especificados en el issue padre antes o durante el desarrollo.
3. **Flujo de Ramas y Git Flow:**
   * Trabajo realizado en ramas específicas por módulo: `feature/CUxx-servidor`, `feature/CUxx-cliente-desktop`, `feature/CUxx-cliente-web` (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).
   * Ningún commit directo en `develop` ni en `main`.
4. **Revisión por Pares (Pull Requests):**
   * Pull Request fusionado a `develop` requiriendo **al menos 1 aprobación** de un compañero (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 3 y 4).
   * **Prohibida la auto-aprobación:** *«Nadie puede aprobar su propio pull request»* (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositivas 4 y 6).
   * Descripción del PR vinculada al cierre de tareas (ej. `Closes #SubIssueID`).
5. **Calidad y Verificación:**
   * Batería de pruebas unitarias implementada en `src/test/java/`.
   * Ejecución limpia de `mvn clean test` sin fallos (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 10).
6. **Trazabilidad y Cierre:**
   * Horas reales dedicadas imputadas en el issue padre.
   * El issue padre se cierra únicamente cuando se han cerrado todos sus sub-issues asociados (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 9).

---

### 6. Fundamentos y Técnicas de Gestión de Pruebas (Tema 04)

*Ref: Material docente ISO2 - Tema 04: Gestión de Pruebas (v1.15).*

#### A. Cadena Causal: Error, Defecto y Fallo
* **Error:** Equivocación cometida por una persona (el desarrollador al programar o diseñar).
* **Defecto o Falta (*Fault*):** Manifestación del error en un artefacto de software (código fuente, modelo, script) identificable durante la inspección o el testing.
* **Fallo (*Failure*):** Desvío del comportamiento observable del sistema respecto a los requisitos esperados durante su ejecución (detectado por el usuario o las pruebas).

#### B. Principio MINIMAX y Naturaleza Destructiva
Las pruebas exhaustivas (probar todas las combinaciones y estados) son matemáticamente inviables. El objetivo del testing debe ser **destructivo: encontrar defectos antes del paso a producción**. Se aplica el principio **MINIMAX**:
* **Máxima eficacia:** Encontrar el mayor número de defectos posible.
* **Mínimo esfuerzo:** Diseñar el menor conjunto de casos de prueba que represente la mayor variedad de escenarios.

#### C. Estructura de un Caso de Prueba y Oráculo
Todo caso de prueba formal se compone de:
1. **Identificador único y Requisito asociado.**
2. **Precondiciones de ejecución** (estado inicial, datos en base de datos o mocks).
3. **Valores de entrada** (parámetros explícitos e implícitos como `this`).
4. **Acciones o pasos a ejecutar.**
5. **Resultado esperado / Oráculo:** Mecanismo (humano o automatizado con aserciones) que compara la salida real con la esperada y emite un veredicto de *"Paso"* o *"Fallo"*.
6. **Postcondiciones de ejecución** (estado resultante en persistencia o memoria).

#### D. Niveles de Prueba (Modelo en V)
* **Pruebas Unitarias (Caja Blanca):** Validan la unidad mínima (método o clase) analizando la estructura interna del código.
* **Pruebas de Integración (Caja Negra / Blanca):** Comprueban que las unidades cooperan correctamente a través de interfaces, DTOs y adaptadores arquitecturales.
* **Pruebas de Sistema (Caja Negra):** Comprueban el sistema completo integrado en su entorno operativo, validando requisitos de calidad ISO/IEC 25010 (Seguridad, Recuperación, Rendimiento y Resistencia/Estrés).
* **Pruebas de Aceptación (Caja Negra):** Validan los criterios de negocio definidos por o para el cliente al cierre del incremento.

#### E. Técnicas de Selección de Valores de Prueba (Caja Negra)
1. **Particiones o Clases de Equivalencia:** División del dominio de entrada de cada parámetro en subconjuntos disjuntos. Se asume que el sistema se comportará de forma homogénea para cualquier valor de la misma clase (ej. saldos $\le 0$, saldos entre $1$ y $300$, saldos $> 300$).
2. **Análisis de Valores Límite (*Boundary Value Analysis*):**
   * **Variante ligera:** Se seleccionan el valor límite exacto y los valores inmediatamente adyacentes de las clases vecinas (ej. para límite en 300: 299, 300 y 301).
   * **Variante pesada:** Añade además el valor inmediatamente interior al límite dentro de la misma clase.
3. **Conjetura de Errores (*Error-Guessing*):** Selección basada en la intuición y experiencia sobre fallos comunes (cadenas vacías, cadenas de longitud excesiva $> 255$, caracteres especiales, referencias nulas, duplicados).
4. **Conjunto de Salidas y Eventos Asíncronos:** Las técnicas deben aplicarse tanto a las entradas como a las salidas, diseñando casos que fuercen cada posible resultado esperado (incluidas excepciones como `ImporteNegativoException`, `SQLException` o códigos HTTP 400/401/403/404/500).

#### F. Estrategias de Combinación de Parámetros
* **Cada elección (*Each choice / Each use*):** Cada valor interesante de cada parámetro se utiliza al menos en un caso de prueba.
* **Todos los pares (*Pairwise*):** Garantiza que todas las combinaciones de pares de valores entre cualquier pareja de parámetros son visitadas al menos una vez (evitando el producto cartesiano masivo de *n-wise*).

#### G. Criterios de Cobertura de Código Fuente (Caja Blanca)
Jerarquía de rigurosidad en la cobertura estructural:
1. **Cobertura de Sentencias:** Porcentaje de líneas o instrucciones ejecutadas (mínimo exigido en CI).
2. **Cobertura de Decisiones / Ramas:** Cada bifurcación (`if`, `switch`, `while`) se evalúa a `true` y a `false` al menos una vez.
3. **Cobertura de Condiciones:** Cada condición booleana atómica dentro de una decisión se evalúa a `true` y a `false`.
4. **Cobertura de Condiciones/Decisiones (DCC):** Satisface condiciones y decisiones simultáneamente.
5. **Cobertura Modificada de Condiciones/Decisiones (MC/DC):** Cada condición demuestra afectar de forma independiente al resultado de la decisión (empleada en software crítico).

#### H. Metodologías Basadas en Pruebas
* **TDD (*Test-Driven Development*):** Ciclo iterativo continuo:
  1. *Rojo:* Escribir un test unitario automatizado que falla.
  2. *Verde:* Escribir el código mínimo para que el test pase.
  3. *Refactor:* Limpiar el código y eliminar redundancia sin romper los tests.
* **BDD (*Behaviour-Driven Development*) y ABDD:** Especificación del comportamiento a nivel de usuario/negocio mediante el patrón legible **Given - When - Then**:
  * **Given (Dado):** Contexto y precondición inicial.
  * **When (Cuando):** Evento o acción realizada.
  * **Then (Entonces):** Resultado esperado u oráculo verificable.
