# 📈 Autoevaluación y Experiencia

Este espacio está dedicado a la reflexión individual sobre nuestro paso por el proyecto. El objetivo fundamental de esta sección es medir nuestro crecimiento y madurez como **Ingenieros de Software**, analizando tanto las competencias adquiridas como la dinámica de trabajo en equipo.

---

## 1. 📓 Diario del Proyecto

En este apartado se documenta la evolución del proyecto, destacando los hitos clave, los obstáculos técnicos o metodológicos encontrados (uso de GitHub, configuración de Maven, gestión del tiempo) y los motivos que llevaron a replanificar el desarrollo inicial.

* **Hitos y evolución:** El proyecto arrancó con la **Fase de Inicio** (delimitación de requisitos, estructura Maven multimódulo, `DECISIONS.md`, catálogo de 45 casos de uso y Wiki). En la **Fase de Elaboración** se ejecutó la rebanada vertical de los 9 casos de uso críticos: primero se publicó la release intermedia [`v0.1.0-alpha`](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/releases/tag/v0.1.0-alpha) (03/12/2026) y posteriormente se consolidó la **Línea Base de la Arquitectura** con la release [`v0.2.0`](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/releases/tag/v0.2.0) (12/12/2026), dando paso al inicio de la **Fase de Construcción** (con casos de uso como `CU-ADM-05`).
* **Problemas y ajustes en la planificación:** Al compatibilizar el proyecto con la carga lectiva del cuatrimestre, la planificación inicial resultó demasiado optimista y la división horizontal por capas dentro de los sub-equipos generó bloqueos al cerrar iteraciones. Para mitigarlo sin ocultar las desviaciones, se aprobaron las decisiones `D-039` (cada miembro aborda los tres módulos de un mismo caso de uso), `D-041` (emisión de una release intermedia), `D-042` (replanificación global conservando el histórico inicial como referencia) y `D-043` (tabla de seguimiento real en la Wiki).
* **Aspectos técnicos (GitHub y Maven):** La curva de aprendizaje se centró en la coordinación de un proyecto Maven multimódulo (`servidor`, `cliente-web`, `cliente-desktop`), el cumplimiento del umbral de cobertura ≥ 80 % (JaCoCo y `node --test`), la aplicación estricta de **Git Flow** (ramas `feature/*`, `release/*`, `chore/*`, Pull Requests revisados, resolución de conflictos en `pom.xml` entre `main` y `develop`, SemVer y etiquetado) y el mantenimiento continuo de la trazabilidad mediante `issues/`, `DECISIONS.md` y la Wiki.

---

## 2. 🤝 Autoevaluación como Grupo

### Calificación grupal estimada: **8,0 / 10**

### Justificación de la nota
Consideramos que el trabajo realizado merece un **8,0 / 10**. El punto más fuerte del equipo ha sido la aplicación rigurosa de las prácticas de ingeniería del software: metodología PUD/RADIT con trazabilidad completa (`RF → CU → Issue → PR → Release`), arquitectura multimódulo en Maven, automatización de pruebas y cobertura ≥ 80 % con JaCoCo y `node --test`, flujo Git Flow con revisión de Pull Requests, versionado SemVer y una documentación viva y honesta (`DECISIONS.md`, actas, planificación real vs. prevista y manual de usuario). Además, se ha completado de extremo a extremo la **Línea Base de la Arquitectura** (los 9 casos de uso críticos en `v0.2.0`). Como aspecto que impide situar la nota más arriba en este momento, somos conscientes de que el alcance funcional de la Fase de Construcción (el resto de los 45 CUs) sigue en desarrollo respecto a la previsión inicial.

### Ejemplo de trazabilidad completa (Requisito → Release)
Para respaldar nuestra evaluación, se muestra la traza completa de uno de los requisitos funcionales implementados:

| Artefacto / Fase | Identificador / Enlace | Descripción |
| :--- | :--- | :--- |
| **Requisito Funcional** | `RF-MED-07` | Consultar informes e imágenes de pacientes |
| **Caso de Uso** | `CU-MED-07` | Consultar informes e imágenes DICOM (Elaboración · It 09) |
| **Issue / Sub-issues** | `#67` (`servidor`, `cliente-web`, `cliente-desktop`) | Issue padre cerrado y sub-issues por módulo |
| **Diseño / Arquitectura** | `D-045` / `[[CU-MED-07]]` | Integración PACS simulada, auditoría de accesos y diagramas UML |
| **Implementación (PR / Commits)** | PRs `#236`, `#237`, `#238` | Integración en `develop` de los tres módulos |
| **Pruebas** | `mvn clean verify` | JUnit 5, MockMvc, JaCoCo (`servidor` / `cliente-desktop`) y `node --test` (`cliente-web`) |
| **Release** | [`v0.2.0`](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/releases/tag/v0.2.0) | Consolidación de la Línea Base de la Arquitectura (12/12/2026) |

---

## 3. 👤 Autoevaluación Personal

Este apartado está dedicado a la reflexión individual sobre nuestro paso por el proyecto, midiendo las competencias adquiridas, la dinámica de trabajo en equipo y la valoración personal del esfuerzo realizado.

> [!TIP]
> **Preguntas guía para la reflexión:**
> * ¿En qué aspectos consideras que has mejorado como Ingeniero de Software?
> * ¿Qué entiendes o ves más claro ahora que al principio del proyecto?
> * ¿Qué lecciones aprendidas o autocrítica constructiva te llevas (gestión del tiempo, aportación, implicación...)?
> * ¿Cuál es tu valoración sobre la utilidad real de las prácticas para tu formación?

### Gabriel Martín García-Aranda
* **Nota individual estimada:** **[7,0 / 10]**
* **Reflexión y aprendizaje:** Creo que esta asignatura y este proyecto nos han servido para recibir una educación básica sobre la ingeniería de proyectos software que era necesario que adquiriésemos en algún momento de nuestra vida como ingenieros. Personalmente, agradezco mucho el haber sido introducido a estos conceptos y solo desearía que hubieran sido parte de nuestra educación antes. Vamos, ¡que no puede ser que no nos enseñen cosas tan básicas como trabajar con Github y gestionar versiones hasta tercero de carrera!
Creo que realizar el proyecto de forma práctica nos ha servido en esta asignatura mucho más que en otras. Saco en claro la importancia de una buena etapa de requisitos y diseño en un proyecto por encima de ponerse a implementar sin más. Solo desearía haber podido seguir la planificación más de cerca para poder tener toda la experiencia que se pretendía.
Creo que, a pesar del buen trabajo de mis compañeros, hemos tenido unos problemas incompatibles con un entorno de trabajo real pero lo más importante es aprender y tomar la experiencia de esta práctica y adaptarse en futuros proyectos.

---

### Rodrigo Juanes Díaz-Carralero
* **Nota individual estimada:** **[7,5 / 10]**
* **Reflexión y aprendizaje:** Con esta práctica he aprendido bastante sobre el uso de Git, la gestión de ramas con GitFlow y el uso de Maven para la gestión de proyectos y pruebas. Creo que he mejorado sobre todo en la importancia de planificar y revisar bien el sistema antes de empezar a programar, ya que estructurar el proyecto desde el primer momento hace que las fases posteriores sean mucho más ordenadas, algo que no tenía muy presente hasta ahora, al igual que los principios SOLID y las buenas prácticas de programación a la hora de escribir código, aspectos que son muy importantes para desarrollar software de calidad. Ahora veo mucho más claro el funcionamiento y la utilidad de las ramas ya que al principio me costaba entender su funcionamiento, pero con el avance del trabajo he comprobado que son clave para aislar cambios y evitar romper funcionalidades que ya estaban operativas. Además, el desarrollo de la práctica me ha parecido especialmente interesante y enriquecedor para mi formación, ya que estoy seguro de que en el futuro tendré dinámicas de trabajo como estas y creo que esta práctica a servido de primer contacto para ello. Más allá de las evaluaciones y las notas, creo que me llevo una base muy importante, que además, puedo empezar a aplicar para cualquier proyecto que desarrolle de aquí en adelante.

---

### Óscar Aceña Herrera
* **Nota individual estimada:** **[8.0 / 10]**
* **Reflexión y aprendizaje:** Cogí la asignatura con mucha ilusión y, aunque llevo muchos años programando, este cuatrimestre me ha servido para comprobar en la práctica la utilidad real de mantener buenos hábitos de ingeniería: cuidar la documentación, escribir pruebas automatizadas de forma sistemática, trabajar con ramas y Pull Requests en Git y coordinarse con varias personas dentro de un mismo equipo. La parte que más me ha desanimado ha sido comprobar que, por la carga real del curso, no hemos podido llegar a completar todo lo que habíamos planificado inicialmente. Aun así, me llevo una experiencia muy positiva al ver lo útil que puede ser la IA en un proyecto real cuando se trabaja con criterio: en nuestro caso, la clave no ha estado solo en los *prompts* puntuales, sino en mantener una buena documentación y especificaciones previas que la IA pudiera usar como contexto fiable.

---

### Javier Prieto Jaime
* **Nota individual estimada:** **[7 / 10]**
* **Reflexión y aprendizaje:**  Este proyecto me ha permitido entender la Ingeniería del Software desde una perspectiva mucho más realista y profesional. Al principio costaba ver la necesidad de dedicar tanto tiempo a los requisitos, al diseño previo o a mantener una buena estructura de ramas y Pull Requests en Git, pero con el avance del trabajo he comprobado que es lo que evita problemas cuando varias personas colaboran en un mismo repositorio. Como autocrítica, la carga de trabajo del cuatrimestre nos ha impedido llegar al 100 % de lo planificado inicialmente, lo que me deja como lección la importancia de estimar mejor los tiempos y priorizar tareas. En general, valoro muy positivamente esta práctica porque nos acercan a dinámicas reales de equipo que serán clave en nuestro futuro profesional.

---

### Miguel Ángel León Mata
* **Nota individual estimada:** **[7.5 / 10]**
* **Reflexión y aprendizaje:** La realización de este proyecto de prácticas me ha parecido muy interesante. Al principio no sabía prácticamente usar Git y, con ayuda de este trabajo y de mi equipo, hoy en día puedo decir que he mejorado mucho: he aprendido a trabajar con ramas, a hacer commits y pull requests, a revisar cambios de mis compañeros, y sobre todo a trabajar en equipo, que es una de las cosas más importantes para que un proyecto funcione y siga adelante. Por otra parte, me sabe un poco mal el hecho de no haber podido completar al 100% el trabajo; me hubiera gustado vivir toda la experiencia desde el principio hasta el final, pero por motivos como la carga de trabajo y el tener que compaginarlo todo con las demás asignaturas, no ha sido posible. Que no hayamos podido hacer todo no me da motivos para rendirme ni para tirar la toalla; al contrario, me ha reforzado y me ha enseñado muchas cosas. Quiero seguir preparándome más, y en un futuro, poder seguir dedicándome a esto, ya que me gusta mucho. Además, realizar este trabajo me ha reafirmado la decisión de haber cogido la intensificación de Ingeniería del Software; tengo muchas ganas de que llegue el segundo cuatrimestre y poder adentrarme más en este mundo.

---

### Pedro Molero Arenas
* **Nota individual estimada:** **[7 / 10]**
* **Reflexión y aprendizaje:** Este proyecto ha sido mi primera experiencia trabajando en un equipo grande sobre un mismo repositorio, y creo que es justo ahí donde más he crecido como Ingeniero de Software. Al principio veía la metodología como un trámite que retrasaba el momento de programar, pero con el paso de las iteraciones he entendido que es precisamente lo que permite que siete personas avancen en paralelo sin pisarse. También me ha resultado muy útil la decisión de que cada miembro abordase los tres módulos (`servidor`, `cliente-web` y `cliente-desktop`) de un mismo caso de uso, ya que me obligó a entender el sistema de extremo a extremo en lugar de quedarme solo en una capa. Como autocrítica, me llevo la lección de lo difícil que es estimar bien el esfuerzo real de cada tarea cuando se compagina con el resto de asignaturas, en próximos proyectos intentaré dividir el trabajo en entregas más pequeñas y revisar el avance con más frecuencia para detectar antes las desviaciones. En conjunto, valoro mucho estas prácticas porque se parecen bastante más a un entorno profesional que cualquier otra asignatura que haya cursado hasta ahora.

---

### Rubén León Castellanos
* **Nota individual estimada:** **[7,0 / 10]**
* **Reflexión y aprendizaje:** Trabajar en este proyecto me ha ayudado a dar un salto real en cómo enfoco la Ingeniería del Software más allá de que el código "simplemente funcione".  Al principio veía más lejana la necesidad de mantener cierta disciplina documental o de separar estrictamente capas y responsabilidades; ahora entiendo mucho mejor la trazabilidad de requisitos y casos de uso, el flujo con ramas, commits y Pull Requests o la medición de cobertura con JaCoCo evitan problemas cuando el sistema crece y varias personas tocan el mismo repositorio. También he aprendido a ser más realista con la planificación: uno de los aspectos que más cuesta asumir es que, al compaginar el proyecto con el resto de la carga del curso, no siempre se llega a completar todo el alcance previsto en los plazos ideales, y que detectar a tiempo esos desajustes forma parte madura de gestionar un proyecto. He visto el valor de apoyarse en la IA con criterio apoyándonos en el contexto y las especificaciones del proyecto y revisando siempre cada cambio, y me llevo una idea clara de la utilidad de estas prácticas para mi futuro profesional como Ingeniero de Software.

---

## 4. 🎓 Evaluación de la Asignatura

Valoración global del equipo sobre el desarrollo de la asignatura y las prácticas realizadas:

* **Valoración general:** Enfoque muy práctico y cercano a un entorno profesional real. Aunque la carga de trabajo ha sido exigente, trabajar con metodología PUD, Maven, pruebas automatizadas y Git Flow nos ha permitido entender el porqué de cada artefacto y no quedarnos solo en la teoría.
* **Aspectos positivos (lo que más nos ha gustado):**
  * Flujo real con GitHub y gestión de ramas.
  * Libertad en decisiones técnicas y uso de tecnologías.
  * Libertad en el uso de la IA como acompañante del proyecto para mejorar la práctica de la Ingeniería del Software (AI4SE).
  * Trazabilidad completa desde requisitos y decisiones hasta pruebas y releases publicadas.
* **Aspectos negativos (lo que menos nos ha gustado):**
  * Demasiada carga de trabajo respecto al tiempo disponible en el cuatrimestre.
* **Propuestas de mejora (qué cambiaríamos):**
  * Acortar el alcance funcional del sistema para que sea más abordable y permita profundizar mejor en la calidad, las pruebas y el proceso de ingeniería.

---

## 5. 💡 Consejos para Futuros Alumnos

Recomendaciones prácticas basadas en nuestra experiencia para los equipos que cursen la asignatura el próximo año:

1. **No subestimar las herramientas desde el día 1:** Familiarizarse cuanto antes con **Maven**, el flujo de ramas/PRs en **GitHub** y las plantillas de *Issues* evita cuellos de botella en las fases finales.
2. **Realismo en la planificación:** Estimar con margen y asumir desde el principio que habrá desviaciones. Documentar cada ajuste y decisión en `DECISIONS.md` desde la primera reunión ahorra mucho trabajo posterior.
3. **Priorizar la Línea Base de la Arquitectura:** Centrarse en cerrar bien los casos de uso críticos y sus dependencias antes de abarcar funcionalidades secundarias.
4. **Mantener la Wiki y la trazabilidad al día:** Actualizar las actas, diagramas y enlaces de forma continua tras cada sesión en lugar de dejarlo para el final de la iteración.
5. **Cuidar el cierre completo de cada release:** Seguir todos los pasos de Git Flow al publicar una versión (merge a `main`, tag/release, vuelta a `develop` y actualización de `-SNAPSHOT`) evita conflictos y desajustes en los `pom.xml`.