# 🌐 Guía de Desarrollo para el Cliente Web (`cliente-web`)

Esta guía establece los estándares de arquitectura, diseño visual y buenas prácticas de desarrollo para el módulo **`cliente-web`**. Es de aplicación obligatoria en la implementación de **cualquier caso de uso o issue** en este módulo.

---

## 1. Organización del Módulo y Despliegue

* **Ecosistema Maven:** `cliente-web` es un módulo Maven empaquetado en formato JAR (`packaging: jar`).
* **Servicio de estáticos (`D-022`) y Arquitectura MPA (`D-024`):** Los archivos estáticos residen en `src/main/resources/static/` para ser servidos directamente por el servidor Spring Boot en `http://localhost:8080/`. Se sigue una arquitectura multi-página (MPA) desacoplada donde cada vista principal (`index.html`, `dashboard.html`) posee su propio HTML, CSS y script de entrada, compartiendo sesión mediante `sessionStorage`.
* **Estructura recomendada de directorios:**
  ```text
  cliente-web/src/main/resources/static/
  ├── assets/
  │   └── fonts/             <-- Fuentes e iconografía local
  ├── css/
  │   ├── theme.css          <-- Tokens globales (:root), reset, cabecera y pie común (D-029)
  │   ├── login.css          <-- Estilos específicos de la vista de login
  │   ├── dashboard.css      <-- Estilos específicos del panel principal
  │   └── roles.css          <-- Estilos específicos de gestión de roles y permisos
  ├── js/
  │   ├── models/            <-- Modelos frontend (ej. UserRole.js)
  │   ├── views/             <-- Clases de Vista (LoginView.js, DashboardView.js, RoleManagementView.js)
  │   ├── controllers/       <-- Clases de Controlador (LoginController.js, RoleManagementController.js)
  │   ├── login.js           <-- Bootstrap de la vista de login
  │   ├── dashboard.js       <-- Bootstrap del dashboard
  │   └── roles.js           <-- Bootstrap de la vista de roles
  ├── index.html             <-- Vista de acceso / login
  ├── dashboard.html         <-- Vista principal / dashboard post-autenticación
  └── roles.html             <-- Vista de gestión de roles y permisos (RBAC)
  ```

---

## 2. HTML y Accesibilidad (A11y)

* **HTML5 semántico:** Emplear elementos semánticos según su función (`<main>`, `<header>`, `<nav>`, `<section>`, `<article>`, `<form>`, `<footer>`).
* **Cero CSS inline:** Prohibido el uso del atributo `style="..."` en cualquier elemento HTML. Todo el estilado debe residir en archivos `.css`.
* **Accesibilidad estándar:**
  * Todo campo de entrada debe tener una etiqueta asociada mediante `<label for="id-del-input">`.
  * Utilizar atributos ARIA en elementos interactivos y dinámicos (`aria-live="polite"` para mensajes asíncronos, `aria-label`, `aria-describedby`).
  * Las áreas táctiles e interactivas (botones, inputs, toggles) deben tener un tamaño mínimo de **`2.75rem` (~44px)** para facilitar su uso en dispositivos táctiles.
  * Garantizar contraste de color accesible (WCAG AA).

---

## 3. Estilos CSS y Sistema de Diseño Unificado (D-029)

* **Principio DRY y Hoja de Tema Global (`theme.css`):**
  * `css/theme.css` actúa como la **única fuente de verdad** para los tokens de diseño globales (`:root`), reseteo básico de caja, componentes compartidos (cabecera `.dashboard-header`, migas de pan `.breadcrumbs-nav`, pie `.dashboard-footer`, botones comunes `.btn-logout`, `.btn-primary`) y el contenedor `.dashboard-layout`.
  * **Consistencia de Cabecera y Migas de Pan:** La cabecera `.dashboard-header` es estrictamente idéntica e inmutable en todas las páginas (la marca del hospital no se desplaza). La navegación de retorno en vistas secundarias se realiza mediante migas de pan (*breadcrumbs*) discretas ubicadas debajo de la cabecera, optimizadas para no consumir espacio vertical innecesario.
  * **Prohibido duplicar `:root`:** Las hojas de estilo de vistas particulares (`dashboard.css`, `roles.css`, etc.) **no deben** redeclarar `:root` ni reinventar la cabecera/pie; deben heredar de `theme.css`.
  * Todas las páginas HTML (`dashboard.html`, `roles.html`, etc.) deben incluir obligatoriamente `<link rel="stylesheet" href="css/theme.css">` antes de su CSS específico.
* **Seguridad de Modales y Ocultación (`[hidden]`):**
  * Para evitar colisiones de especificidad (por ejemplo, si `.modal-backdrop` define `display: flex;` y sobreescribe el atributo HTML5 `hidden`), se exige la regla global `[hidden] { display: none !important; }` en `theme.css` y `&[hidden] { display: none !important; }` en las clases de backdrop modal.
* **Variables CSS (`:root`):**
  * Definir paletas de color, familias tipográficas, radios de borde, sombras y transiciones en `theme.css`.
  * Reutilizar las variables en todos los componentes para asegurar coherencia visual.
* **Nested CSS moderno:**
  * Utilizar la sintaxis nativa de anidamiento (`& .clase-hija`, `&:hover`, `&:focus`, `&:active`, `&.estado`) para mantener los estilos encapsulados y legibles.
* **Uso prioritario de unidades relativas (`rem` / `em`):**
  * **Tipografía, espaciados y dimensiones:** Usar exclusivamente `rem` (o `em` para variaciones contextuales relativas a la tipografía del componente).
  * **Bordes físicos:** Se permite `1px solid ...` exclusivamente para líneas de separación y contornos nítidos.
  * **Prohibido el uso de `px`** en `margin`, `padding`, `width`, `height`, `font-size` y `border-radius`.
* **Diseño Mobile-First y Responsive (`D-009`):**
  * La interfaz debe maquetarse pensando primero en dispositivos móviles (smartphones y tablets) y adaptarse de forma fluida a pantallas de escritorio mediante media queries relativas (`@media (min-width: ...rem)` o `@media (max-width: ...rem)`).
* **Calidad y estética visual (ISO/IEC 25010, `D-008`):**
  * Interfaces limpias, modernas y sobrias acordes al entorno médico y hospitalario.
  * Transiciones suaves (`transition: ... 0.2s ease`) en estados `:hover`, `:focus` y `:disabled`.

---

## 4. Recursos Estáticos Locales (Offline-First / Cero CDNs)

* **Cero dependencias de CDNs externas (`D-023`):**
  * Ningún recurso (fuentes, iconos, hojas de estilo o scripts) debe cargarse desde CDNs externas en la nube (como Google Fonts, cdnjs o unpkg).
  * Todo activo debe descargarse y comitearse localmente dentro de `src/main/resources/static/assets/`.
* **Iconografía estándar con Google Material Symbols:**
  * Se utiliza la fuente tipográfica descargada localmente (`material-symbols-outlined.woff2`) referenciada en `assets/fonts/material-symbols.css`.
  * Los iconos se insertan mediante texto con la clase `.material-symbols-outlined`:
    ```html
    <span class="material-symbols-outlined">nombre_icono</span>
    ```
  * No crear SVGs manuales cuando exista un icono representativo en Material Symbols.

---

## 5. JavaScript (Frontend)

* **Programación Orientada a Objetos (OOP):**
  * Implementar las vistas y controladores mediante clases ES6 (`class FeatureView`, `class FeatureController`).
  * Modularizar el código utilizando `import` y `export` nativos de JavaScript (`<script type="module">`).
* **Trazabilidad 1:1 con el Modelo de Diseño (PUD):**
  * Toda la nomenclatura de clases, métodos, eventos y atributos debe escribirse en **inglés**.
  * Los nombres de clases y métodos deben coincidir exactamente con los diagramas de clases y de secuencia del caso de uso (`FeatureView`, `FeatureController`, etc.).
* **Legibilidad:**
  * Evitar líneas excesivamente largas (rango recomendado: 90-100 caracteres por línea), priorizando la claridad y mantenibilidad.
* **Comunicación Asíncrona con el Backend:**
  * Utilizar `async` / `await` con la API nativa `fetch`.
  * Cabeceras estándar: `'Content-Type': 'application/json'` y `'Accept': 'application/json'`.
* **Gestión de Estados y Errores:**
  * Toda petición asíncrona debe reflejar el estado de espera (deshabilitar botón, spinner de carga).
  * Manejar explícitamente los códigos HTTP de respuesta (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Internal Error`) y los errores de red (fallo de conexión).
* **Gestión de Sesión (`D-020`):**
  * Almacenar tokens JWT y datos de sesión no sensibles en `sessionStorage`.
  * Incluir el encabezado `Authorization: Bearer <token>` en todas las llamadas a endpoints que requieran autenticación.

---

## 6. Pruebas Unitarias y Cobertura Frontend

* **Pruebas automáticas integradas en Maven:**
  * Se implementan en `src/test/js/*Controller.test.js` usando el test runner nativo de Node.js (`node:test` y `node:assert/strict`), sin requerir dependencias externas pesadas.
  * Se integran en el ciclo de vida de Maven mediante `exec-maven-plugin` para ejecutarse en la fase `test` (`mvn test`).
* **Alcance de las pruebas:**
  * Validar la lógica de control aislando la vista y la red mediante mocks de `fetch` y `sessionStorage`.
  * Comprobar flujos alternativos (campos vacíos, credenciales incorrectas 401, cuenta bloqueada 403 y fallos de red).
* **Cobertura de código (JaCoCo vs. JS):**
  * **JaCoCo** es un analizador de *bytecode* Java (`.class`) en la máquina virtual (JVM), por lo que **no mide ni aplica al código JavaScript/frontend**.
  * Para medir cobertura en el frontend cuando sea necesario, se emplea el soporte nativo de Node (`node --test --experimental-test-coverage`) o librerías de reporte LCOV/Istanbul (`c8`).

---

## 7. Checklist de Verificación para Cierre de Sub-issues

Antes de dar por completado cualquier sub-issue de `cliente-web`, verificar:

- [ ] ¿El HTML es semántico y está 100% libre de CSS inline?
- [ ] ¿Se incluye `theme.css` como base común y se evita duplicar tokens (`:root`) o estilos de cabecera/pie (DRY D-029)?
- [ ] ¿Los modales y diálogos tienen `hidden` por defecto y su CSS respeta `[hidden] { display: none !important; }`?
- [ ] ¿El CSS usa exclusivamente variables, nested CSS y medidas relativas (`rem`/`em`)?
- [ ] ¿La interfaz es responsive y accesible en pantallas móviles y de escritorio?
- [ ] ¿Todos los iconos y fuentes cargan en local sin peticiones de red externas?
- [ ] ¿El código JavaScript sigue el paradigma OOP con nombres en inglés coincidentes con los diagramas de diseño?
- [ ] ¿Se gestionan adecuadamente los estados de carga y todos los códigos de error HTTP?
- [ ] ¿Las pruebas unitarias automáticas de JavaScript pasan en verde con `mvn test` (incluyendo tests de integridad DOM/CSS)?
