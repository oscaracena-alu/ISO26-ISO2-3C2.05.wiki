# 🛡️ Aseguramiento de la Calidad (SQA · ISO/IEC 25010)

En esta página se formaliza el **Plan de Calidad (SQA)** del proyecto a partir del acuerdo `D-008` ([[Acta 03]]) y de la Sección 7 del [Documento Formal de Planificación (PDF)](documents/Trabajo-Teoria-1-Planificacion-PUD.pdf), detallando los **requisitos derivados** de cada subcaracterística seleccionada y **cómo impactan en la planificación** del proyecto.

---

## 🎯 1. Subcaracterísticas ISO/IEC 25010 Seleccionadas (`D-008`)

Para acotar la gestión de calidad a los riesgos críticos de un sistema de radiodiagnóstico sin sobrecargar al equipo, se priorizan tres características y cuatro subcaracterísticas:

1. **Usabilidad → Estética de la interfaz de usuario (*User Interface Aesthetics*):** reducir la fatiga visual en jornadas clínicas prolongadas y asegurar coherencia ergonómica entre `cliente-desktop` y `cliente-web`.
2. **Eficiencia del desempeño → Utilización de recursos (*Resource Utilization*):** controlar el consumo de memoria JVM, ancho de banda y tamaño de transferencias en listados clínicos y estudios DICOM pesados.
3. **Seguridad → Autenticidad (*Authenticity*) y Confidencialidad (*Confidentiality*):** garantizar la identidad verificada de cada petición y restringir el acceso a datos clínicos protegidos (RGPD / LOPDGDD).

---

## 📋 2. Requisitos Derivados por Subcaracterística

| ID | Subcaracterística | Requisito Derivado | Módulos | Criterio de Aceptación / Métrica | Verificación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RNF-CAL-01** | Estética de interfaces | Diseño *responsive* sin desbordamiento horizontal en escritorio y móvil (`360px` a `1920px`). | `cliente-web` | Ratio $I_{\text{resp}} = 100\%$ de vistas adaptadas. | DevTools / Tests DOM |
| **RNF-CAL-02** | Estética de interfaces | Consistencia visual unificada mediante hoja de estilos compartida (`theme.css`, principio DRY) y paleta homogénea con Swing (`D-029`, `D-031`). | `cliente-web`, `cliente-desktop` | Ratio $I_{\text{est}} = 100\%$ conforme a la guía visual; 0 estilos duplicados. | Peer Review + `node:test` DOM/CSS |
| **RNF-CAL-03** | Estética de interfaces | Todos los recursos estáticos (CSS, iconos SVG, scripts) deben alojarse localmente sin depender de CDNs externas (`D-023`). | `cliente-web` | $0$ referencias externas en HTML/CSS/JS. | Peer Review / Tests |
| **RNF-CAL-04** | Utilización de recursos | Paginación obligatoria en consultas de pacientes, citas y catálogo, usando DTOs compactos sin exponer entidades JPA (`D-028`). | `servidor` | Latencia $P_{95} \le 1{,}5\text{ s}$ a $50\text{ req/s}$; 0 entidades JPA expuestas en controladores. | JUnit / MockMvc + Profiler |
| **RNF-CAL-05** | Utilización de recursos | Carga bajo demanda (*lazy loading* / *streaming*) en series de imágenes DICOM para evitar saturación de memoria heap y red. | `servidor`, `cliente-web`, `cliente-desktop` | Apertura de serie DICOM $T_{\text{DICOM}} < 3{,}0\text{ s}$. | Profiler / DevTools |
| **RNF-CAL-06** | Autenticidad | Autenticación local segura (`D-006`) y firma criptográfica de sesiones mediante tokens **JWT** (`HMAC-SHA256`, `D-020`) en todas las rutas protegidas. | `servidor`, `cliente-web`, `cliente-desktop` | $100\%$ de peticiones protegidas validadas con firma JWT válida ($T_{\text{auth}} = 100\%$). | Tests de seguridad JUnit (`MockMvc`) |
| **RNF-CAL-07** | Confidencialidad | Control de acceso basado en roles (**RBAC**) a nivel de método/endpoint y almacenamiento seguro de contraseñas con **BCrypt** con sal. | `servidor` | $100\%$ de accesos no autorizados rechazados con `403 Forbidden` / `401 Unauthorized` ($I_{\text{RBAC}} = 100\%$). | Pruebas negativas RBAC (JUnit) |
| **RNF-CAL-08** | Confidencialidad | Comunicación cifrada en despliegue mediante **TLS 1.3 (HTTPS)** y control de vulnerabilidades en dependencias. | Todos | $0$ vulnerabilidades críticas/altas en `pom.xml` ($V_{\text{sec}} = 0$). | Dependabot / Revisión `pom.xml` |

---

## 🔄 3. Qué Cambia en el Plan del Proyecto

La incorporación de estas subcaracterísticas no añade nuevos casos de uso al catálogo de 45 CUs ni altera las fechas límite globales, pero introduce **cambios concretos en el alcance de los CUs, las decisiones técnicas, el flujo RADIT y las pruebas**:

### 3.1. Impacto en el Alcance de los Casos de Uso (Línea Base)
El esfuerzo de implantar la infraestructura transversal de calidad se absorbe dentro de los CUs críticos de la **Fase de Elaboración (Línea Base)**:
* **`CU-COM-01` (`It 01`):** incorpora la generación y validación de **JWT** (`D-020`), el hashing **BCrypt**, el almacenamiento seguro de tokens en `cliente-desktop` (`EncryptedFileTokenStore`) y la primera hoja `theme.css` local (`D-023`, `D-029`).
* **`CU-SYS-03` (`It 04`):** añade el motor **RBAC** granular y las pruebas negativas (`403 Forbidden`) en todos los controladores protegidos.
* **`CU-ADM-10` (`It 05`):** introduce paginación en servidor, DTOs segregados y la activación de la puerta de cobertura **≥ 80 %** en el `pom.xml` global.
* **`CU-MED-07` (`It 09`):** condiciona el diseño del visor DICOM a la carga bajo demanda (*streaming* / *lazy loading*) para cumplir `RNF-CAL-05`.

### 3.2. Cambios en el Ciclo RADIT y *Definition of Done* (DoD)
Cada iteración y Pull Request hacia `develop` pasa a exigir verificaciones adicionales antes de su aprobación:
1. **Diseño (D):** prohibido exponer entidades JPA directamente; uso obligatorio de DTOs de entrada/salida (`D-028`) y patrón *Humble View* en Swing (`D-030`, excluyendo únicamente UI pasiva en JaCoCo según `D-033`).
2. **Implementación (I):** prohibido añadir CDNs externas (`D-023`) o duplicar estilos fuera de `theme.css` (`D-029`, `D-031`).
3. **Pruebas (T):** obligación de incluir pruebas negativas de autorización (`401`/`403`) en endpoints protegidos y tests de integridad DOM/CSS en `cliente-web` (`node:test`).
4. **Revisión por pares:** ningún desarrollador puede aprobar su propio PR; los responsables de SQA (**Miguel Ángel León Mata** y **Rubén León Castellanos**) supervisan métricas y *Quality Gates*.

### 3.3. Puertas de Calidad (*Quality Gates*) en CI (`.github/workflows/maven.yml`)
El pipeline automatizado bloquea el merge a `develop` si falla cualquiera de estas comprobaciones (`mvn clean verify`):
1. **Compilación determinista:** los 4 módulos (`radiodiagnostico`, `servidor`, `cliente-desktop`, `cliente-web`) deben compilar sin errores.
2. **Suite de pruebas al 100 %:** JUnit 5 / MockMvc en `servidor` y `cliente-desktop`, y `node --test` en `cliente-web`.
3. **Cobertura mínima ≥ 80 %:** verificada automáticamente por **JaCoCo** y `node --test --experimental-test-coverage` (véase [[Informe de cobertura de pruebas]]).
