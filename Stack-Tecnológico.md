# 🧰 Stack Tecnológico y Arquitectura

En esta página se detallan las tecnologías, librerías y herramientas empleadas en cada módulo del proyecto `ISO26-ISO2-3C2.05`, junto con las decisiones arquitecturales que las respaldan (véase [[Decisiones]]).

---

## ⚙️ 1. Base Común y Construcción (`radiodiagnostico`)

| Elemento | Tecnología / Versión | Uso en el proyecto | Decisión |
| :--- | :--- | :--- | :---: |
| **Lenguaje principal** | Java 21 (LTS) | Backend REST y cliente de escritorio. | `D-002` |
| **Gestión y build** | Apache Maven 3.9+ (multimódulo) | Compilación, empaquetado, ejecución de tests y *Quality Gates* unificados (`mvn clean verify`). | `D-003` |
| **CI/CD** | GitHub Actions (`.github/workflows/maven.yml`) | Validación automática en ramas `feature/*` y Pull Requests hacia `develop`. | `D-004` |
| **Cobertura Java** | JaCoCo (`0.8.12` / `0.8.16`) + Surefire `3.2.5` | Medición de cobertura de líneas/ramas y bloqueo de build si es `< 80 %`. | `D-004`, `D-033` |

---

## 🖥️ 2. Backend (`servidor/`)

| Capa | Tecnología / Versión | Propósito | Decisión |
| :--- | :--- | :--- | :---: |
| **Framework** | Spring Boot `3.3.5` (Web, Security, Data JPA) | API REST bajo `/api/v1/...`, inyección de dependencias e inversión de control. | `D-021` |
| **Seguridad y Auth** | Spring Security + JJWT `0.12.6` + BCrypt | Autenticación local (`D-006`), tokens **JWT stateless** (`HMAC-SHA256`), control **RBAC** y hashing de contraseñas. | `D-020` |
| **Persistencia** | Spring Data JPA / Hibernate + **H2 Database** | Persistencia relacional embebida para desarrollo y pruebas automatizadas (perfil `dev`). | `D-021` |
| **Integración Web** | Perfil Maven `web` (`D-022`) | Empaqueta y sirve los recursos estáticos de `cliente-web` desde Spring Boot (`http://localhost:8080/`). | `D-022` |
| **Pruebas** | JUnit 5 (`junit-jupiter`), MockMvc, Mockito | Tests unitarios de servicios/entidades y pruebas de integración HTTP (incluyendo pruebas negativas RBAC `401`/`403`). | `D-008` |

---

## 🌐 3. Cliente Web (`cliente-web/`)

| Capa | Tecnología / Versión | Propósito | Decisión |
| :--- | :--- | :--- | :---: |
| **Marcado y Estilos** | HTML5 semántico + CSS3 (`theme.css`, Flexbox/Grid) | Diseño *responsive* *mobile-first* (`360px` a `1920px`) compatible con escritorio, Android e iOS sin CDNs externas. | `D-009`, `D-023`, `D-029` |
| **Lógica Frontend** | JavaScript ES6 Vanilla (ES Modules) | Arquitectura **Multi-Página (MPA)** desacoplada en controladores, vistas y modelos (véase [[Guía de Desarrollo Cliente Web|cliente-web-dev-guide]]). | `D-023`, `D-024` |
| **Pruebas y Cobertura** | Node.js 18+ (`node --test --experimental-test-coverage`) | Suite de pruebas unitarias de controladores/vistas e integridad DOM/CSS con umbral ≥ 80 %. | `D-023` |

---

## 🖱️ 4. Cliente de Escritorio (`cliente-desktop/`)

| Capa | Tecnología / Versión | Propósito | Decisión |
| :--- | :--- | :--- | :---: |
| **Interfaz Gráfica** | Java Swing (patrón *Humble View*) | Estaciones clínicas hospitalarias con vistas pasivas desacopladas de la lógica de presentación y paleta compartida con `cliente-web`. | `D-009`, `D-030`, `D-031` |
| **Cliente HTTP y JSON** | `java.net.http.HttpClient` + Jackson Databind `2.17.2` | Comunicación REST desacoplada con inyección automática de cabecera `Bearer` JWT. | `D-032` |
| **Configuración local** | Fichero de configuración de usuario + almacén cifrado de tokens | Persistencia segura de sesión (`EncryptedFileTokenStore`) y parámetros sin hardcodear en código. | `D-034` |
| **Empaquetado y Tests** | Maven Shade Plugin + JUnit 5 | Generación de *Fat-JAR* ejecutable y pruebas unitarias de lógica, red y seguridad (excluyendo UI pasiva en JaCoCo, `D-033`). | `D-033` |
