# 🧪 Informe de Cobertura de Pruebas

Este documento recoge el histórico de cobertura de pruebas y calidad del software organizado por módulo e iteración, conforme a los criterios de la norma ISO/IEC 25010.

---

## 🎯 Umbrales Mínimos de Calidad

* **Cobertura de Líneas:** $\ge 80\%$
* **Cobertura de Ramas:** $\ge 70\%$
* **Resultado de pruebas:** 100% superadas (0 fallos)

---

## ☕ Módulo Servidor (`servidor`)

### Iteración 04 · CU-SYS-03 (Gestionar roles y permisos)

* **Herramienta:** JaCoCo
* **Pruebas:** 93 ejecutadas / 93 superadas (0 fallos)

| Paquete / Capa | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `controller` | 100% | — | 100% | ✅ Superado |
| `service` | 100% | 100% | 100% | ✅ Superado |
| `model` | 100% | 100% | 100% | ✅ Superado |
| `dto` | 100% | 100% | 100% | ✅ Superado |
| `config` | 100% | 100% | 100% | ✅ Superado |
| `exception` | 100% | 100% | 100% | ✅ Superado |
| `security` | 100% | — | 100% | ✅ Superado |
| **Total Módulo Servidor** | **99,6%** | **100%** | **99,7%** | **✅ Superado** |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 04](img/test-coverage/cu-sys-03-servidor.png)

### Iteración 05 · CU-ADM-10 (Buscar y consultar pacientes)

* **Herramienta:** JaCoCo (`servidor/target/site/jacoco/jacoco.csv`)
* **Pruebas:** 151 ejecutadas / 151 superadas (0 fallos, 0 errores)

| Clase / Componente | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `PatientSearchController` | 100,0% (9/9) | — | 100,0% (36/36) | ✅ Superado |
| `PatientSearchServiceImpl` | 100,0% (79/79) | 100,0% (36/36) | 100,0% (323/323) | ✅ Superado |
| `SimulatedHisAdapter` | 100,0% (2/2) | — | 100,0% (4/4) | ✅ Superado |
| `Patient` | 100,0% (33/33) | — | 100,0% (103/103) | ✅ Superado |
| `PatientSearchAuthInterceptor` | 93,8% (15/16) | 71,4% (10/14) | 97,4% (75/77) | ✅ Superado |
| `PatientSummaryResponseDTO` | 90,9% (20/22) | — | 95,7% (66/69) | ✅ Superado |
| `PatientDetailResponseDTO` | 93,3% (28/30) | — | 96,9% (94/97) | ✅ Superado |
| Excepciones `CU-ADM-10` (4 clases) | 100,0% (8/8) | — | 100,0% (16/16) | ✅ Superado |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 05](img/test-coverage/cu-adm-10-servidor.png)

### Iteración 08 · CU-MED-05 (Registrar realización de prueba e incidencias)

* **Herramienta:** JaCoCo (`servidor/target/site/jacoco/jacoco.csv`)
* **Pruebas:** 242 ejecutadas / 242 superadas (0 fallos, 0 errores)

| Clase / Componente | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `StudyExecutionController` | 100,0% (5/5) | — | 100,0% (18/18) | ✅ Superado |
| `StudyExecutionServiceImpl` | 92,2% (71/77) | 76,0% (38/50) | 90,3% (280/310) | ✅ Superado |
| `SimulatedRisStudyAdapter` | 100,0% (9/9) | — | 100,0% (39/39) | ✅ Superado |
| `StudyExecution` | 100,0% (25/25) | — | 100,0% (67/67) | ✅ Superado |
| `StudyExecutionAuthInterceptor` | 85,7% (18/21) | 61,1% (11/18) | 85,7% (84/98) | ✅ Superado |
| `StudyExecutionWebConfig` | 100,0% (7/7) | — | 100,0% (24/24) | ✅ Superado |
| `StudyExecutionRequestDTO` | 100,0% (24/24) | — | 100,0% (56/56) | ✅ Superado |
| `StudyExecutionResponseDTO` | 50,0% (22/44) | — | 59,4% (63/106) | ⚠️ Setters DTO |
| **Total Módulo Servidor** | **95,4% (1725/1809)** | **85,6% (334/390)** | **95,9% (6452/6727)** | **✅ Superado** |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 08](img/test-coverage/cu-med-05-servidor.png)

---

## 🌐 Módulo Cliente Web (`cliente-web`)

### Iteración 04 · CU-SYS-03 (Gestionar roles y permisos)

* **Herramienta:** Node.js Native Coverage
* **Pruebas:** 49 ejecutadas / 49 superadas (0 fallos)

| Archivo / Componente | % Líneas | % Ramas | % Funciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `RoleManagementController.js` | 92,4% | 69,9% | 64,5% | ✅ Superado |
| `DashboardController.js` | 96,7% | 82,4% | 83,3% | ✅ Superado |
| `LoginController.js` | 88,1% | 65,0% | 60,0% | ✅ Superado |
| `UserRole.js` | 100,0% | 92,0% | 100,0% | ✅ Superado |
| `RoleManagementView.js` | 37,4% | 57.9% | 39,1% | ⚠️ Vista DOM |
| **Total Módulo Cliente Web** | **81,3%** | **84,2%** | **78,3%** | **✅ Superado** |

### Iteración 05 · CU-ADM-10 (Buscar y consultar pacientes)

* **Herramienta:** Node.js Native Coverage (`cliente-web/target/coverage-summary.txt`)
* **Pruebas:** 127 ejecutadas / 127 superadas (0 fallos)

| Archivo / Componente | % Líneas | % Ramas | % Funciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `PatientSearchController.js` | 97,21% | 89,13% | 100,00% | ✅ Superado |
| `PatientSearchView.js` | 84,92% | 57,89% | 80,77% | ✅ Superado |
| `PatientView.js` | 98,24% | 78,85% | 80,00% | ✅ Superado |
| `RoleManagementView.js` | 96,76% | 81,48% | 87,23% | ✅ Superado |
| `UserRole.js` | 100,00% | 92,00% | 100,00% | ✅ Superado |
| **Total Módulo Cliente Web** | **96,89%** | **86,48%** | **87,36%** | **✅ Superado** |

> 📷 **Captura del informe de cobertura:**
> ![Reporte Cobertura Cliente Web Iteración 05](img/test-coverage/cu-adm-10-cliente-web.png)

### CU-ADM-01 (Dar de alta un paciente)

* **Herramienta:** Node.js Native Coverage
* **Pruebas:** 81 ejecutadas / 81 superadas (0 fallos)

| Archivo / Componente | % Líneas | % Ramas | % Funciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `DashboardController.js` | 96,7% | 82,4% | 83,3% | ✅ Superado |
| `LoginController.js` | 88,1% | 65,0% | 60,0% | ✅ Superado |
| `ProcedureCatalogController.js` | 96,8% | 83,2% | 82,4% | ✅ Superado |
| `RoleManagementController.js` | 92,4% | 69,9% | 64,5% | ✅ Superado |
| `UserRole.js` | 100,0% | 92,0% | 100,0% | ✅ Superado |
| `RoleManagementView.js` | 37,4% | 57,9% | 39,1% | ⚠️ Vista DOM |
| **Total Módulo Cliente Web** | **75,1%** | **76,4%** | **66,7%** | **✅ Superado** |

### Iteración 08 · CU-MED-05 (Registrar realización de prueba e incidencias)

* **Herramienta:** Node.js Native Coverage (`cliente-web/target/coverage-summary.txt`)
* **Pruebas:** 195 ejecutadas / 195 superadas (0 fallos)

| Archivo / Componente | % Líneas | % Ramas | % Funciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `StudyExecutionController.js` | 95,53% | 75,00% | 85,71% | ✅ Superado |
| `UserRole.js` | 100,00% | 92,00% | 100,00% | ✅ Superado |
| `DashboardController.js` | 96,70% | 82,35% | 83,33% | ✅ Superado |
| **Total Módulo Cliente Web** | **97,43%** | **87,66%** | **88,35%** | **✅ Superado** |

> 📷 **Captura del informe de cobertura:**
> ![Reporte Cobertura Cliente Web Iteración 08](img/test-coverage/cu-med-05-cliente-web.png)

---

## 💻 Módulo Cliente Escritorio (`cliente-desktop`)

### Iteración 04 · CU-SYS-03 (Gestionar roles y permisos)

* **Herramienta:** JaCoCo
* **Pruebas:** 100 ejecutadas / 100 superadas (0 fallos)

| Paquete / Capa | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `config` | 100% | 78,6% | 100% | ✅ Superado |
| `model` | 86,4% | 72,9% | 88,5% | ✅ Superado |
| `net` | 82,8% | 61,3% | 83,9% | ✅ Superado |
| `controller` | 80,8% | 67,0% | 82,2% | ✅ Superado |
| `security` | 73,7% | 35,0% | 69,2% | ✅ Superado |
| **Total Módulo Cliente Escritorio** | **82,3%** | **64,3%** | **83,2%** | **✅ Superado** |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 04](img/test-coverage/cu-sys-03-cliente-desktop.png)

### Iteración 05 · CU-ADM-10 (Buscar y consultar pacientes)

* **Herramienta:** JaCoCo (`cliente-desktop/target/site/jacoco/jacoco.csv`, excluyendo `**/ui/**` y `DesktopApplication`)
* **Pruebas:** 289 ejecutadas / 289 superadas (0 fallos)

| Paquete / Capa | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `config` | 95,6% | 63,5% | 90,0% | ✅ Superado |
| `model` | 92,2% | 82,8% | 93,7% | ✅ Superado |
| `net` | 86,8% | 70,2% | 88,1% | ✅ Superado |
| `controller` | 90,2% | 82,7% | 91,5% | ✅ Superado |
| `security` | 81,6% | 53,8% | 85,3% | ✅ Superado |
| **Total Módulo Cliente Escritorio** | **89,3%** | **76,9%** | **90,5%** | **✅ Superado** |

| Clase `CU-ADM-10` | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `PatientSearchController` | 93,5% (116/124) | 82,8% (48/58) | 96,6% (424/439) | ✅ Superado |
| `PatientTableModel` | 97,2% (35/36) | 89,7% (26/29) | 98,9% (180/182) | ✅ Superado |
| `HttpPatientApiClient` | 87,3% (137/157) | 73,9% (65/88) | 88,7% (605/682) | ✅ Superado |
| `PatientSummaryModel` / `PatientDetailModel` / `PatientSearchCriteria` | 100,0% (4/4) | — | 100,0% (99/99) | ✅ Superado |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 05](img/test-coverage/cu-adm-10-cliente-desktop.png)

### Iteración 08 · CU-MED-05 (Registrar realización de prueba e incidencias)

* **Herramienta:** JaCoCo (`cliente-desktop/target/site/jacoco/jacoco.csv`, excluyendo `**/ui/**` y `DesktopApplication`)
* **Pruebas:** 338 ejecutadas / 338 superadas (0 fallos, 0 errores)

| Paquete / Capa | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `config` | 95,7% | 63,5% | 90,3% | ✅ Superado |
| `model` | 92,8% | 81,9% | 94,0% | ✅ Superado |
| `net` | 85,0% | 65,5% | 87,6% | ✅ Superado |
| `controller` | 91,2% | 83,6% | 92,3% | ✅ Superado |
| `security` | 81,6% | 53,8% | 85,3% | ✅ Superado |
| **Total Módulo Cliente Escritorio** | **89,0% (2308/2593)** | **75,7% (873/1153)** | **90,7% (9916/10936)** | **✅ Superado** |

| Clase `CU-MED-05` | % Líneas | % Ramas | % Instrucciones | Estado |
| :--- | :---: | :---: | :---: | :---: |
| `StudyExecutionController` | 92,2% (83/90) | 86,4% (38/44) | 91,6% (337/368) | ✅ Superado |
| `HttpStudyExecutionApiClient` | 85,9% (55/64) | 68,2% (15/22) | 89,5% (204/228) | ✅ Superado |
| `StudyExecutionFormInput` / `RequestDTO` / `ResponseDTO` | 100,0% (3/3) | — | 100,0% (72/72) | ✅ Superado |

> 📷 **Captura del informe JaCoCo:**
> ![Reporte JaCoCo Iteración 08](img/test-coverage/cu-med-05-cliente-desktop.png)
