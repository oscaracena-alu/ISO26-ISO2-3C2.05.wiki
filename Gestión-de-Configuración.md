# 📦 Gestión de la Configuración y Versiones por Release

En esta página se mantiene el registro oficial de las **versiones de cada módulo** incluidas en cada *release* publicada en la rama `main`, garantizando la trazabilidad entre los `pom.xml`, las etiquetas de Git y las *Releases* de GitHub (véase `D-015` en [[Decisiones]]).

---

## 🏷️ Matriz de Versiones por Módulo y Release

| Release | Fecha | pom raíz | servidor | cliente-web | cliente-desktop | Notas |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| [`v0.1.0-alpha`](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/releases/tag/v0.1.0-alpha) | 03/12/2026 | `0.1.0-alpha` | `0.5.0` | `0.5.0` | `0.4.0` | Primera release intermedia (`D-041`). Incluye `CU-COM-01`, `CU-ADM-01`, `CU-SYS-02`, `CU-SYS-03` (`servidor`, `cliente-web`) y `CU-ADM-10`. |
| [`v0.2.0`](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/releases/tag/v0.2.0) | 12/12/2026 | `0.2.0` | `0.9.0` | `0.9.0` | `0.8.0` | Consolidación de la **Línea Base de la Arquitectura** (cierre de la Fase de Elaboración). Incorpora `CU-MED-01`, `CU-ADM-04`, `CU-MED-05` y `CU-MED-07`. |

---

## 🔀 Criterios de Versionado (SemVer 2.0 y Git Flow)

* **Rama `develop`:** mantiene sufijos `-SNAPSHOT` que se incrementan selectivamente al cerrar cada caso de uso en su módulo correspondiente.
* **Ramas `release/*`:** estabilizan la entrega desde `develop`, fijan versiones sin `-SNAPSHOT` en los `pom.xml`, validan `mvn clean verify` y se fusionan en `main` mediante Pull Request.
* **Rama `main` y etiquetas:** cada merge de release se etiqueta (`git tag -a vX.Y.Z-...`) y se publica como *Release* en GitHub, actualizando una nueva fila en la matriz superior.
* **Seguimiento por iteración:** el detalle de fechas y versiones al cierre de cada caso de uso puede consultarse en [[Planificación#8-seguimiento-de-iteraciones]].
