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
├── cliente-web/                             <-- Módulo Maven: Frontend web (HTML5/CSS3/JS)
└── cliente-movil/                           <-- Módulo Maven: Frontend móvil (MVC)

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
   ├── Sub-issue #B: Cliente Web ──────> Rama: feature/CUxx-cliente-web ───────> PR #Y «Closes #B»
   └── Sub-issue #C: Cliente Movil ────> Rama: feature/CUxx-cliente-movil ─────> PR #Z «Closes #C»
          │
          ▼
[Actualización de Wiki (docs/wiki/) y cierre del Issue Padre]
```

1. **Acta de Reunión:** En docs/wiki/Actas-de-reuniones.md se aprueba la asignación del Caso de Uso para la iteración actual.  
2. **Issue Padre en GitHub:** Se crea con la plantilla `.github/ISSUE_TEMPLATE/caso-de-uso.md`. Enlaza obligatoriamente al acta de la reunión.  
3. **Sub-issues por aplicación:** Se desglosa en tareas técnicas (ej. CUxx-servidor, CUxx-cliente) asignadas a sus respectivos desarrolladores.  
4. **Ramas Feature:** Se crean desde develop con el patrón:  
   * `feature/CUxx-servidor`  
   * `feature/CUxx-cliente-movil`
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
  1. Trabajar en ramas separadas por aplicación (`feature/CUxx-servidor`, `feature/CUxx-cliente-web`, `feature/CUxx-cliente-movil`).  
  2. Implementar los controladores, servicios, modelos y vistas correspondientes siguiendo el patrón MVC en cada módulo (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).  
  3. Integrar la comunicación con los endpoints diseñados (se permite simular respuestas si el backend aún no está disponible).  
* **Artefactos a generar y ubicación:**  
  * **Código Servidor:** En `servidor/src/main/java/…` (o recursos web en `servidor/src/main/resources/...`)  
  * **Código Cliente Móvil:** En `cliente-movil/src/main/java/...` 
  * **Código Cliente Web:** En `cliente-web/src/main/java/...` 

---

### Fase 5: Disciplina de Pruebas (Verificación y Calidad)

*Ref: Metodologías de Desarrollo (T.01.02), p. 48; diapositivas de arranque (It0), diapositiva 10.*

* **Objetivo:** Validar que el caso de uso cumple con los requisitos y que no se introducen regresiones.  
* **Actividades:**  
  1. Escribir pruebas unitarias para la lógica de negocio (servicios y entidades).  
  2. Escribir pruebas de integración para los contratos de API y persistencia.  
  3. Ejecutar los plugins de validación y cobertura (*Surefire* y *JaCoCo*) (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 10).  
  4. Comprobar que se cumplen todos los criterios de la *Definition of Done* (DoD).  
* **Artefactos a generar y ubicación:**  
  * **Código de pruebas unitarias/integración:** En `[módulo]/src/test/java/...`  
  * **Informes de cobertura:** Generados por Maven en `[módulo]/target/site/jacoco/` y `target/surefire-reports/`.

---

## 5. Lista de Verificación (Checklist) para Aprobar un PR

Antes de solicitar la aprobación de un Pull Request a develop, el desarrollador debe verificar:

- [ ] ¿El código pertenece estrictamente a una rama `feature/CUxx-...`?  
- [ ] ¿Los diagramas de Requisitos, Análisis y Diseño están en `docs/diagramas/` (.puml) y sus imágenes en `docs/wiki/img/`?  
- [ ] ¿Los contratos de interfaz (REST/DTO) coinciden entre el cliente y el servidor?  
- [ ] ¿Se han incluido los tests unitarios correspondientes en `src/test/java/`?  
- [ ] ¿Compila limpiamente con `mvn clean test` sin errores de compilación ni fallos en pruebas?  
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

En el arranque del proyecto se establece que cada aplicación del repositorio multimódulo Maven (`servidor/`, `cliente-movil/`) debe estructurarse siguiendo el patrón **MVC (Modelo - Vista - Controlador)** de forma independiente (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3):

```
ISO26-ISO2-Grupo/
├── servidor/       <-- MVC Backend (API REST + Servicios + Repositorios/Entidades)
├── cliente-web/    <-- MVC Frontend Web
└── cliente-movil/  <-- MVC Frontend Móvil
```

#### Diferenciación clave entre BCE y MVC

* **BCE pertenece a la fase de Análisis:** Es conceptual, abstracto y no distingue entre cliente, servidor ni protocolos de red (*T.01.02*, p. 45).  
* **MVC pertenece a Diseño e Implementación:** Es físico, tecnológico y se aplica por separado en cada ejecutable (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).

#### Distribución de responsabilidades en el proyecto

* **En el Módulo Servidor (`servidor/`):**  
  * **Controlador (`Controller`):** Clases REST (endpoints) que reciben peticiones HTTP, validan la entrada y despachan a la lógica de negocio.  
  * **Modelo (`Model`):** Lógica de negocio (servicios `@Service`), entidades de persistencia ORM (`@Entity`) y repositorios de datos (`@Repository`).  
  * **Vista (`View`):** La representación de salida en formato JSON que devuelve la API REST hacia los clientes.  
* **En el Módulo Cliente (`cliente-movil/`):**  
  * **Vista (`View`):** Interfaces gráficas, plantillas o componentes visuales con los que interactúa el usuario final.  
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
   * Trabajo realizado en ramas específicas por módulo: `feature/CUxx-servidor`, `feature/CUxx-cliente-movil`, `feature/CUxx-cliente-web` (*arranque-proyecto-It0-ISO2v.1.0.pdf*, diapositiva 3).  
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
