# 📝 Fe de erratas

En esta página se recogen las aclaraciones y correcciones sobre erratas detectadas en el proyecto (`ISO26-ISO2-3C2.05` y su documentación).

---

## 🔀 Autores incorrectos en commits antiguos de `develop`

Durante los primeros compases del proyecto se realizaron **8 commits** con una configuración incompleta o personal de Git (`user.name` o `user.email`). Para preservar intacto el historial del repositorio sin reescribirlo (`push --force`), se documentan a continuación dichos commits y su autoría real.

Se ha verificado y corregido la configuración local de Git (`user.name` y `user.email` institucional `@alu.uclm.es`) en todos los miembros del equipo para que no vuelva a ocurrir en nuevos commits.

### 1. Commits con nombre de autor `unknown` (6 commits)

Todos estos commits fueron realizados por **Rodrigo Juanes Díaz-Carralero** (`Rodrigo.Juanes1@alu.uclm.es`):

| Commit | Fecha | Autor registrado en Git | Mensaje | Autor real |
| :--- | :--- | :--- | :--- | :--- |
| `95cce5d` | 2026-10-19 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `ci: workflow de Maven Closes #10` | Rodrigo Juanes Díaz-Carralero |
| `3c252ec` | 2026-10-28 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `update DECISIONS.md` | Rodrigo Juanes Díaz-Carralero |
| `8c45568` | 2026-11-09 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `feature/CU-COM-01-cliente-desktop: añado la implementación del cliente desktop` | Rodrigo Juanes Díaz-Carralero |
| `f18220d` | 2026-11-11 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `origin/feature/CU-COM-01-cliente-desktop: actualizo el icono...` | Rodrigo Juanes Díaz-Carralero |
| `6250eba` | 2026-11-22 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `cliente-desktop: configuración en archivo de configuración` | Rodrigo Juanes Díaz-Carralero |
| `caff4a5` | 2026-11-23 | `unknown <Rodrigo.Juanes1@alu.uclm.es>` | `docs: actualizo DECISIONS.md con la decisión tomada en el acta 05` | Rodrigo Juanes Díaz-Carralero |

### 2. Commits con correo personal `@gmail.com` (2 commits)

Estos commits iniciales fueron realizados por **Óscar Aceña Herrera** (`Oscar.Acena@alu.uclm.es` / cuenta personal previa):

| Commit | Fecha | Autor registrado en Git | Mensaje | Autor real |
| :--- | :--- | :--- | :--- | :--- |
| `a3b3fac` | 2026-10-09 | `Oscar Aceña <oscaracena@gmail.com>` | `CU00: estructura incial y DECISIONS.md vacío` | Óscar Aceña Herrera |
| `b2bd7dd` | 2026-10-09 | `Oscar Aceña <oscaracena@gmail.com>` | `CU00: actualizo DECISIONS.md con cierto contexto y la plantilla a usar` | Óscar Aceña Herrera |

---

## 🏷️ Reajuste inicial de versión en `servidor/pom.xml` (`It 01`)

Al cierre de `It 01` (`CU-COM-01`, 14/11/2026), el módulo `servidor` quedó inicialmente en `1.0.0-SNAPSHOT`. En integraciones posteriores se reajustó a la serie `0.x.0-SNAPSHOT` para mantener la coherencia con el esquema de Versionado Semántico pre-`1.0.0` (`D-015`) hasta la entrega final.
