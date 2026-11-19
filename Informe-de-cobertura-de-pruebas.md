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
